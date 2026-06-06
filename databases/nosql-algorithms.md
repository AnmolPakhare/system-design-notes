# NoSQL Algorithms: HyperLogLog, LSM Trees, SSTable Compaction, and Cassandra Indexing

NoSQL databases rely on a set of clever algorithms and data structures to deliver high throughput, low latency, and efficient storage at scale. This document covers four foundational topics: HyperLogLog for probabilistic cardinality estimation, the Log-Structured Merge (LSM) Tree for write-optimized storage, SSTable compaction strategies, and Cassandra's multi-tiered indexing model. Understanding these deeply is essential for both system design interviews and production NoSQL operations.

---

## HyperLogLog (HLL)

### Overview

HyperLogLog is a **probabilistic data structure** for estimating the **cardinality** (number of distinct elements) in a multiset. It was introduced by Flajolet et al. in 2007. It can estimate cardinalities in the billions using only **~1.5KB of memory** with a typical error rate of ~0.81%.

**Problem it solves**: Counting exact distinct values requires O(n) memory (e.g., a hash set of all values). For 1 billion unique user IDs at 8 bytes each, that's 8GB. HLL gives an approximate answer with ~1KB — a 8,000,000x reduction.

**Use cases**:
- How many unique users visited a page today?
- How many unique IP addresses have we seen?
- Number of distinct search queries in a log.
- Redis `PFCOUNT`, Cassandra's count distinct, Google's data pipelines.

---

### Intuition: Bit Patterns and Max Leading Zeros

The core intuition is based on **probability of observing a bit pattern in a hash output**.

If you hash elements uniformly at random:
- Probability of the first bit being 0 is 1/2.
- Probability of first 2 bits being 00 is 1/4.
- Probability of first k bits being 00...0 is 1/2^k.

**Key insight**: If the maximum number of leading zeros seen in any hash is `k`, then you've likely seen approximately `2^k` distinct elements.

Example:
- If max leading zeros = 3 → estimate ~8 distinct elements.
- If max leading zeros = 10 → estimate ~1024 distinct elements.

But this single-register estimate has very high variance.

---

### Hash Functions

- A good hash function maps input elements to uniformly distributed bit strings.
- HLL typically uses **MurmurHash** or **xxHash** — fast, uniform hash functions.
- The hash output is treated as a random bit string.
- Two elements that hash to the same value are treated as the same element (hash collision → slight overcount, but negligible with good hash functions).
- The hash must be deterministic: same input → same hash → same bucket (explained below).

---

### Buckets (Registers)

To reduce variance from the single estimate, HLL uses **m buckets** (registers).

#### How Buckets Work
1. Take the hash of an element: e.g., a 64-bit hash.
2. Use the **first b bits** of the hash to determine the **bucket index** (b = log2(m)).
   - With m=2048 buckets: use first 11 bits → 2048 possible bucket indices.
3. Use the **remaining bits** to count leading zeros + 1 (the position of the first 1-bit).
4. Update bucket[index] = max(bucket[index], leading_zeros + 1).

After processing all elements, each bucket contains the maximum "leading zeros + 1" seen for elements that hashed to that bucket.

#### Register Size
- Each register stores a small integer (max ~64 for 64-bit hashes).
- With m=2^14 = 16384 registers at 6 bits each: 16384 × 6 bits = ~12KB for ~0.81% error.
- Redis uses 12KB for HLL.

---

### Harmonic Mean Estimation

To estimate cardinality from all m registers:

```
Z = 1 / Σ(2^(-M[j]))   for j = 1 to m

Estimate = α_m × m² × Z
```

Where:
- `M[j]` = value stored in register j.
- `α_m` = bias correction constant depending on m (e.g., 0.7213 for large m).
- The **harmonic mean** dampens the effect of outlier registers with very high values.

#### Why Harmonic Mean?
- The **arithmetic mean** is sensitive to outliers (one bucket with a very large leading-zero count would skew the estimate upward).
- The harmonic mean gives more weight to small values, making the estimator more robust.

---

### Error Rate and Corrections

