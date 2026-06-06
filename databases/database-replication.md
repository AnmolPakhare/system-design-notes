# Database Replication: MySQL Replication, CDC, and The Log

Database replication is the process of copying and maintaining database objects across multiple servers to ensure high availability, disaster recovery, and horizontal read scaling. This document covers MySQL's replication internals (binary log, relay log, replication modes), Netflix's DBLog framework for Change Data Capture, and Jay Kreps' influential "The Log" essay — which reframes the append-only log as the unifying abstraction for distributed data systems.

---

## MySQL Replication

### Overview

MySQL replication allows data from one server (the **primary** / source) to be copied to one or more other servers (the **replicas** / secondaries). It is a cornerstone of MySQL high-availability deployments and powers read scaling in most large-scale MySQL deployments.

---

### Binary Log (binlog)

The **binary log** is the heart of MySQL replication. It records all changes to the database in a sequential, append-only log file.

#### What Gets Logged
- DDL statements (CREATE TABLE, ALTER TABLE, DROP TABLE).
- DML statements (INSERT, UPDATE, DELETE).
- Does NOT include SELECT statements or non-modifying operations.
- Can include XA transactions, stored procedure calls, trigger effects (depending on format).

#### Binary Log Format Options
Three formats determine how events are written to the binlog:

**1. Statement-Based Replication (SBR)**
- Records the **SQL statement** as-is.
- Example: `UPDATE users SET last_login = NOW() WHERE user_id = 42`
- Pros: Compact log (one statement can represent many row changes), human-readable.
- Cons:
  - Non-deterministic functions (`NOW()`, `RAND()`, `UUID()`) produce different results on replica.
  - User-defined functions (UDFs) must exist on replica.
  - Some statements are **unsafe** for SBR (e.g., `INSERT ... SELECT` with no ORDER BY on tables with no PK).
  - Load ordering: if statement uses system variables, replica may behave differently.

**2. Row-Based Replication (RBR)**
- Records the **actual row changes** (before/after images of affected rows).
- Example: Instead of the UPDATE statement, records: "Row with user_id=42 changed: last_login from NULL to '2024-01-15 10:30:00'".
- Pros:
  - Always safe — deterministic replication regardless of non-deterministic functions.
  - Works correctly with any statement including non-deterministic ones.
  - Better for conflict detection in multi-source replication.
- Cons:
  - Larger binlog size (one event per row; `UPDATE users SET status='active'` on 1M rows = 1M events).
  - Less human-readable.
  - Can't easily replay individual statements.

**3. Mixed-Mode Replication (default in MySQL 8.0)**
- Uses SBR by default; switches to RBR automatically when the statement is determined unsafe.
- Balances binlog size and safety.
- MySQL determines "unsafe" statements: non-deterministic functions, system tables, etc.

#### Binary Log Files
- Named sequentially: `mysql-bin.000001`, `mysql-bin.000002`, etc.
- Rotated when they reach `max_binlog_size` (default 1GB) or on server restart.
- Purged based on `binlog_expire_logs_seconds` or manually with `PURGE BINARY LOGS`.
- The `mysql-bin.index` file tracks all active binlog files.

---

### Relay Log

The **relay log** exists on the **replica** server. It is a local copy of the primary's binary log.

#### Replication Flow
```
Primary:                    Replica:
[Write] → [Binlog]         [Relay Log] → [SQL Thread] → [Data]
              ↑                  ↑
         [Binary Log Dump Thread] → [I/O Thread]
```

1. **Binary Log Dump Thread** (on primary): Waits for replicas to connect; reads binlog and streams events.
2. **I/O Thread** (on replica): Connects to primary, requests binlog events from a position, writes them to the relay log.
3. **SQL Thread** (on replica): Reads relay log events and applies them to the replica database.

#### Relay Log Files
- Named: `hostname-relay-bin.000001`, etc.
- Purged automatically once the SQL thread has applied all events in a file.
- Position tracked in `relay-log.info` (or the `mysql.slave_relay_log_info` table with `relay_log_info_repository=TABLE`).

---

### Replication Modes

#### Asynchronous Replication (Default)
```
Primary → writes to binlog → returns success to client
                ↓ (async, may be delayed)
         Replica I/O thread reads from binlog
```
- Primary does not wait for replica to acknowledge receipt or application.
- Lowest latency for the primary.
- **Risk**: If primary crashes before replica reads the event, replica is behind and data can be lost (replica lag).
- Use case: Read scaling where some staleness is acceptable.

