# Time-Series Databases: Goku, AresDB, TimescaleDB, and Gorilla

Time-series databases (TSDBs) are optimized for storing and querying sequences of timestamped data points — metrics, events, telemetry, and sensor readings. Unlike general-purpose databases, TSDBs exploit the temporal nature of data to achieve dramatically better compression, faster ingest, and efficient time-range queries. This document covers four influential TSDBs: Pinterest's Goku, Uber's AresDB, TimescaleDB, and Facebook's Gorilla — each taking a different architectural approach.

---

## Facebook Gorilla

### Overview

Gorilla is Facebook's in-memory time-series database, described in the VLDB 2015 paper "Gorilla: A Fast, Scalable, In-Memory Time Series Database." It powers Facebook's Operational Data Store (ODS) — the internal monitoring and metrics system. Gorilla was designed for **fast reads** during operational incidents (when engineers are actively querying metrics to debug issues) and achieves **12x compression** over raw floating-point storage.

---

### Design Goals

1. **High write throughput**: Accept millions of data points per second from all Facebook services.
2. **Fast reads**: Return time-series data for a time range in milliseconds.
3. **Aggregate queries**: Support rollups (sum, average, count) over time windows.
4. **Fault tolerance**: Survive node failures without data loss.
5. **Compression**: Minimize memory footprint (all data stored in RAM).

**Key tradeoff**: Gorilla sacrifices durability (not immediately crash-safe, relies on HBase for persistence) in favor of in-memory speed.

---

### Architecture

```
[Producers (services)] → [Gorilla Nodes] ← [Query Clients]
                              ↓ (async)
                         [HBase] (durable backup)
```

- **Two Gorilla regions** (for HA): Each data point is written to both; reads can come from either.
- Each node holds a **subset** of time series in memory (sharded by metric key).
- Data is stored in **compressed time series blocks** (one per 2-hour window).
- After 26 hours, data is evicted from Gorilla and only available from HBase.

---

### Delta-of-Delta Timestamp Encoding

Gorilla's most innovative contribution: lossless compression of timestamps by encoding **differences of differences**.

#### Observation
Metrics are typically collected at regular intervals (e.g., every 60 seconds). Timestamps are nearly evenly spaced. The difference between consecutive timestamps is almost always the same constant.

#### Encoding Algorithm
```
Raw timestamps: 1000, 1060, 1120, 1180, 1240, 1260
Deltas:         60,   60,   60,   60,   80
Delta-of-delta: 0,    0,    0,    20
```

1. Store the first timestamp as a 64-bit integer (full value).
2. Store the first delta as-is (14 bits — typical delta is ~60s).
3. For each subsequent timestamp:
   - Compute delta = current_ts - previous_ts.
   - Compute delta-of-delta (DoD) = delta - previous_delta.
   - Encode DoD with variable-length encoding:

| DoD value | Bits used | Encoding |
|-----------|-----------|---------|
| 0 | 1 bit | `0` |
| -63 to 64 | 9 bits | `10` + 7-bit signed int |
| -255 to 256 | 12 bits | `110` + 9-bit signed int |
| -2047 to 2048 | 16 bits | `1110` + 13-bit signed int |
| All others | 36 bits | `1111` + 32-bit signed int |

**Result**: Regular intervals (DoD=0) cost only **1 bit**. Occasional irregular timestamps cost a few bytes. Average: ~1.5 bits per timestamp.

---

### XOR Value Encoding

For the floating-point values (e.g., CPU percentage, request rate):

#### Observation
Consecutive values are often similar. Floating-point numbers that are close together share many bits in IEEE 754 representation.

#### Algorithm
1. Store the first value as a full 64-bit IEEE 754 double.
2. For each subsequent value:
   - Compute XOR with the previous value: `xor = current XOR previous`.
   - If XOR == 0 (same value): encode as `0` (1 bit).
   - If XOR != 0:
     - Find the **leading zeros** and **trailing zeros** of the XOR value.
     - Store just the **meaningful bits** (between leading and trailing zeros).
     - Either reuse the previous block (same leading/trailing zero counts) or define a new block.