**Standard error**: `1.04 / sqrt(m)`
- m=16: error ~26%
- m=1024: error ~3.25%
- m=16384: error ~0.81%

#### Small Range Correction (Linear Counting)
- When the estimated cardinality is small relative to m, HLL switches to **Linear Counting** (count empty registers).
- More accurate for small cardinalities.

#### Large Range Correction
- When estimated cardinality approaches 2^32, apply a correction for hash collisions.

---

### Mergeability

One of HLL's most powerful properties: **HLL sketches are mergeable**.

```
HLL(A ∪ B) = merge(HLL(A), HLL(B))
```

Merge = take the max of corresponding registers.

This allows:
- Computing unique users per day, then merging for weekly/monthly counts.
- Distributed computation: each shard computes its own HLL, then merge.

---

### HyperLogLog vs Other Approaches

| Approach | Memory | Accuracy | Mergeable |
|----------|--------|----------|-----------|
| HashSet (exact) | O(n) | Exact | No (expensive) |
| Bitmap | O(max_value/8) | Exact | Yes (bitwise OR) |
| Linear Counting | O(n/ln(n)) | ~0% error | Yes |
| HyperLogLog | O(log log n) | ~0.81% error | Yes |

---

## LSM Tree (Log-Structured Merge Tree)

### Overview

The LSM Tree was proposed by O'Neil et al. in 1996. It is the storage engine behind Cassandra, HBase, RocksDB, LevelDB, InfluxDB, and many other systems. The key insight: **sequential writes are orders of magnitude faster than random writes** on both HDDs and SSDs. LSM trees convert all writes to sequential operations.

---

### Core Components

#### 1. Write-Ahead Log (WAL)
- Every write is **first appended** to the WAL (a sequential log file on disk).
- Provides **durability**: if the process crashes before flushing the MemTable, the WAL allows recovery.
- The WAL is append-only — no random writes.
- WAL segments are deleted once the MemTable they cover has been flushed to an SSTable.

#### 2. MemTable
- An **in-memory, sorted data structure** (typically a Red-Black tree or skip list).
- All writes (inserts, updates, deletes) go to the MemTable after the WAL.
- Sorted by key — enables efficient range queries and ordered flush.
- Size is bounded (e.g., 64MB–256MB). When full, it becomes **immutable** and is replaced by a new empty MemTable.

#### 3. Immutable MemTable (Flush Buffer)
- The full MemTable is marked immutable while a new MemTable takes over writes.
- Flushed to disk as a new **SSTable** (Level 0 file).
- The flush happens in the background — writes are not blocked.

#### 4. SSTables (Sorted String Tables)
- Immutable, sorted, on-disk files.
- Each SSTable is a snapshot of data at a point in time.
- New SSTables are created by:
  - Flushing MemTables.
  - Compaction (merging existing SSTables).
- Level 0 SSTables may have overlapping key ranges.
- Level 1+ SSTables (in leveled compaction) have non-overlapping key ranges per level.

---

### Write Path (Detailed)

```
Write(key, value)
  1. Append (key, value, timestamp) to WAL         → sequential disk I/O
  2. Insert into MemTable (sorted by key)          → in-memory
  3. Acknowledge write to client                   ← fast!
  
  [Background, when MemTable is full]
  4. Mark MemTable as immutable
  5. Create new empty MemTable for new writes
  6. Flush immutable MemTable to SSTable on disk   → sequential disk I/O
  7. Truncate WAL segment covering this MemTable
```

**Key insight**: Steps 1–3 are all sequential or in-memory. The client gets an acknowledgment after step 3. The actual disk flush (step 6) happens asynchronously. This is why LSM trees have **extremely high write throughput**.

#### Deletes
- A delete is a **tombstone** — a special write marker that says "this key is deleted".
- The tombstone is inserted into the MemTable and eventually flushed to an SSTable.
- The actual data is not removed until compaction processes the tombstone.
- This means deleted data takes up space temporarily (until gc_grace_seconds expires in Cassandra).

#### Updates
- An update is just a **new write** with the same key and a newer timestamp.
- The old value still exists in older SSTables until compaction removes it.
- During reads, the newest timestamp wins.