#### Semi-Synchronous Replication
```
Primary → writes to binlog → waits for at least one replica to acknowledge receipt
        ← acknowledgment
        → returns success to client
```
- Primary waits until **at least one replica** has written the event to **its relay log** (not necessarily applied it).
- Durability guarantee: Data has been received by at least one replica before success is returned to client.
- Latency impact: One network round trip added to every commit.
- **Note**: Acknowledgment is for receipt, not application — replica may still be behind in applying.
- Fall-back: If no replica acknowledges within `rpl_semi_sync_source_timeout`, MySQL falls back to async (configurable).

#### Synchronous Replication (Group Replication / InnoDB Cluster)
```
Primary → writes to binlog → waits for quorum of replicas to certify and apply
        ← quorum acknowledgment
        → returns success to client
```
- Uses **Group Replication** (Paxos-based consensus).
- Transaction must be **certified** by a quorum before commit.
- Provides **strong consistency** — no data loss on primary failure.
- Higher latency — requires multiple round trips.
- Use case: Financial systems, any workload requiring zero data loss.

---

### GTID (Global Transaction Identifiers)

GTID was introduced in MySQL 5.6 to simplify replication management.

#### What is a GTID?
```
server_uuid:transaction_id
e.g., 3E11FA47-71CA-11E1-9E33-C80AA9429562:1-12345
```
- `server_uuid`: Unique identifier for the originating MySQL server.
- `transaction_id`: Auto-incrementing counter for each transaction on that server.

#### How GTID Replication Works
- Every transaction executed on the primary is assigned a GTID.
- GTIDs are written to the binlog alongside the transaction.
- Replicas track which GTIDs they have executed (stored in `gtid_executed` system variable and `mysql.gtid_executed` table).
- When a replica connects to a primary, it sends its `gtid_executed` set.
- The primary streams all transactions with GTIDs not in the replica's set.

#### Benefits Over Position-Based Replication
1. **Simpler failover**: No need to find the binlog position on the new primary. Just point to new primary — it figures out what transactions the replica is missing.
2. **Automatic duplicate detection**: A transaction with a GTID already in `gtid_executed` will not be applied again.
3. **Multi-source replication**: Easier to track which source each transaction came from.
4. **Crash safety**: Even if `relay-log.info` is corrupted, GTID recovery can resume correctly.

#### GTID Sets
- `gtid_executed`: All GTIDs applied on this server.
- `gtid_purged`: GTIDs that have been purged from binlog.
- `gtid_owned`: Currently executing transactions and their GTIDs.

---

### Replication Topologies

**Single Primary → Single Replica**: Basic HA/DR setup. Replica is read-only standby.

**Single Primary → Multiple Replicas**: Read scaling. Multiple replicas serve read traffic.

**Chain Replication (Primary → Replica → Sub-Replica)**: Reduces load on primary for many replicas. Increases lag depth.

**Multi-Primary (Group Replication)**: Multiple primaries can accept writes. Conflicts resolved by certification. Used in InnoDB Cluster.

**Circular Replication**: A → B → C → A. Risky (infinite loop if not handled). Each server adds its own GTID to prevent re-application.

---

### Replication Lag

**Definition**: How far behind the replica is from the primary (in seconds or transactions).

**Causes**:
- Replica SQL thread applies events serially (single-threaded) — can't keep up with primary's parallel writes.
- Large transactions: A single `UPDATE` on 10M rows creates one huge relay log event; replica applies it slowly.
- I/O bottlenecks on replica.
- Replica hardware slower than primary.

**Solutions**:
- **Multi-threaded replication** (MySQL 5.6+): Multiple SQL threads, parallelized by schema or by transaction dependency.
- **Parallel replication** (MySQL 5.7+): Replicas can apply transactions that were committed in the same binlog group commit window in parallel.
- **Row-based replication**: More efficient replay in some scenarios.
- **Monitor lag**: `SHOW REPLICA STATUS\G` → `Seconds_Behind_Source`.

---

## Netflix DBLog: Change Data Capture Framework

### Overview

Netflix DBLog (2020) is an open-source **Change Data Capture (CDC)** framework that captures every database change and publishes it to an event stream. The key innovation is a **unified output stream** that combines both historical (full snapshot) and ongoing (real-time changes) data, allowing downstream consumers to get a complete, consistent view.

