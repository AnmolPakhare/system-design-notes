# Real-Time Stream Processing: Keystone, Brooklin, ksqlDB, and Core Concepts

Real-time stream processing is the practice of continuously computing results on data as it arrives, rather than in periodic batch jobs. This enables low-latency insights, real-time alerting, live dashboards, and immediate reactions to business events. This document covers Netflix Keystone, LinkedIn Brooklin, ksqlDB, and foundational stream processing concepts critical for system design interviews.

Note: Netflix Keystone Tech Blog post was unavailable during writing; content below is based on well-documented public information about the platform.

---

## Real-Time Stream Processing Overview

### Batch vs Stream Processing

**Batch processing**: Process a bounded dataset periodically (hourly, daily). High latency (results are hours old), high throughput, simpler fault tolerance. Examples: Hadoop MapReduce, Spark batch jobs, nightly ETL.

**Stream processing**: Process an unbounded, continuously arriving dataset in near real time. Low latency (milliseconds to seconds), continuous results. Examples: Apache Flink, Kafka Streams, Apache Spark Structured Streaming.

**Micro-batch**: A hybrid where small batches are processed at very short intervals (e.g., every 100ms). Spark Structured Streaming originally used this model. Simplifies exactly-once semantics at the cost of slightly higher latency.

### Why Real-Time Stream Processing?

- Fraud detection: Detect suspicious transactions within seconds, not hours.
- Real-time recommendations: Update user recommendations as they browse.
- Live dashboards: Display up-to-the-second metrics.
- Alerting: Trigger PagerDuty alert within seconds of an error rate spike.
- Stream enrichment: Join clickstream events with user profile data in real time.
- CDC pipelines: Propagate database changes to downstream systems immediately.

---

## Netflix Keystone: Real-Time Stream Processing Platform

### Background

Netflix processes trillions of events per day across its streaming service. Keystone is Netflix's internally built platform for routing, processing, and storing this massive event stream. It is built on top of Apache Kafka and Apache Flink and processes hundreds of billions of events daily.

### Architecture Overview

Keystone is structured as a layered platform:

**Layer 1 — Event Publishing**:
- All Netflix microservices publish events to Keystone via a client library.
- Events are written to Kafka clusters at the edge (co-located with the publishing service).
- The Keystone client handles buffering, batching, retries, and serialization (Apache Avro with Confluent Schema Registry).