```
Block reuse: 1 control bit + meaningful bits
New block: 1 + 5-bit leading zeros count + 6-bit meaningful bits length + meaningful bits
```

**Result**: Values that don't change: 1 bit. Values with small changes: ~few bytes. Average: ~3.5 bits per value.

---

### Overall Compression

| Data | Raw size | Gorilla compressed | Compression ratio |
|------|----------|-------------------|------------------|
| Timestamp | 64 bits | ~1.5 bits | 43x |
| Value | 64 bits | ~3.5 bits | 18x |
| Combined | 128 bits | ~5 bits | ~12x |

This 12x compression means that 12 hours of per-minute data for 10 million metrics (which would normally require ~9.6 GB) fits in ~0.8 GB of RAM.

---

### In-Memory Structure

Each time series is stored as a **linked list of compressed blocks**, each covering a 2-hour window.

```
Series "cpu.usage{host=web01}":
  [Block: 10:00–12:00] → [Block: 12:00–14:00] → [Block: 14:00–16:00]
  (compressed, ~1.5KB)    (compressed)            (open, being written)
```

- The **current block** (most recent 2 hours) is the **head of the list** — held in a write buffer.
- Completed blocks are **sealed** (no more writes) and converted to read-only compressed form.
- Each block stores: count of data points, compressed timestamp stream, compressed value stream.

---

### Read Path

1. Determine which blocks cover the requested time range.
2. Decompress the relevant blocks on the fly.
3. Apply filter/aggregation and return results.
4. Gorilla supports: sum, max, min, count, avg aggregations.

**Optimization**: If the query only needs aggregate statistics (not raw points), Gorilla can compute aggregates during the streaming decompression pass (single pass, no intermediate data structures).

---

### Fault Tolerance

- Data is written to **both** regional Gorilla clusters.
- In-memory data is periodically checkpointed to **local SSD** (write-ahead log of compressed blocks).
- Recovered from SSD on restart (seconds to recover, not minutes).
- For very long-term storage, data flows to **HBase** (HDFS-backed).
- Gorilla prioritizes availability over durability: if both regional nodes crash simultaneously, recent data (since last checkpoint) can be lost.

---

## Pinterest Goku

### Overview

Pinterest built Goku as their own time-series database system (2019), inspired by Gorilla, to handle their internal metrics and monitoring at scale. Goku needed to handle billions of data points per day, support fast ad-hoc queries with filtering on metric dimensions, and provide both real-time and historical data access.

---

### Architecture

```
[Metric Producers] → [Kafka] → [Goku Ingestion Service]
                                        ↓
                              [Hot Tier: In-Memory]     ← Real-time queries (0–24h)
                              [Warm Tier: RocksDB SSD]  ← Recent queries (1–7 days)
                              [Cold Tier: HBase/HDFS]   ← Historical queries (7d+)
```

Goku uses a **tiered storage architecture** — data moves from hot (in-memory, Gorilla-compressed) to warm (RocksDB on SSD) to cold (HBase on HDFS) as it ages.

---

### Hot Tier: In-Memory with Gorilla Compression

- Uses the same **delta-of-delta timestamp encoding** and **XOR value encoding** as Gorilla.
- Stores the most recent 24 hours of data in RAM.
- Supports real-time queries with sub-millisecond latency.
- Data ingested from Kafka in real-time.

---

### Warm Tier: RocksDB

- Data older than 24 hours and newer than 7 days is stored in **RocksDB** on SSD.
- RocksDB is an LSM-tree-based embedded key-value store (by Facebook, widely used for TSDBs).
- Data is stored in Gorilla-compressed blocks in RocksDB — same encoding, just persisted.
- Allows SSD-speed queries for recent-ish data without RAM constraints.
- **Key design**: Metric key → sorted list of compressed time blocks.