---

### Read Path (Detailed)

```
Read(key)
  1. Check MemTable (most recent data)
  2. Check immutable MemTable (if exists)
  3. For each SSTable (newest to oldest):
     a. Check Bloom filter — if says NO, skip
     b. Check Block index / Key cache
     c. Perform binary search in Index file
     d. Read from Data file
  4. Merge results by timestamp — return newest non-tombstone value
```

**Read amplification**: Must check multiple SSTables. Bloom filters dramatically reduce this in practice.

---

### Bloom Filters in LSM Trees

A Bloom filter is a **probabilistic set membership data structure**.
- `add(key)`: Hash key with k hash functions; set those k bits to 1.
- `query(key)`: Hash key with same k functions; if ALL k bits are 1 → "possibly in set"; if ANY bit is 0 → "definitely not in set".
- **No false negatives** (if a key was added, Bloom filter always says yes).
- **Small false positive rate** (may say yes for keys not in the set — tunable).

In LSM trees:
- Each SSTable has its own Bloom filter.
- On a read, check the Bloom filter BEFORE doing any disk I/O.
- If Bloom says NO → skip this SSTable entirely (saved a disk read).
- Dramatically reduces read amplification for point queries.
- Typical false positive rate: 1% (uses ~10 bits/key).

#### Bloom Filter Math
```
False positive rate p ≈ (1 - e^(-kn/m))^k

Optimal k = (m/n) × ln(2)

Where:
  m = number of bits
  n = number of elements
  k = number of hash functions
```

For 1% false positive rate: ~9.6 bits/element, k≈7 hash functions.

---

### Write Amplification, Read Amplification, Space Amplification

These are the three key tradeoffs in storage engine design (the "RUM conjecture"):

**Write Amplification (WA)**: How many times is each byte of data written to disk?
- LSM: Data is written once to WAL, once per compaction level it moves through.
- LCS: WA can be 10–30x (data rewrites many times moving L0→L1→L2→…).
- STCS: WA is lower (~10x), but read amplification is higher.

**Read Amplification (RA)**: How many disk reads per logical read?
- LSM: Must check MemTable + multiple SSTables. Bloom filters mitigate.
- LCS: Low RA (each level has non-overlapping SSTables, typically 1-2 files per read).
- STCS: Higher RA (many same-sized SSTables may overlap).

**Space Amplification (SA)**: How much disk space does live data use vs actual data size?
- LSM: Old versions and tombstones exist until compaction → SA of 1.1x to 2x.
- During compaction: Temporarily 2x space needed (old + new files co-exist).

---

## SSTable Compaction Strategies

### Why Compaction Matters

Without compaction:
- SSTables accumulate indefinitely → reads must scan all of them.
- Tombstones are never cleaned up → deleted data never reclaimed.
- Old versions of keys coexist with new ones → wasted space.

Compaction is the "housekeeping" of the LSM tree. It:
1. Merges multiple SSTables into fewer, larger ones.
2. Removes superseded versions (only keeps the newest).
3. Removes tombstones (after grace period).
4. Re-sorts data for better locality.

---

### Size-Tiered Compaction Strategy (STCS)

#### Algorithm
1. New SSTables arrive from MemTable flushes — all start at the smallest size (~4MB).
2. When there are `min_threshold` (default 4) SSTables of similar size in the same tier, compact them into one larger SSTable (the sum of their sizes).
3. The larger SSTable moves up to the next tier.
4. Process repeats: when tier N has 4+ SSTables, they merge into one in tier N+1.

#### Tier Progression
```
Tier 0: [4MB, 4MB, 4MB, 4MB] → compact → one 16MB SSTable
Tier 1: [16MB, 16MB, 16MB, 16MB] → compact → one 64MB SSTable
Tier 2: [64MB, 64MB, 64MB, 64MB] → compact → one 256MB SSTable
...
```

#### Write Amplification
- Each byte is compacted log_4(N) times ≈ low.
- Example: 4MB → 16MB → 64MB → 256MB → 1GB = 4 compactions. WA ≈ 4x per tier level.