**Layer 2 — Routing Pipeline**:
- A core infrastructure pipeline routes events from the ingestion Kafka clusters to destination Kafka clusters and storage systems.
- Routing is configuration-driven: operators define routing rules specifying which topics go where.
- The routing pipeline itself is implemented as a Flink job.
- Supports fan-out: one source topic can be routed to multiple destinations.
- Destinations include: archival to S3 (via Keystone's data sink), real-time storage (Elasticsearch, Druid), downstream Kafka topics for processing.

**Layer 3 — Stream Processing (Flink Jobs)**:
- Data scientists and engineers define Flink jobs that process events.
- Keystone provides a platform for deploying, managing, and monitoring these Flink jobs.
- Common processing: aggregation, enrichment (joining with reference data), filtering, anomaly detection.
- Flink jobs read from Kafka, process, and write results to Kafka, Cassandra, Elasticsearch, or S3.

**Layer 4 — Consumption**:
- Downstream services and dashboards consume processed data from Kafka topics or storage systems.
- Examples: Mantis (Netflix's operational monitoring platform), Druid dashboards, Elasticsearch + Kibana.

### Flink Integration

Apache Flink is the primary stream processing engine in Keystone.

Why Flink:
- **True streaming** (not micro-batch): Lower latency than Spark's original model.
- **Stateful processing**: Flink maintains per-key state (in RocksDB for large state) across events.
- **Event time processing**: Flink supports event-time semantics with watermarks, critical for correct aggregations on out-of-order data.
- **Exactly-once semantics**: Via checkpointing + two-phase commit to sinks.
- **Backpressure**: Flink's network buffer model propagates backpressure end-to-end.
- **Scalability**: Stateless and stateful jobs can be parallelized across many task managers.

Keystone provides a **managed Flink** environment:
- Job lifecycle management (submit, scale, restart).
- Auto-scaling based on Kafka consumer lag.
- Checkpoint management (stored in S3).
- Metrics integration with Netflix's Atlas monitoring system.

### Data Reprocessing

One of Keystone's important capabilities is **data reprocessing**:

**Problem**: Stream processing jobs have bugs. When you fix a bug and redeploy, past events have already been processed incorrectly. You need to reprocess historical data.

**Keystone's approach**:
- All events are archived to S3 in addition to being processed.
- The archived data in S3 can be read back into Kafka (or processed directly) to reprocess past events.
- Reprocessing jobs run in a separate resource pool to avoid impacting live production jobs.
- Results from reprocessing can be merged with or replace live results.

This is only possible because events are stored immutably. This is the "time travel" benefit of event-driven systems at infrastructure scale.

### Scalability Design Decisions

- **Kafka as the spine**: All event flow goes through Kafka, providing durability, replayability, and fan-out.
- **Multi-cluster Kafka**: Different Kafka clusters for ingestion, routing, and domain-specific topics. Isolation prevents a single large consumer from impacting ingestion.
- **Schema Registry**: All events are serialized with Avro and registered in Confluent Schema Registry. Schema enforcement prevents malformed events.
- **Consumer lag monitoring**: Keystone monitors Kafka consumer group lag. High lag triggers auto-scaling of Flink jobs.
- **Tiered storage**: Hot data in Kafka (7-day retention), cold data in S3 (indefinite). Reprocessing jobs read from S3.

---

## LinkedIn Brooklin: Heterogeneous Data Streaming

### Background

Brooklin is LinkedIn's open-source data streaming platform. It solves a specific and important problem: **streaming data between heterogeneous sources and destinations** across LinkedIn's complex infrastructure.

LinkedIn has: Oracle databases, Espresso (LinkedIn's NoSQL store), Kafka clusters, HDFS, Azure, and more. Brooklin acts as a universal connector that streams data between any of these.

### Architecture

**Brooklin Server**: A distributed service that runs streaming tasks. Multiple server instances form a cluster. Tasks are assigned to servers via ZooKeeper-based coordination.

**Connector Framework**: The core abstraction. Each connector implements:
- **Source connector**: Reads from a source system (database, Kafka, etc.)
- **Destination connector**: Writes to a destination system.
- Connectors are pluggable — adding support for a new system means writing a connector.

**Datastream**: The configuration object defining a streaming pipeline. It specifies: source system + config, destination system + config, partitioning, and metadata. Brooklin manages the lifecycle of datastreams.

**Transport**: The internal channel Brooklin uses to move data between source and destination. By default uses Kafka as an internal transport for buffering and fan-out.

### Key Connectors

**Espresso Change Capture Connector**: Reads change events from Espresso (LinkedIn's distributed document store) using CDC. Each data change (insert, update, delete) in Espresso becomes an event in Brooklin.

**Kafka Mirror Connector**: Mirrors Kafka topics between clusters — useful for cross-datacenter replication. LinkedIn uses this for disaster recovery and geo-distribution.

**Database CDC Connector**: Reads MySQL/Oracle binary logs using Debezium-like techniques. Streams database changes to Kafka.

**HDFS Connector**: Writes streaming data to HDFS in Avro format.

### Change Data Capture (CDC)

CDC is the technique of capturing row-level changes (inserts, updates, deletes) from a database's transaction log and converting them to events.

**How it works**:
- Most databases maintain a **write-ahead log (WAL)** or **binlog** (MySQL) for crash recovery and replication.
- CDC tools read this log and convert it to structured events.
- No application-level changes required — CDC works at the infrastructure level.
- Examples: Debezium (open source), AWS DMS, Oracle GoldenGate.

**Event format**:
```json
{
  "op": "u",  // u=update, i=insert, d=delete
  "before": { "id": 123, "status": "PENDING" },
  "after": { "id": 123, "status": "SHIPPED" },
  "ts_ms": 1705312200000,
  "table": "orders"
}
```

**Use cases for CDC**:
- Replicate database to search index (PostgreSQL → Elasticsearch).
- Feed a cache invalidation system.
- Audit trail.
- Real-time analytics (DB → Kafka → Druid).
- Database migration with zero downtime.

### Exactly-Once Semantics in Brooklin

Achieving exactly-once across heterogeneous systems is complex. Brooklin uses:

**Checkpointing**: Brooklin regularly checkpoints the source read position. On restart, it resumes from the last checkpoint — preventing reprocessing events before the checkpoint.

**Idempotent writers**: Destination connectors are designed to be idempotent where possible. For Kafka destinations, idempotent producers are used.

**Two-phase commit**: For transactional destinations, Brooklin uses 2PC to atomically commit the checkpoint and the write.

**Deduplication**: For sources where at-least-once delivery is unavoidable, deduplication is applied at the destination using event keys.

### Heterogeneous Streaming Challenges

- **Schema evolution**: Different systems have different schema representations. Avro + Schema Registry provides a common serialization format.
- **Ordering guarantees**: Not all source systems guarantee ordering. Brooklin passes through whatever ordering guarantees the source provides.
- **Backpressure**: Brooklin must handle cases where the destination is slower than the source. Internal Kafka buffers absorb the difference.
- **Multi-tenancy**: Multiple teams share the Brooklin cluster. Resource isolation and quotas prevent one team's workload from impacting others.

---

## ksqlDB: Streaming SQL on Kafka

### What Is ksqlDB?

ksqlDB is a streaming database built on top of Apache Kafka and Kafka Streams. It allows engineers to write SQL queries that execute continuously over Kafka topics. Results are materialized views that update in real time as new events arrive.

Previously known as "KSQL," ksqlDB (released 2019) adds persistent queries, pull queries, and a REST API.

### Stream-Table Duality

A fundamental concept in Kafka Streams and ksqlDB:

**Stream**: An unbounded, append-only sequence of events. Each event is immutable. Reading a stream gives you all events from the beginning (or from an offset). Represents change over time.

**Table**: A snapshot of the current state — the latest value for each key. Derived from a stream by keeping only the most recent event per key. Reading a table gives you the current state.

**The duality**: A stream and a table are two views of the same data:
- A stream of `UserProfileUpdated` events → aggregate by user ID → gives a `users` table.
- A `users` table → emit a change event on every modification → gives a stream of changes.

In ksqlDB:
```sql
-- Create a stream from a Kafka topic
CREATE STREAM order_events (
  order_id VARCHAR KEY,
  user_id VARCHAR,
  amount DECIMAL,
  event_type VARCHAR
) WITH (KAFKA_TOPIC='orders', VALUE_FORMAT='JSON');

-- Create a table (materialized view by key)
CREATE TABLE user_totals AS
  SELECT user_id, SUM(amount) AS total_spent
  FROM order_events
  WHERE event_type = 'ORDER_COMPLETED'
  GROUP BY user_id
  EMIT CHANGES;
```

### Stateful Operations

ksqlDB supports operations that require maintaining state across events:

**Aggregations**: `COUNT`, `SUM`, `MIN`, `MAX`, `AVG` over a stream. State is maintained per key in a RocksDB state store backed by a Kafka changelog topic.

**Joins**: Join a stream to a table (stream enrichment) or join two streams within a time window.

**Windowed aggregations**: Group events into time windows and compute aggregates per window.

### Windowing

Windows group events by time for aggregation. Critical for computing metrics like "orders per minute" or "error rate in the last 5 minutes."

**Tumbling Windows**:
- Fixed-size, non-overlapping windows.
- Example: Every 1-minute window contains exactly 60 seconds of events.
- Each event belongs to exactly one window.
- Use case: "Total sales per 1-minute interval."

```
Time:     |-- 0-1min --|-- 1-2min --|-- 2-3min --|
Events:    e1 e2 e3       e4 e5        e6
Window:   [ W1: sum=3 ][ W2: sum=2 ][ W3: sum=1 ]
```

**Hopping (Sliding) Windows**:
- Fixed size but overlapping windows that advance by a hop interval.
- Example: 5-minute window, 1-minute hop → new window starts every minute, each window covers 5 minutes.
- Each event can belong to multiple windows.
- Use case: "Moving average over the last 5 minutes, updated every minute."

```
Time:     0m  1m  2m  3m  4m  5m
W1:       |------ 5 min window ------|
W2:            |------ 5 min window ------|
```

**Session Windows**:
- Variable-size windows that group events by activity gaps.
- A new session starts when there is a gap of > N seconds since the last event for a key.
- Use case: "User session analytics — group all events within a user session (no activity for 30 minutes = new session)."

**Grace Period**: Events can arrive late (out of order). Windows have a configurable grace period during which late events are included in the window. After the grace period, late events are dropped (or routed to a side output).

### Joins in ksqlDB

**Stream-Table Join**: Enrich a stream with data from a table.
```sql
-- Enrich order events with user details
CREATE STREAM enriched_orders AS
  SELECT o.order_id, o.amount, u.name, u.tier
  FROM order_events o
  JOIN users_table u ON o.user_id = u.user_id;
```
The join uses the latest value from the table at the time of the stream event. Lookup is efficient (state store).

**Stream-Stream Join**: Join two streams within a time window.
```sql
-- Match ad impressions with ad clicks within 1 hour
CREATE STREAM ad_conversions AS
  SELECT i.ad_id, i.user_id, i.timestamp AS impression_time, c.timestamp AS click_time
  FROM impressions i
  JOIN clicks c WITHIN 1 HOUR ON i.user_id = c.user_id AND i.ad_id = c.ad_id;
```
Both streams are buffered in time-bounded state stores.

### Pull Queries vs Push Queries

**Push queries** (`EMIT CHANGES`): Subscribe to a continuously updating result. The query runs forever and streams results to the client as new events arrive. For real-time pipelines.

**Pull queries**: Point-in-time lookup of a materialized view. Like a traditional `SELECT` — returns the current state and terminates. For request-response patterns where a service needs to look up current state.

```sql
-- Push query (streaming)
SELECT * FROM user_totals EMIT CHANGES;

-- Pull query (point-in-time lookup)
SELECT * FROM user_totals WHERE user_id = 'user-123';
```

### Materialized Views

ksqlDB maintains materialized views in RocksDB (embedded key-value store). These are backed by Kafka changelog topics, making them:
- **Durable**: Survives ksqlDB restarts.
- **Rebuilable**: Can be rebuilt by replaying the changelog topic.
- **Distributed**: Partitioned across ksqlDB instances.

---

## Core Stream Processing Concepts

### Event Time vs Processing Time

**Event time**: When the event actually occurred, as recorded by the source system. This is embedded in the event payload (e.g., `created_at` timestamp).

**Processing time**: When the event is processed by the stream processor. This depends on network delays, broker lag, and processing pipeline delays.

**Why it matters**: In real-world systems, events arrive out of order due to:
- Network delays between source and broker.
- Mobile apps that batch events and send them when connectivity is available.
- Clock skew between servers.
- Retry storms that cause old events to be redelivered late.

If you compute "clicks per minute" using processing time, an event that happened 5 minutes ago but just arrived will be counted in the current minute — wrong! Event-time processing puts it in the correct minute.

### Watermarks

A **watermark** is a timestamp that asserts: "all events with time <= watermark have arrived." The stream processor uses watermarks to know when it is safe to close a window and emit results.

**Heuristic watermarks**: Generated by the broker/processor based on observed event timestamps. Typically: `watermark = max_event_time_seen - late_tolerance`. For example, if the latest event seen has timestamp T, the watermark might be T - 5 seconds, allowing for up to 5 seconds of latency.

**How watermarks advance**: As events with increasing timestamps arrive, the watermark advances. When the watermark passes a window's end time, the window is finalized and results are emitted.

**Late data**: Events that arrive after the watermark has passed their window. Options:
- **Drop**: Ignore late events.
- **Update**: Update the window result when late events arrive (emit corrections).
- **Side output**: Route late events to a separate output for special handling.

In Apache Flink:
```java
WatermarkStrategy
  .<Event>forBoundedOutOfOrderness(Duration.ofSeconds(5))
  .withTimestampAssigner((event, ts) -> event.getTimestamp());
```

### Tumbling Windows (Technical Detail)

In Flink/ksqlDB, a tumbling window with size T:
- Window [0, T), [T, 2T), [2T, 3T), ...
- When watermark >= window_end, the window fires (emits result).
- State for the window is discarded after firing.

### Sliding (Hopping) Windows

Window size W, hop H (H < W):
- Windows overlap. Number of windows an event belongs to = W/H.
- Higher computational cost due to overlapping state.

### Session Windows

- Triggered by activity gaps.
- Session timeout: if no event for key K for time T, close the session and start a new one on next event.
- Session windows are per-key, so different keys have independent sessions.
- Variable-length — sessions for active users are longer.

### Stateful vs Stateless Processing

**Stateless operations**: Each event is processed independently. No memory of previous events needed.
- Filter: `WHERE amount > 100`
- Map: `SELECT order_id, amount * 1.1 AS amount_with_tax`
- Very easy to scale (any partition can go to any processor).

**Stateful operations**: Processing an event depends on accumulated state from previous events.
- Aggregations: `SUM`, `COUNT`, `AVG`
- Joins (stream-stream): Must buffer events from both streams.
- Deduplication: Must remember which event IDs have been seen.
- Session windows: Must remember the last event time per key.
- Much more complex: state must be co-located with the key, checkpointed for fault tolerance, and migrated on rebalance.

**State backends in Flink**:
- **In-memory**: Fast but not durable. Only for development.
- **RocksDB**: Embedded key-value store, spills to disk. Supports very large state (TBs). Used in production at Netflix, LinkedIn.
- **Checkpoint storage**: State is periodically snapshotted to S3/GCS for fault tolerance.

### Fault Tolerance in Stream Processing

**Checkpointing (Flink)**: Flink takes periodic consistent snapshots of all operator state. On failure, Flink restarts from the last checkpoint. No duplicate output if sinks support idempotent writes or two-phase commit.

**Kafka offset management**: The stream processor commits its Kafka consumer offsets atomically with the checkpoint. This ensures that on recovery, the consumer resumes from exactly the right offset.

**Exactly-once in Flink**:
1. Flink uses the two-phase commit (2PC) protocol with Kafka sinks.
2. On checkpoint: Flink flushes records to Kafka as a transaction but does not commit.
3. On checkpoint completion: Flink commits the Kafka transaction.
4. On failure before commit: Transaction is aborted; records are not visible to consumers. Replay from checkpoint.

### Partitioning and Parallelism

Stream processing jobs are parallelized by partitioning the input stream. Each partition is processed by one task instance.

**Key-based partitioning**: Route events with the same key to the same task. Required for stateful operations (aggregations, joins) where all events for a key must be co-located.

**Parallelism**: The number of parallel task instances. For Kafka-based input, max parallelism = number of partitions. Increasing partitions allows higher parallelism.

**Shuffle/redistribution**: When an upstream operator's partitioning scheme doesn't match the downstream operator's requirements, data is shuffled across the network. This is expensive (network I/O, serialization).

---

## Key Takeaways

1. **Event time vs processing time is fundamental**: Always use event-time semantics for correct aggregations on out-of-order data. Processing-time aggregations give wrong results when events arrive late.

2. **Watermarks control window firing**: The watermark is the stream processor's belief about event time progress. It determines when windows are safe to close. Too aggressive = late data dropped; too conservative = high result latency.

3. **Tumbling, hopping, and session windows serve different use cases**: Tumbling for regular intervals, hopping for moving averages, session for activity-based grouping.

4. **Stateful operations require state co-location**: All events for a given key must go to the same processor. This constrains parallelism and complicates rebalancing.

5. **RocksDB is the production state backend**: For large state (GBs to TBs per node), RocksDB provides durable, spill-to-disk storage. Critical for long-running stateful Flink jobs.

6. **Checkpointing enables exactly-once with fault tolerance**: Flink's 2PC checkpointing protocol ensures no event is double-processed or skipped, even in the presence of failures.

7. **Netflix Keystone demonstrates event storage + processing separation**: Events are archived to S3 independently of processing. This enables reprocessing buggy jobs from scratch — a powerful operational capability.

8. **Brooklin's connector model enables heterogeneous CDC**: CDC from any source to any sink via pluggable connectors is the key innovation. This decouples data producers from data consumers across diverse technologies.

9. **ksqlDB democratizes stream processing**: SQL over Kafka topics makes streaming accessible to data engineers and analysts who don't know Java/Flink. But for complex jobs, Flink directly is more powerful.

10. **Consumer lag is the primary operational metric**: The gap between latest Kafka offset and consumer's current offset is the single most important health metric for stream processing systems. High lag = falling behind real-time; auto-scaling on lag is standard practice.