---

### Cold Tier: HBase/HDFS

- Data older than 7 days is archived to HBase (backed by HDFS/Colossus).
- Queries against cold tier are slower (seconds vs milliseconds) but HBase can hold petabytes.
- Data may be further pre-aggregated (downsampled) in cold storage to reduce size.

---

### Query Engine

Goku's query engine supports:
- **Tag filtering**: `SELECT avg(cpu.usage) WHERE host='web*' AND dc='us-east'`
- **Time range queries**: Specify start and end timestamps.
- **Aggregations**: sum, avg, max, min, count, percentiles.
- **Rate calculations**: Compute per-second rates from counters.
- **Downsampling**: Reduce resolution (1-minute → 5-minute → 1-hour averages).

#### Distributed Query Execution
1. Query arrives at a **query coordinator**.
2. Coordinator determines which Goku nodes own the requested metrics.
3. Queries are **fan-out** to relevant nodes (hot, warm, or cold tier).
4. Each node runs its local query, applies filters and aggregations.
5. Coordinator **merges** results (final aggregation, sorting).

---

### Compression and Storage Efficiency

- Hot tier: Gorilla compression (~12x) → low memory footprint.
- Warm tier: Gorilla-compressed blocks in RocksDB → SSD-efficient.
- Cold tier: May use additional columnar compression (Parquet-style).

Pinterest reported that Goku achieved significant cost savings over their previous OpenTSDB-based system — primarily by:
1. Using Gorilla compression (12x size reduction).
2. Tiered storage (expensive RAM only for recent data, cheap HDFS for history).
3. Efficient query engine that avoids full scans.

---

## Uber AresDB

### Overview

Uber open-sourced AresDB in 2019 as their real-time analytics database for **GPU-accelerated computation**. AresDB is designed for high-throughput, low-latency OLAP queries over rapidly changing data — primarily for Uber's operations dashboards, surge pricing calculations, and real-time ML feature generation.

---

### Key Innovation: GPU-Accelerated Query Execution

Traditional databases run query computations on CPUs. GPUs offer:
- **Massive parallelism**: GPUs have thousands of cores (vs tens for CPU).
- **High memory bandwidth**: GPU memory bandwidth is 10–20x higher than CPU.
- **SIMD operations**: GPUs can apply the same operation to thousands of data points simultaneously.

AresDB exploits GPU parallelism for:
- **Columnar scans with filtering**: Apply predicates to millions of rows simultaneously.
- **Hash joins**: Build and probe hash tables in parallel.
- **Aggregations**: Group-by + aggregate (sum, count, avg) on massive datasets.

---

### Columnar Storage

AresDB stores data in **columnar format** (column-oriented storage, like Parquet, ORC, or Redshift).

#### Row vs Columnar
```
Row-oriented (OLTP-friendly):
  Row 1: [trip_id=1, driver_id=42, fare=12.50, start_time=1672531200]
  Row 2: [trip_id=2, driver_id=17, fare=8.25,  start_time=1672531260]

Columnar (OLAP-friendly):
  trip_id:    [1, 2, 3, ...]
  driver_id:  [42, 17, 8, ...]
  fare:       [12.50, 8.25, 5.00, ...]
  start_time: [1672531200, 1672531260, 1672531320, ...]
```

For analytics (e.g., `SELECT avg(fare) WHERE driver_id = 42`):
- Row-oriented: Read all columns for all rows, filter, compute avg.
- Columnar: Read only `driver_id` column (filter), then only `fare` column (compute avg).

Columnar is ideal for OLAP: you read only the columns you need.

---

### Upsert Model

AresDB handles real-time data updates via an **upsert** model (update-or-insert).

#### Why Upserts?
Uber's use case: trip data arrives in real-time, but late-arriving updates are common (e.g., driver rating updates a trip record hours after trip completion). The database must handle both new rows and updates to existing rows.