#### Read Amplification
- At each tier, there can be up to `min_threshold - 1` (3) SSTables not yet compacted.
- A read must check all uncompacted SSTables at each tier.
- In the worst case: log_4(N) tiers × 3 SSTables = many files to check.

#### Disk Space Amplification
- During compaction: need space for both old and new SSTables → 2x temporary spike.
- After compaction: old SSTables deleted.

#### Best For
- **Write-heavy workloads** (time-series, event logging, IoT).
- When data is mostly new (overwrites/deletes are rare).
- When storage space is not a concern.

#### Worst For
- Read-heavy workloads (too many SSTables per tier).
- High tombstone density (tombstones survive longer, wasting space).

---

### Leveled Compaction Strategy (LCS)

#### Algorithm
1. SSTables are organized into **levels** (L0, L1, L2, ...).
2. **L0**: Newly flushed SSTables. Key ranges may overlap. Max size: 4 SSTables (configurable).
3. **L1+**: Fixed-size SSTables (default 160MB each). **Key ranges do not overlap** within a level.
4. When L0 has enough SSTables, or a level exceeds its size limit, compaction is triggered.
5. Compaction: Pick SSTables in L_n with the oldest data, find all overlapping SSTables in L_(n+1), merge them all into new L_(n+1) SSTables.

#### Level Size Targets
```
L1: 160MB (e.g., 1 SSTable of 160MB)
L2: 1600MB (10 SSTables × 160MB each)
L3: 16GB (100 SSTables × 160MB each)
L4: 160GB
...
```
Each level is ~10x the size of the previous (configurable via `sstable_size_in_mb` and multiplier).

#### Non-Overlapping Guarantee
- Within L1+, each key exists in exactly one SSTable per level.
- A read for a key in L1 needs to check **at most 1 SSTable per level**.
- Total read: check MemTable + L0 (up to 4 SSTables) + 1 SSTable per level.
- With 4 levels: read touches at most ~7 SSTables. Far fewer than STCS.

#### Write Amplification
- Data moves from L0 → L1 → L2 → L3 → …
- Each time it moves to the next level, it's merged and rewritten.
- WA can be 10–30x depending on the number of levels.

#### Best For
- **Read-heavy workloads**.
- Workloads with lots of updates to the same keys (overwrites resolved faster).
- Space-constrained environments (keeps data well compacted).

#### Worst For
- Extremely write-heavy workloads (high WA can saturate disk I/O).

---

### Time Window Compaction Strategy (TWCS)

#### Motivation
Time-series data has a distinctive access pattern:
- Data is always written with the **current timestamp**.
- Most reads are for **recent data**.
- Old data is **rarely read** but is often **expired by TTL**.

STCS and LCS are inefficient here: they mix new and old SSTables, making it hard to drop expired data without reading through all keys.

#### Algorithm
1. All incoming SSTables are assigned to a **time window** based on the max timestamp of the data they contain (e.g., 1-day windows).
2. Within a single time window, STCS is applied (merge SSTables of similar sizes).
3. SSTables are **never compacted across different time windows**.
4. When a time window's data fully expires (all TTLs have passed), the **entire SSTable is dropped** without reading a single key.

```
Time Window 1 (day 1): [SST1, SST2, SST3, SST4] → compact to one SST
Time Window 2 (day 2): [SST5, SST6, SST7, SST8] → compact to one SST
...
Day 1 expires → drop entire SST for Time Window 1
```

#### Benefits
- **Drop entire SSTables** when TTL expires (no need to read and filter individual keys).
- Reduces compaction overhead dramatically for time-series.
- Temporal locality: recently written SSTables (hot) are kept separate from old SSTables.

#### Risks
- **Do not use** with non-time-series data or without TTLs — SSTables will accumulate and never be compacted across windows.
- Tombstones from explicit deletes may not be cleaned up (old window SSTables are never merged with new ones).
- Time skew (out-of-order writes with old timestamps) can cause issues — data ends up in the wrong window and is compacted with old data.

---

### Compaction Strategy Comparison