---

### Why CDC?

Traditional approaches to keeping systems in sync:
1. **Dual writes**: Application writes to DB and also sends a message. Risk: partial failure (DB write succeeds, message fails → inconsistency).
2. **Polling**: Periodically query DB for changes. Risk: misses deletes, high DB load, latency.
3. **Database triggers**: Write to notification table on change. Risk: can't capture all changes (DDL, bulk operations), performance impact.

CDC reads the database's **replication log** (binlog, WAL, etc.) directly — the source of truth for all changes.

---

### Change Data Capture (CDC) Fundamentals

#### What is CDC?
- CDC captures every INSERT, UPDATE, DELETE from the database log.
- Publishes these as **events** to a downstream system (Kafka, Kinesis, etc.).
- Events include: table name, operation type, before-image, after-image, timestamp, position in the log.

#### Debezium
- Open-source CDC platform (Red Hat).
- Supports MySQL, PostgreSQL, Oracle, MongoDB, SQL Server, Cassandra, etc.
- For MySQL: uses binlog replication (registers as a replica, consumes binlog events).
- For PostgreSQL: uses logical replication slots + logical decoding plugins (pgoutput, wal2json).
- Publishes events to Kafka topics (one topic per table).

#### Debezium Event Format (MySQL, Kafka)
```json
{
  "before": {"id": 42, "name": "Alice", "email": "alice@example.com"},
  "after":  {"id": 42, "name": "Alice", "email": "alice@new.com"},
  "source": {
    "db": "mydb",
    "table": "users",
    "file": "mysql-bin.000003",
    "pos": 1234567,
    "gtid": "3E11FA47:1-5000"
  },
  "op": "u",
  "ts_ms": 1672531200000
}
```

---

### Netflix DBLog's Innovation: Unified Snapshot + CDC

#### The Problem
- New consumers need **historical data** (full table snapshot) + **ongoing changes**.
- Traditional approach: Take a snapshot (lock table or consistent read), then switch to CDC.
- Problem: During snapshot, changes pile up; when you switch to CDC, you might miss or double-apply events.
- DBLog's solution: **interleave snapshot chunks with live CDC events in a single stream**.

#### DBLog Architecture

```
MySQL → Binlog → Debezium-based CDC → Output Stream (Kafka)
                         ↑
               [Snapshot Coordinator]
               selects chunks from DB
               injects "watermarks" into binlog
```

**Key components**:
1. **CDC Source**: Reads MySQL binlog, captures ongoing changes.
2. **Snapshot Coordinator**: Periodically selects a chunk of rows from the database (e.g., `SELECT * WHERE id BETWEEN 1000 AND 2000`).
3. **Watermark Events**: Special no-op events written to the database (and thus to the binlog) to mark the start and end of a snapshot chunk.

#### The Watermark Mechanism (Eliminating Inconsistencies)
```
Timeline:
  [LOW watermark written to DB] → [Chunk SELECT] → [HIGH watermark written to DB]
                                                    ↓
  Binlog stream: ... | LOW_WM | change_A | change_B | HIGH_WM | change_C | ...
```