#### Upsert Implementation
AresDB maintains a **primary key index** (a hash map from primary key → row offset) to identify existing rows.

```
Upsert(trip_id=42, fare=15.00, status='completed'):
  1. Look up trip_id=42 in primary key index
  2. If found: Update row at that offset with new values
  3. If not found: Insert new row; update primary key index
```

- This is more complex than append-only TSDBs (like Gorilla) but necessary for Uber's update-heavy workloads.
- AresDB uses a **redo log** (similar to WAL) to buffer upserts before merging them into the columnar store.

---

### Data Organization: Live Store and Archive Store

```
New upserts → [Live Store: in-memory, unsorted rows]
                        ↓ (background archiving)
              [Archive Store: sorted, compressed, on-disk]
```

**Live Store**:
- In-memory buffer for recent upserts.
- Row-oriented (for efficient upsert/update).
- Small (holds last N days of recent updates).

**Archive Store**:
- Sorted by primary key (or time) for efficient range scans.
- Compressed columnar data.
- Stored on disk (but loaded to GPU memory for queries).

**Query execution** merges both stores, with Live Store taking precedence (it has latest values).

---

### GPU Memory and Data Transfer

**The bottleneck**: Getting data from CPU RAM → GPU RAM (PCIe bus) is expensive.

AresDB's optimizations:
1. **Keep frequently queried data in GPU RAM**: Hot columnar data is pre-loaded.
2. **Compressed transfers**: Transfer compressed columns and decompress on GPU.
3. **Batched queries**: Multiple queries share the same data already on GPU.
4. **Delta transfers**: Only transfer changed/new data to GPU, not the entire dataset.

---

### Real-Time Aggregations

AresDB is particularly strong at queries like:
```sql
SELECT city, count(*), avg(fare)
FROM trips
WHERE start_time >= NOW() - INTERVAL 15 MINUTE
GROUP BY city
```

This pattern (time-windowed group-by aggregation) maps perfectly to GPU parallelism:
- All cities' trip records filtered simultaneously by time predicate.
- Group-by implemented as a GPU hash map (build phase: all threads insert simultaneously).
- Aggregation: parallel reduction (tree-based sum/count on thousands of threads).

---

### AresDB Tradeoffs

| Aspect | Detail |
|--------|--------|
| Query performance | Exceptional for OLAP aggregations on large datasets |
| Write performance | Good (live store is in-memory) |
| Update support | First-class (upsert model) |
| GPU requirement | Requires GPU infrastructure — expensive |
| Data size limit | Limited by GPU RAM for hot data |
| Complex queries | SQL-like but not full SQL (joins are limited) |
| Operational complexity | GPU management adds operational overhead |

---

## TimescaleDB

### Overview

TimescaleDB is an **extension to PostgreSQL** that adds time-series optimizations while retaining full SQL compatibility. Released by Timescale, Inc. in 2017, it is positioned as a "SQL database for time-series data" — offering the familiarity of PostgreSQL (indexes, JOINs, user-defined functions, full SQL) with the performance of a specialized TSDB.

---

### Key Innovation: Hypertables

A **hypertable** is TimescaleDB's core abstraction — it looks like a regular PostgreSQL table but is internally partitioned into **chunks**.

#### What are Chunks?
- A chunk is a regular PostgreSQL table that covers a specific **time range** (e.g., 1 week).
- Each chunk also optionally covers a **space range** (e.g., a specific device_id range — "space partitioning").
- The hypertable is a transparent abstraction — users query it like a normal table.

```sql
-- Create a hypertable (just a regular table + one function call)
CREATE TABLE sensor_readings (
  device_id   INT,
  time        TIMESTAMPTZ NOT NULL,
  temperature DOUBLE PRECISION,
  humidity    DOUBLE PRECISION
);

SELECT create_hypertable('sensor_readings', 'time');
-- TimescaleDB takes over — automatically creates chunks
```