| Strategy | Write Amplification | Read Amplification | Space Amp | Best Use Case |
|----------|--------------------|--------------------|-----------|---------------|
| STCS | Low | High | Medium | Write-heavy |
| LCS | High | Low | Low | Read-heavy |
| TWCS | Very Low | Medium | Low (with TTL) | Time-series with TTL |

---

## Cassandra Indexing

### Overview

Cassandra's query model is fundamentally different from RDBMS. It is designed around **known access patterns**. The indexing hierarchy has four layers: partition keys, clustering columns, secondary indexes, and materialized views.

---

### Partition Keys

#### Role
- The **partition key** determines which node stores the data.
- It is hashed (Murmur3) to produce a token, which maps to a ring position.
- All rows with the same partition key are stored on the **same node** (in the same SSTable partition).

#### Query Implication
- Queries **must include the partition key** in the `WHERE` clause to be efficient.
- Without it, Cassandra does a **full table scan** across all nodes (extremely expensive).
- A partition should ideally be 10MB–100MB. Too large → hot partition; too small → too many partitions.

#### Composite Partition Keys
```sql
CREATE TABLE events (
  date TEXT,
  region TEXT,
  event_id UUID,
  PRIMARY KEY ((date, region), event_id)
);
```
Both `date` AND `region` together form the partition key. Both must be provided for efficient queries.

---

### Clustering Columns

#### Role
- Clustering columns determine the **sort order** of rows **within a partition**.
- Data is stored sorted by clustering columns on disk.
- Enables efficient **range queries** within a partition.

#### Example
```sql
CREATE TABLE sensor_data (
  sensor_id UUID,
  timestamp TIMESTAMP,
  value DOUBLE,
  PRIMARY KEY (sensor_id, timestamp)
) WITH CLUSTERING ORDER BY (timestamp DESC);
```

- `sensor_id` = partition key (which node).
- `timestamp` = clustering column (sort order within partition).
- Query `WHERE sensor_id = X AND timestamp > Y AND timestamp < Z` is efficient.