When processing the stream:
- When LOW watermark is seen: record all in-flight CDC events for keys in the upcoming chunk.
- When chunk rows arrive: for each row, if a CDC event for that key is between LOW and HIGH watermark, use the CDC event (it's newer). Otherwise, emit the snapshot row.
- When HIGH watermark is seen: emit finalized chunk rows.

This ensures: **every key in the output stream reflects its state at or after the HIGH watermark** — no stale snapshot data, no missed CDC events.

---

### Outbox Pattern

The **transactional outbox pattern** solves the dual-write problem at the application level.

#### The Problem
```
// BAD: Two operations, not atomic
database.save(order);     // Step 1 — may succeed
kafka.send(orderCreated); // Step 2 — may fail → inconsistency!
```

If the Kafka send fails (or the process crashes after step 1), the order exists in the DB but no event was published. Other services never know the order was created.

#### The Solution
```
// GOOD: Both operations in a single DB transaction
BEGIN TRANSACTION;
  database.save(order);
  outbox.insert({
    topic: 'order-events',
    payload: toJson(orderCreated),
    created_at: NOW()
  });
COMMIT;
// → Message relay reads outbox table and publishes to Kafka
```

The outbox table is part of the same transaction as the business data write. Atomically: either both succeed or both fail.

#### Components
1. **Outbox Table**: A DB table with columns: id, topic, payload, created_at, published_at.
2. **Message Relay**: A background process that reads unpublished outbox entries and publishes them to Kafka.
3. **Message Broker**: Kafka, RabbitMQ, etc.
4. **Consumers**: Downstream microservices consuming events.

#### Relay Implementation Options

**Option A: Polling Publisher**
```
LOOP:
  rows = SELECT * FROM outbox WHERE published_at IS NULL ORDER BY created_at LIMIT 100;
  FOR row IN rows:
    kafka.send(row.topic, row.payload)
    UPDATE outbox SET published_at = NOW() WHERE id = row.id;
  SLEEP(100ms);
```
- Simple to implement.
- Adds DB polling load.
- Latency = polling interval.
- Risk: DB as a queue is an antipattern at high scale.

**Option B: CDC / Transaction Log Tailing**
- Use Debezium to capture INSERT events on the outbox table.
- Debezium reads the binlog, sees inserts into outbox table, publishes to Kafka.
- No additional polling — near-real-time.
- More complex setup but much more scalable.

#### Idempotency Requirement
- The relay may publish a message **more than once** (at-least-once delivery):
  - Relay publishes to Kafka, then crashes before marking as published.
  - On restart, it re-reads the same outbox row and publishes again.
- Consumers MUST be **idempotent** (applying the same event twice must be safe).
- Solutions: Idempotency key in the event payload, deduplication in consumer, check-before-apply pattern.

---

## LinkedIn's "The Log: What Every Software Engineer Should Know" (Jay Kreps, 2013)

### Overview

Jay Kreps (co-creator of Apache Kafka) wrote a seminal essay arguing that the **append-only log** is the central data structure that unifies storage, replication, and stream processing. The log was not invented by Kreps — it has been used in databases and filesystems for decades — but his essay crystalized it as a **universal integration primitive** for distributed systems.

---

### What is a Log?

A log is:
- An **append-only, totally ordered** sequence of records.
- Each record has an **offset** (sequential integer) — its position in the log.
- Records are **immutable** once written.
- The **ordering is determined by the time of append** (not by content).

```
Offset: 1    2    3    4    5    6
Event:  E1   E2   E3   E4   E5   E6
              ↑                   ↑
         old (may be           recent
          compacted)
```

This is distinct from application logs (text log files). Kreps is referring to structured, binary, ordered event logs — like Kafka topics, MySQL binlog, PostgreSQL WAL.

---

### Logs in Distributed Systems: Deterministic State

**Key principle**: If two nodes start with the same initial state and process the same sequence of inputs in the same order, they will arrive at the same final state.

```
State' = f(State, Event)
```

This is the foundation of:
- **Database replication**: Primary's binlog → replicas apply same events → same state.
- **Event sourcing**: A log of all state transitions defines the current state.
- **State machine replication**: Consensus algorithm agrees on log order → all nodes apply same sequence → same state.
- **Kafka consumers**: Multiple consumer groups can each independently replay the log from any offset.

---

### The Log as Universal Data Integration

Kreps argues that the log solves the **data integration problem** in large organizations.

#### The N×M Integration Problem
Without a central log:
- N data sources (MySQL, MongoDB, Hadoop, search, recommendations).
- M consumers (analytics, caches, ML pipelines, audit).
- You need N×M direct pipelines between every source and consumer.
- Each pipeline is custom, fragile, duplicated logic.

With a central log (Kafka):
- N data sources each write to the log (via CDC, outbox, etc.).
- M consumers each read from the log independently.
- N+M integrations instead of N×M.

```
MySQL ──┐                    ┌── Analytics
MongoDB ─┼─→ Kafka (Log) ──→─┼── Search Index
Oracle ──┤                   ├── Cache
Events ──┘                   └── ML Pipeline
```

---

### Log-Structured Storage

The essay connects the log to storage systems:

**Traditional databases** maintain the "current state" of data (mutable B-trees, etc.).
**Log-structured systems** maintain a log of all changes (immutable).

Two views of the same data:
- **Log**: Ordered list of all changes (source of truth, authoritative).
- **Table/State**: Current value of each key (derived, computed from the log).

You can always derive the table from the log (replay). You can also derive the log from a table (CDC). They are dual representations.

---

### Event Sourcing

Event sourcing takes the log as the **primary storage format**:
- Instead of storing current state, store all events that led to the state.
- Current state = replay all events from the beginning (or from a snapshot).

Benefits:
- **Complete audit trail**: Every state change is recorded.
- **Time travel**: Replay up to any point in time to see historical state.
- **Event-driven integration**: Other systems can subscribe to the event log.
- **Debug and replay**: Can replay events to debug issues or populate new systems.

Trade-offs:
- More storage for event history.
- Reads require replay (mitigated by snapshots / projections).
- Schema evolution of events is complex.

---

### Stream Processing

The log enables **stream processing**: applying continuous transformations to the event stream.

```
Source Log (raw events)
    ↓ [Stream Processor: filter, aggregate, join]
Derived Log (processed events)
    ↓ [Another Processor]
Another Derived Log
```

Each derived log is a **materialized view** of the upstream log, updated in real-time.

**Examples**:
- Kafka Streams.
- Apache Flink reading from Kafka.
- Spark Structured Streaming.

The key insight: Stream processing and batch processing are the same thing — just different window sizes. Batch processing is stream processing on a bounded dataset.

---

### The Unified Log Architecture

Kreps' proposed architecture:

```
                    [Log: Kafka / Kinesis]
                    ┌─────────────────────┐
Data Sources ──→────│  Ordered Event Log  │────→── Consumers
(CDC, Outbox,       │  (durable, ordered,  │       (DBs, Search,
 App Events)        │   replayable)        │        Caches, ML)
                    └─────────────────────┘
```

Properties of the log:
- **Durable**: Events are not lost (stored on disk, replicated).
- **Replayable**: Any consumer can re-read from any offset.
- **Ordered**: Consumers see events in the same order they were written.
- **Decoupled**: Producers and consumers are independent — no direct coupling.

---

### Practical Implications

1. **CDC + Kafka = Database as an Event Source**: Every DB change becomes an event in Kafka. Other services subscribe and maintain their own derived state. No direct DB queries between services.

2. **Eventual Consistency via Log Replay**: Instead of distributed transactions, services consume the same log and converge to consistent state eventually.

3. **Log Retention = Operational Safety Net**: Kafka with long retention allows consumers to:
   - Re-process events after a bug fix.
   - Backfill new services with historical data.
   - Audit all changes.

4. **The Log Enables Zero-Downtime Migrations**: New system consumes log from the beginning, catches up, then cuts over. Old system continues during catch-up.

---

## Key Takeaways

1. **MySQL binlog** is the foundation of all MySQL replication. Row-based replication (RBR) is safer and more deterministic than statement-based (SBR). Mixed mode gives the best of both.

2. **Asynchronous replication** offers the lowest latency but risks data loss on primary failure. **Semi-synchronous** ensures at least one replica has received the event before acknowledging. **Group Replication** (synchronous) provides zero-data-loss at the cost of higher write latency.

3. **GTID** dramatically simplifies replication management, failover, and multi-source replication by providing globally unique transaction identifiers that prevent reprocessing.

4. **Replication lag** is one of the most common MySQL operational challenges. Multi-threaded replication (parallel apply) and hardware parity between primary and replicas are the main solutions.

5. **CDC** reads the database log directly — it's the most reliable way to capture all database changes (including deletes, schema changes) without impacting application code.

6. **Debezium** is the de facto open-source CDC tool. It registers as a replica and reads the binlog/WAL, publishing structured events to Kafka with before/after images.

7. **Netflix DBLog's watermark mechanism** solves the snapshot-CDC consistency problem by interleaving snapshot chunks with live binlog events, using database-level watermarks to detect concurrent changes to snapshot rows.

8. **The Transactional Outbox Pattern** solves dual-write by writing both business data and the event into the same DB transaction. The relay publishes asynchronously. Consumers must be idempotent due to at-least-once delivery.

9. **The Log is a universal abstraction**: Deterministic state + ordered log = any replicated state machine. This is why binlog, Raft log, Kafka topic, and event sourcing all share the same fundamental idea.

10. **N×M integration problem**: Without a central log, N sources × M consumers = N×M bespoke pipelines. A central Kafka log reduces this to N+M integrations with guaranteed ordering, replayability, and decoupling.

11. **Stream processing = bounded batch processing**: The unification of streaming and batch under the log abstraction (Lambda/Kappa architectures) is one of the most important practical outcomes of Kreps' essay.