#### Chunk Size
- Default chunk interval: 7 days (configurable).
- Smaller chunks: faster writes (smaller index to update), faster drops for data retention.
- Larger chunks: better compression ratios, faster range scans.
- TimescaleDB 2.1+ supports **adaptive chunking** (auto-tunes chunk size based on memory).

---

### Why Chunks Improve Performance

**Problem with plain PostgreSQL for time-series**:
- A single large table with billions of rows has a single massive index (B-tree).
- INSERTs constantly update the index → random writes → poor write throughput.
- Dropping old data requires DELETE + VACUUM → expensive, leaves holes.

**How chunks help**:
1. **Write performance**: Inserts go to the latest chunk only. That chunk's index is small (fits in RAM) → fast index updates.
2. **Query pruning**: TimescaleDB's query planner knows each chunk's time range. A query with a time range WHERE clause only scans relevant chunks. Irrelevant chunks are excluded entirely.
3. **Data retention**: To drop old data, DROP the old chunk (a PostgreSQL table) — instant, no VACUUM needed.
4. **Compression**: Each chunk can be independently compressed.

---

### Chunk Pruning

When you run:
```sql
SELECT avg(temperature)
FROM sensor_readings
WHERE time BETWEEN '2024-01-01' AND '2024-01-08'
  AND device_id = 42;
```

TimescaleDB's planner:
1. Looks at chunk metadata (time range of each chunk).
2. Identifies only chunks that overlap `2024-01-01` to `2024-01-08`.
3. Adds `WHERE` constraints to the execution plan for only those chunks.
4. PostgreSQL's normal query execution handles the rest.

Without chunking: Full table scan over billions of rows.
With chunking: Scan only 1–2 week chunks.

---

### Columnar Compression

TimescaleDB 2.0 introduced **columnar compression** for older chunks.

#### How It Works
- Recent chunks remain **row-oriented** (fast writes).
- Older chunks are compressed to **columnar format** (compress by column using delta-of-delta, XOR, gorilla encoding, dictionary encoding, etc.).
- Compression is per-column, per-chunk.
- Compression factors: 10–20x for typical time-series data.

```sql
-- Enable compression on a hypertable
ALTER TABLE sensor_readings SET (
  timescaledb.compress,
  timescaledb.compress_segmentby = 'device_id',
  timescaledb.compress_orderby = 'time DESC'
);

-- Compress chunks older than 7 days
SELECT add_compression_policy('sensor_readings', INTERVAL '7 days');
```

**Segment-by column**: Data is sorted by `device_id` within a compressed chunk (for fast device-specific queries).

---

### Continuous Aggregates

Continuous aggregates are **materialized views** that are incrementally updated as new data arrives.

```sql
-- Create a continuous aggregate: hourly averages
CREATE MATERIALIZED VIEW hourly_avg_temp
WITH (timescaledb.continuous) AS
SELECT
  device_id,
  time_bucket('1 hour', time) AS bucket,
  avg(temperature) AS avg_temp,
  max(temperature) AS max_temp
FROM sensor_readings
GROUP BY device_id, bucket;

-- Set automatic refresh policy
SELECT add_continuous_aggregate_policy('hourly_avg_temp',
  start_offset => INTERVAL '3 hours',
  end_offset   => INTERVAL '1 hour',
  schedule_interval => INTERVAL '1 hour'
);
```

#### How It Works
- TimescaleDB tracks which time buckets have been materialized.
- On refresh, only new/changed data (since last refresh) is re-aggregated.
- **Incremental materialization**: Does not reprocess the entire history.
- The view stays slightly behind real-time (configurable `end_offset` to avoid partial buckets).

#### Query Routing
- Queries against `hourly_avg_temp` can be served from the materialized data (fast).
- TimescaleDB can **transparently combine** materialized data with real-time data for queries that span both.

---

### Retention Policies

```sql
-- Automatically drop data older than 30 days
SELECT add_retention_policy('sensor_readings', INTERVAL '30 days');
```