#### Rules
- Can specify multiple clustering columns (data is sorted by them in order).
- Range queries must follow the **clustering column order** (can't skip a column in a range filter without restrictions).
- `ALLOW FILTERING` can bypass this but causes full partition scans.

---

### Secondary Indexes

#### What They Are
- A secondary index lets you query by a **non-partition-key column**.
- Cassandra creates a **local index** — each node maintains an index for data it owns.
- The index maps `indexed_value → partition_key`.

#### How a Secondary Index Query Works
1. Client queries: `SELECT * FROM users WHERE email = 'x@y.com'`.
2. Coordinator sends the query to **all nodes** (partition is unknown).
3. Each node searches its local secondary index.
4. Results are gathered and returned.

This is a **scatter-gather** operation — hits all nodes. Acceptable if cardinality is low (few distinct values) but catastrophic for high cardinality (unique emails → every node returns at most 1 row but all nodes are contacted).

#### When to Use Secondary Indexes
- Low-cardinality columns (status = 'active'/'inactive', country = 'US').
- Columns that are **often queried together with the partition key** (narrows the search).
- Data volume per indexed value is small.

#### When NOT to Use Secondary Indexes
- High-cardinality unique columns (email, user_id, phone).
- Frequently updated columns (index maintenance overhead).
- Large data volumes per indexed value.

#### Global Secondary Indexes (Cassandra 5+)
- In newer Cassandra versions and SAI (Storage-Attached Indexing), indexes can be more global.
- SAI uses a different internal structure (B-tree / trie-based) and is much more efficient than the legacy 2i.

---

### Materialized Views

#### What They Are
- A materialized view is a **pre-computed table** that represents the same data from a different query perspective.
- Cassandra automatically maintains the view when the base table is updated.

#### Example
```sql
-- Base table: query by user_id
CREATE TABLE users (
  user_id UUID PRIMARY KEY,
  email TEXT,
  name TEXT,
  country TEXT
);

-- Materialized view: query by email
CREATE MATERIALIZED VIEW users_by_email AS
  SELECT * FROM users
  WHERE email IS NOT NULL AND user_id IS NOT NULL
  PRIMARY KEY (email, user_id);
```

Now you can efficiently query: `SELECT * FROM users_by_email WHERE email = 'x@y.com'`.

#### How It Works
- When a write lands on the base table, Cassandra also writes to the materialized view.
- The view write is **not atomic** with the base write — uses a reconciliation process.
- A Paxos-based protocol (lightweight transaction) ensures view consistency.

#### Tradeoffs of Materialized Views
| Aspect | Detail |
|--------|--------|
| Read performance | Excellent — direct partition key lookup |
| Write overhead | Every base table write triggers a view write |
| Consistency | Near-real-time but not strictly consistent with base table |
| Disk usage | View data is replicated separately — extra storage |
| Complexity | Schema changes are harder; view must be dropped and recreated |
| Reliability | View builds can fail; reconciliation needed |

#### When to Use Materialized Views
- When you need to query by multiple different keys.
- When data is read-heavy and writes are less frequent.
- As an alternative to maintaining multiple tables manually (denormalization by hand).

---

### Query Anti-Patterns in Cassandra

1. **`ALLOW FILTERING`**: Forces a full partition scan. Acceptable for small data sets in development; catastrophic in production.

2. **`SELECT *` without partition key**: Full table scan across all nodes.

3. **Unbounded partition growth**: A partition that grows forever (e.g., all events for a user with no time bucketing). Will eventually cause OOM on read.

4. **IN clause on partition keys with many values**: Sends individual queries to many nodes — use token range queries or batch reads instead.

5. **Large batches**: Cassandra batches are not for performance (unlike RDBMS). They provide atomicity across partitions at a high performance cost.

---

### Data Modeling Workflow in Cassandra

1. **Start with access patterns** — what queries will the application run?
2. **Design tables around queries** — one table per query pattern (denormalize).
3. **Choose partition key** to evenly distribute data and support required queries.
4. **Choose clustering columns** for sort order needed by range queries.
5. **Consider materialized views or secondary indexes** only if denormalization is impractical.
6. **Monitor partition sizes** — target 10–100MB, never exceed 100MB in production.

---

## Key Takeaways

1. **HyperLogLog** uses probabilistic bit-pattern counting to estimate cardinality with ~0.81% error using only ~12KB of memory. The harmonic mean of bucket values reduces estimator variance. HLL sketches are **mergeable** — essential for distributed systems and time-window aggregations.

2. **LSM Tree write path** = WAL (durability) → MemTable (speed) → SSTable (persistence). Writes are always sequential → exceptional write throughput. Reads must merge results from MemTable + multiple SSTables.

3. **Bloom filters** are the LSM tree's read optimization. They answer "definitely not here" in O(1) time, allowing reads to skip irrelevant SSTables without any disk I/O.

4. **Tombstones** are the LSM tree's delete mechanism. They persist until compaction cleans them up. Tombstone accumulation is one of the biggest operational challenges in Cassandra (can cause GC pressure, slow reads).

5. **STCS** is optimized for write-heavy workloads — low write amplification but high read amplification. **LCS** is optimized for read-heavy workloads — low read amplification but high write amplification. **TWCS** is optimized for time-series with TTLs — enables dropping entire SSTables when they expire.

6. **Cassandra queries must include the partition key**. Everything else is expensive. This forces data model design driven by access patterns, not entity relationships.

7. **Clustering columns** give you efficient range queries within a partition. This is Cassandra's mechanism for "sorted set" behavior — e.g., get all events for a user between time T1 and T2.

8. **Secondary indexes are scatter-gather** — they contact all nodes. Low cardinality columns are acceptable; high cardinality columns will kill performance. Prefer denormalization (additional tables) over secondary indexes.

9. **Materialized views** automate the dual-write pattern but come with write overhead and eventual consistency caveats. They are best for read-heavy, occasionally-written data that needs multiple access patterns.

10. **The RUM conjecture**: You can optimize for at most two of — **R**ead amplification, **U**pdate (write) amplification, **M**emory (space) amplification. LSM trees optimize for writes at the cost of reads. B-Trees optimize for reads at the cost of writes.