- The retention policy job runs periodically, dropping entire old chunks.
- Dropping a chunk = `DROP TABLE` on a partition → instant, no VACUUM, no fragmentation.

---

### Space Partitioning (Multi-Dimensional Chunking)

For very high-cardinality workloads, TimescaleDB supports **space partitioning**:

```sql
SELECT create_hypertable('sensor_readings', 'time',
  partitioning_column => 'device_id',
  number_partitions => 4
);
```

- Creates a grid of chunks: time dimension × space dimension.
- Data for `device_id=42` is grouped in specific chunks (not spread across all time chunks).
- Enables parallelism: different space partitions can be queried/ingested in parallel.

---

### TimescaleDB vs Pure TSDBs

| Feature | TimescaleDB | InfluxDB | Prometheus |
|---------|------------|---------|-----------|
| SQL support | Full PostgreSQL SQL | InfluxQL / Flux | PromQL only |
| JOINs | Yes (PostgreSQL) | Limited | No |
| Data model | Relational + time | Tags/fields/measurements | Labels/metrics |
| Compression | 10–20x | ~3–5x | ~4x |
| Ecosystem | PostgreSQL ecosystem | InfluxData ecosystem | CNCF/monitoring focused |
| Retention policies | Built-in | Built-in | Built-in |
| Continuous aggregates | Yes | Yes (tasks) | Recording rules |
| Best for | Complex queries, multi-table joins, existing PG apps | Pure metrics, IoT, high-cardinality | Infrastructure monitoring |

---

## Key Takeaways

1. **Gorilla's delta-of-delta + XOR encoding** achieves ~12x compression on time-series data by exploiting temporal correlation. Timestamps at regular intervals cost 1 bit (DoD=0). Similar consecutive values cost a few bits (XOR leading/trailing zeros are large). This is the reference algorithm for TSDB compression.

2. **In-memory TSDBs** (Gorilla) offer sub-millisecond query latency for operational monitoring. The tradeoff is limited retention (26 hours in Gorilla) and cost (RAM is expensive). Long-term storage requires a backing store (HBase, HDFS).

3. **Tiered storage** (Goku's hot/warm/cold) is the practical solution: RAM for recent data, SSD (RocksDB) for medium-term, object storage/HBase for history. Each tier uses Gorilla-compressed blocks for consistency.

4. **GPU-accelerated queries** (AresDB) provide orders-of-magnitude speedup for OLAP aggregations by applying the same operation to thousands of data points in parallel. The bottleneck is CPU↔GPU data transfer — keep hot data in GPU RAM.

5. **Columnar storage** is better for analytics than row storage: read only the columns you need, apply SIMD operations, achieve better compression (similar values in a column compress better than heterogeneous row data).

6. **Upsert model** (AresDB) is necessary when data arrives out of order or is updated after initial insert. It requires a primary key index (hash map) to find existing rows — more complex than pure append-only models.

7. **Hypertables + chunks** (TimescaleDB) solve PostgreSQL's time-series scaling problem. Chunks enable: fast writes (small recent-chunk index), chunk pruning (skip old chunks in queries), instant retention (drop old chunks), and independent compression.

8. **Continuous aggregates** (TimescaleDB) are incrementally updated materialized views — only new data is re-aggregated, not the entire history. Essential for dashboard queries that scan large time ranges.

9. **TSDB selection criteria**:
   - Need full SQL + joins: TimescaleDB.
   - Real-time in-memory monitoring: Gorilla / Goku hot tier.
   - GPU hardware available + OLAP aggregations: AresDB.
   - Pure metrics monitoring (k8s, infra): Prometheus/VictoriaMetrics.
   - General time-series at scale: InfluxDB, ClickHouse.

10. **Write path optimization**: TSDBs universally use append-only or LSM-like write paths. Data is never randomly updated in place (except for upsert models like AresDB). This converts random writes to sequential writes, which are orders of magnitude faster on both HDDs and SSDs.
