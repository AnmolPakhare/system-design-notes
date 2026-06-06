# NoSQL Internals: Cassandra, BigTable, and DynamoDB

NoSQL databases were built to address the limitations of relational databases at web scale — horizontal scalability, fault tolerance, and flexible schemas. This document covers the internal architecture and core mechanisms of three landmark NoSQL systems: Apache Cassandra (wide-column store), Google BigTable (the original wide-column system), and Amazon DynamoDB (key-value + document store), all of which have heavily influenced modern distributed database design.

---

## Apache Cassandra

### Overview

Cassandra was originally developed at Facebook (for the Inbox Search feature) and open-sourced in 2008. It is a **wide-column store** inspired by both Amazon Dynamo (for distribution) and Google BigTable (for data model). It is designed for **high write throughput**, **no single point of failure**, and **tunable consistency**.

---

### Key Concepts

#### Wide-Column Data Model
- Data is organized into **keyspaces** (analogous to a database), **tables**, and **rows**.
- Each row has a **partition key** and optional **clustering columns**.
- The partition key determines which node stores the data.
- Clustering columns determine sort order within a partition.
- Unlike RDBMS, different rows in the same table can have different columns (sparse rows).

#### Partition Key and Token Ring
- Every partition key is hashed using a consistent hashing function (e.g., Murmur3) to produce a **token**.
- Tokens are 64-bit integers. The token space forms a **ring** from -2^63 to 2^63-1.
- Each node is assigned a range of tokens. Data whose token falls in that range is owned by that node.

---

### Ring Architecture

```
        Node A (Token 0–25%)
       /                    \
Node D (75–100%)         Node B (25–50%)
       \                    /
        Node C (50–75%)
```

- Nodes are arranged logically in a ring.
- When a client writes data, Cassandra hashes the partition key to find the **coordinator node** (any node can be a coordinator).
- The coordinator routes the request to the **replica nodes** that own the data.

#### Replication Factor (RF)
- RF=3 means data is copied to 3 nodes.
- **SimpleStrategy**: Replicas placed on the next N nodes clockwise on the ring.
- **NetworkTopologyStrategy**: Replicas spread across data centers and racks for fault tolerance.

---

### Consistent Hashing

- Traditional hashing has a problem: adding/removing nodes requires rehashing all keys.
- Consistent hashing maps both keys and nodes onto the same ring.
- When a node is added: only the keys in its new token range move from the next node.
- When a node is removed: only its keys move to adjacent nodes.
- This minimizes data movement during cluster changes.

#### Virtual Nodes (vnodes)
- Instead of one token range per node, each node owns **many small token ranges** (e.g., 256 by default).
- Benefits:
  - Better load balancing (avoids hot spots).
  - Faster bootstrapping when adding nodes.
  - More even distribution after node failure.
- Each physical node owns multiple virtual tokens spread around the ring.

---

### Gossip Protocol

Cassandra uses a **gossip protocol** for cluster membership and node state propagation.

#### How It Works
1. Every second, each node contacts 1–3 random peers.
2. Nodes exchange information about themselves and about nodes they know of.
3. Each piece of information has a **generation number** (timestamp) and **version number** (heartbeat counter).
4. Newer information replaces older. Stale information is discarded.

#### What Gets Gossiped
- Node state: UP, DOWN, JOINING, LEAVING, REMOVED.
- Load information (how much data each node stores).
- Schema version.
- Endpoint state (endpoint + application state map).

#### Benefits
- No central coordinator (no SPOF).
- Scales to hundreds of nodes.
- Failure detection: if a node stops gossiping, it is marked as suspected DOWN after a configurable threshold (phi accrual failure detector).

---

### Tunable Consistency

Cassandra offers **eventual consistency** by default but allows per-operation tuning.

#### Consistency Levels
| Level | Reads | Writes |
|-------|-------|--------|
| ONE | 1 replica responds | 1 replica acknowledges |
| QUORUM | (RF/2)+1 replicas | (RF/2)+1 replicas |
| ALL | All RF replicas | All RF replicas |
| LOCAL_QUORUM | Quorum in local DC | Quorum in local DC |
| EACH_QUORUM | Quorum in each DC | Quorum in each DC |
| ANY | At least 1 node (even hint) | At least 1 node |

#### Strong Consistency Rule
For strong consistency: **R + W > RF**

Example: RF=3, W=QUORUM (2), R=QUORUM (2) → 2+2=4 > 3 ✓

#### Read Repair
- During a read at QUORUM, Cassandra compares responses from multiple replicas.
- If they differ, it uses the **timestamp** (cell-level) to determine the latest value.
- Stale replicas are updated asynchronously (**read repair**) or synchronously (if using `read_repair_chance`).

---

### SSTables (Sorted String Tables)

SSTables are the **immutable on-disk files** that store Cassandra data. They are borrowed from BigTable/LevelDB.

#### Structure of an SSTable
1. **Data.db** — actual row data, sorted by partition key.
2. **Index.db** — sparse index mapping partition keys to offsets in Data.db.
3. **Filter.db** — Bloom filter to quickly check if a key exists in this SSTable.
4. **CompressionInfo.db** — metadata for compressed chunks.
5. **Statistics.db** — metadata (min/max timestamps, partition sizes, etc.).
6. **Summary.db** — in-memory summary of the Index.db for fast binary search.
7. **TOC.txt** — list of all SSTable component files.

#### Why Immutable?
- Writes never modify existing files → no read-before-write.
- Enables high write throughput.
- Enables safe concurrent reads without locking.
- Old data is cleaned up by compaction.

---

### Write Path

```
Client Write
    ↓
Commit Log (WAL) — durability guarantee
    ↓
MemTable (in-memory, sorted structure)
    ↓ (when full, ~128MB)
Flush to SSTable on disk
```

1. **Commit Log (WAL)**: Every write is first appended to the commit log. This ensures durability — if the node crashes before flush, data can be recovered from the log.
2. **MemTable**: In-memory data structure (one per table). Writes are accumulated here, sorted by partition key + clustering columns.
3. **Flush**: When the MemTable exceeds a threshold, it is flushed to a new immutable SSTable on disk.
4. Commit log segments are recycled once all MemTables they cover have been flushed.

---

### Read Path

```
Client Read
    ↓
Row Cache (optional, full partition)
    ↓ (if miss)
MemTable (most recent data)
    ↓
Row Cache → Key Cache → Bloom Filter → Index Summary → Index File → Data File
```

1. Check **Row Cache** (full partition cached — rarely used at scale).
2. Check **MemTable** — most recent unflushed data.
3. For each SSTable:
   a. Check **Bloom Filter** — if it says NO, skip this SSTable entirely.
   b. If MAYBE, check **Key Cache** for offset.
   c. Use **Index Summary** (in-memory) to binary search **Index.db** for offset.
   d. Read from **Data.db** at the found offset.
4. Merge results from all sources using **timestamps** to resolve conflicts.

---

### Compaction

Since SSTables are immutable, data accumulates across multiple files over time. Compaction merges SSTables.

#### Why Compaction?
- Reclaim disk space from deleted/overwritten data (tombstones expire).
- Reduce read amplification (fewer SSTables to check per read).
- Re-sort and merge data.

#### Tombstones
- Cassandra does not delete data in place. A **tombstone** is written as a marker.
- Tombstones are purged during compaction after the **gc_grace_seconds** period (default 10 days).
- This grace period allows deleted data to propagate to all replicas before being physically removed.

#### Compaction Strategies

**1. Size-Tiered Compaction Strategy (STCS)** — Default for write-heavy workloads
- Groups SSTables of similar size into tiers.
- When a tier accumulates enough SSTables (default 4), they are merged into one larger SSTable.
- Result: SSTables grow exponentially in size (1MB → 4MB → 16MB → …).
- Pros: Efficient for write-heavy workloads, minimizes write amplification.
- Cons: Temporary disk space spike (need 2x space during compaction), read amplification grows.

**2. Leveled Compaction Strategy (LCS)** — Default for read-heavy workloads
- Data is organized into levels (L0, L1, L2, …).
- L0: Newly flushed SSTables. L1+: Fixed-size SSTables (default 160MB).
- Each key appears in at most one SSTable per level (except L0).
- Compaction merges L0 into L1, L1 into L2, etc.
- Pros: Fewer SSTables per read, predictable read performance.
- Cons: Higher write amplification (data is rewritten many times as it moves through levels).

**3. Time Window Compaction Strategy (TWCS)** — For time-series data
- Groups SSTables by time window (e.g., 1 day).
- Compacts SSTables within the same time window using STCS.
- Old time windows are never compacted together — TTL'd data can be dropped as entire SSTables.
- Ideal for append-only time-series data where old data expires.

---

### Cassandra Tradeoffs

| Aspect | Cassandra |
|--------|-----------|
| CAP | AP (Available + Partition Tolerant) by default, tunable toward CP |
| Consistency | Eventual by default, tunable to strong |
| Write Performance | Excellent (append-only, in-memory writes) |
| Read Performance | Good for partition key reads; poor for non-PK queries |
| Schema Flexibility | Flexible but still requires careful data modeling |
| Joins | Not supported — denormalization required |
| Transactions | Lightweight transactions (Paxos-based CAS) — expensive |
| Operations | Complex to operate (compaction tuning, gc_grace, etc.) |

---

## Google BigTable

### Overview

BigTable was described in a 2006 Google research paper ("Bigtable: A Distributed Storage System for Structured Data"). It is a **wide-column store** built on top of GFS (Google File System) and uses a tablet-based architecture. It powers Google Search, Google Analytics, Google Earth, and more.

---

### Data Model

BigTable is a **sparse, distributed, persistent, multidimensional sorted map**.

```
(row_key, column_family:column_qualifier, timestamp) → value
```

#### Row Keys
- Arbitrary byte strings (up to 64KB, typically 10–100 bytes).
- Data is sorted **lexicographically** by row key.
- Rows are the unit of atomicity — operations on a single row are atomic.
- Row key design is critical for performance: related rows should have similar prefixes (e.g., reversed domain names: `com.google.www` so pages from the same domain cluster together).

#### Column Families
- Columns are grouped into **column families** (must be declared upfront).
- All data in a column family is stored together on disk (columnar storage within a family).
- Typically few column families (tens), but unlimited columns per family.
- Column key format: `family:qualifier` (e.g., `anchor:cnnsi.com`).

#### Timestamps
- Each cell can have **multiple versions** (timestamped).
- Timestamps are 64-bit integers (microseconds since epoch, or user-assigned).
- Garbage collection policies per column family:
  - Keep last N versions.
  - Keep versions newer than T days.

---

### Architecture

#### Master Server
- Assigns tablets to tablet servers.
- Detects addition/removal of tablet servers.
- Balances load by moving tablets.
- Garbage collects orphaned files in GFS.
- Handles schema changes (table/column family creation).
- **Not in the read/write path** — clients go directly to tablet servers.

#### Tablet Servers
- Each tablet server manages 10–1000 tablets.
- Handles read and write requests for the tablets it manages.
- Splits tablets that grow too large (default ~200MB).
- If a tablet server fails, its tablets are redistributed to other servers.

#### Tablets
- A tablet is a contiguous range of rows.
- Each table is split into multiple tablets (one tablet initially, splits as data grows).
- A tablet contains all data for its row range.
- The location of each tablet is stored in a **three-level hierarchy** (similar to a B-tree):
  1. **Root tablet** (location stored in Chubby — Google's distributed lock service).
  2. **METADATA tablets** (store location of user tablets).
  3. **User tablets** (actual data).

---

### Storage: GFS and SSTables

- BigTable stores data in **GFS** (Google File System, now Colossus).
- Data on disk is stored in **SSTable format** (same concept as Cassandra).
- An SSTable is a sequence of blocks (64KB default) with a block index at the end.
- To find a key: binary search the index to find the block, then binary search within the block.
- SSTables can be **memory-mapped** for fast access.

---

### Write Path

```
Client Write
    ↓
Commit Log (in GFS) — WAL for durability
    ↓
MemTable (in-memory, sorted by row key)
```

1. Write goes to the **commit log** in GFS.
2. Write is then applied to the **MemTable** (in-memory sorted buffer, one per tablet).
3. Reads must merge data from the MemTable and any SSTables.

---

### Compaction

#### Minor Compaction
- When the MemTable grows too large, it is frozen and converted to a new SSTable.
- This SSTable is written to GFS.
- A new empty MemTable starts.
- Goal: Reduce memory usage and limit commit log size.

#### Merging Compaction
- Reads and rewrites a few SSTables + MemTable into one new SSTable.
- Does not fully compact all files — intermediate compaction step.

#### Major Compaction
- Rewrites **all** SSTables into a single new SSTable.
- **Only major compaction truly removes deleted/overwritten data.**
- Produces a clean SSTable with no tombstones or old versions.
- Frees GFS space.

---

### Locality Groups

- Column families can be grouped into **locality groups**.
- Each locality group is stored in a separate set of SSTables.
- Benefit: Columns that are frequently accessed together are in the same SSTable → fewer disk seeks.
- Can mark a locality group as **in-memory** — its SSTables are loaded into memory on tablet server startup (for metadata columns).
- Can set **compression** per locality group (Snappy, zlib, etc.).

---

### BigTable Tradeoffs

| Aspect | BigTable |
|--------|---------|
| Consistency | Strong consistency within a single row |
| Scalability | Petabytes of data, millions of ops/sec |
| Multi-row Transactions | Not supported |
| Schema | Flexible columns but column families declared |
| Query Model | Row key, row range, or column scans only |
| Sorting | Lexicographic by row key — design is critical |
| Dependent on | GFS/Colossus + Chubby — not standalone |

---

## Amazon DynamoDB (Dynamo)

### Overview

The Amazon Dynamo paper (2007, Werner Vogels) described the internal KV store used for Amazon's shopping cart and other services. It is the canonical paper for **highly available key-value stores** and introduced many foundational distributed systems concepts. Note: The public AWS DynamoDB service is inspired by Dynamo but is not the same system.

---

### Consistent Hashing

- Each node is assigned a random position on a virtual ring using a hash function.
- Each key is mapped to the ring by hashing it.
- A key is owned by the first node encountered clockwise from its position.
- Node addition/removal affects only adjacent nodes on the ring.

#### Problem with Basic Consistent Hashing
- Random node placement leads to **uneven load distribution**.
- Heterogeneous nodes (different capacities) are not accounted for.

#### Virtual Nodes (vnodes) Solution
- Each physical node is assigned **multiple virtual nodes** (positions on the ring).
- Higher-capacity nodes can be assigned more virtual nodes.
- Better load distribution: a new node takes a small number of keys from many existing nodes (not a large range from one).
- Failure recovery: a failed node's key ranges are redistributed across many nodes, not just one.

---

### Replication

- Data is replicated to **N** nodes (N is a system-wide parameter, typically 3).
- The coordinator node (first node that owns the key) replicates to the next N-1 nodes clockwise.
- This set of N nodes is called the **preference list**.
- The preference list can skip vnodes of the same physical node to ensure replicas land on distinct physical machines.

---

### Sloppy Quorum

#### Standard Quorum
- Require R reads + W writes > N for consistency.
- Standard quorum: if a node in the preference list is down, the operation fails if quorum cannot be met.

#### Sloppy Quorum (Dynamo's Approach)
- If a node in the top N of the preference list is unavailable, write to the **next available node** on the ring (outside the preference list).
- This "sloppy" write ensures **high availability** at the cost of temporary inconsistency.
- The extra node holds the data with a **hint** about which node it was intended for.
- When the original node recovers, the hint allows the data to be transferred back (**hinted handoff**).

#### Why Sloppy Quorum?
- Amazon's SLA: even during network partitions, shopping cart writes must succeed.
- Availability is prioritized over consistency.
- "Always writable" is the key design goal.

---

### Vector Clocks

Vector clocks provide a mechanism to track **causality** and detect **concurrent updates**.

#### Structure
- A vector clock is a list of `(node, counter)` pairs: `[(node1, v1), (node2, v2), ...]`
- Every time a node updates a value, it increments its own counter in the vector clock.

#### Causality Detection
- Clock A **dominates** Clock B if every entry in A ≥ every entry in B (with at least one strictly greater). This means A is causally after B.
- If neither A dominates B nor B dominates A → **concurrent updates** → conflict must be resolved.

#### Example
```
Initial write by node D1: D([Sx, 1])
Update by node D2: D([Sx, 1], [Sy, 1])
Concurrent update by node D3 (didn't see Sy's update): D([Sx, 1], [Sz, 1])
→ Conflict: Sy update vs Sz update — returned to client for resolution
```

#### Conflict Resolution
- Dynamo returns all conflicting versions to the client on read.
- The client (or application) must **reconcile** the versions (e.g., union for a shopping cart).
- After reconciliation, a new write with a merged vector clock is issued.

#### Clock Truncation
- Vector clocks grow large over time (many nodes may update a key).
- Dynamo truncates: keep only the most recent N `(node, counter)` pairs.
- This can cause missed conflicts in theory, but is acceptable in practice.

---

### Read Repair

- During a read with R replicas, Dynamo may receive different versions.
- After returning the result to the client, it **asynchronously updates stale replicas** with the latest version.
- This is **read repair** — gradually brings replicas back into sync.
- Lazy consistency mechanism (not instantaneous).

---

### Anti-Entropy with Merkle Trees

#### Problem
- After network partitions or node failures, replicas diverge.
- How to efficiently detect and sync diverged data without comparing every key?

#### Merkle Tree Approach
- Each node maintains a **Merkle tree** for each key range it owns.
- A Merkle tree is a hash tree where:
  - Leaf nodes contain hashes of individual key-value pairs.
  - Parent nodes contain hashes of their children.
  - Root = single hash representing the entire key range.
- To compare two nodes: compare their Merkle tree roots.
  - If roots match → data is identical, nothing to sync.
  - If different → recurse into subtrees to find diverged leaves.
- Efficient: only O(log N) comparisons to find diverged keys.

#### Anti-Entropy Process
- Background process compares Merkle trees between replica pairs.
- Identifies diverged keys and syncs them.
- Does not require full data scan — only the differing subtrees are examined.

---

### Eventual Consistency

Dynamo's consistency model:

- **Eventual consistency**: Given no new updates, all replicas will eventually converge to the same value.
- **Conflict resolution**: "Last write wins" (LWW) by timestamp, or vector clocks + application-level merge.
- No distributed transactions.
- No isolation guarantees across multiple keys.
- **BASE** semantics: Basically Available, Soft-state, Eventually consistent (vs ACID).

---

### Consistent Hashing vs. DynamoDB Comparison

| Feature | Cassandra | DynamoDB (Dynamo) |
|---------|-----------|-------------------|
| Data Model | Wide-column | Key-value |
| Hashing | Murmur3, vnodes | MD5, vnodes |
| Consistency | Tunable | Eventual (configurable) |
| Conflict Resolution | Last-write-wins (timestamps) | Vector clocks / LWW |
| Replication | Configurable RF | Configurable N |
| Anti-entropy | Merkle trees + repair | Merkle trees |
| Failure Detection | Gossip + phi accrual | Gossip |
| Transactions | Lightweight (Paxos CAS) | Transactions (new API) |

---

## Key Takeaways

1. **Ring Architecture + Consistent Hashing**: Minimizes data movement when scaling. Virtual nodes improve load balance and failure recovery.

2. **Gossip Protocol**: Decentralized, eventually consistent cluster state propagation. No SPOF, scales to large clusters. Enables failure detection without a central monitor.

3. **Tunable Consistency (Cassandra)**: R + W > RF guarantees strong consistency. Allows trading consistency for availability/latency per operation.

4. **SSTables + MemTable + WAL**: The log-structured merge (LSM) write path gives Cassandra exceptional write throughput by making writes sequential. Reads pay a cost (multiple SSTables to check), mitigated by Bloom filters.

5. **Compaction** is the background process that keeps the LSM tree healthy. STCS is good for writes, LCS for reads, TWCS for time-series. Each has different write and read amplification characteristics.

6. **BigTable's Three-Level Tablet Location Hierarchy**: Avoids overloading a single metadata server while keeping location lookup fast. Master only handles control plane — not in the data path.

7. **Sloppy Quorum + Hinted Handoff**: Dynamo trades strict consistency for "always writable" availability. Hinted handoff enables eventual convergence after node recovery.

8. **Vector Clocks**: Causality tracking without a central clock. Enables detection of concurrent updates that need application-level reconciliation.

9. **Merkle Trees for Anti-Entropy**: Efficient detection of diverged replicas. O(log N) comparison instead of full data scan.

10. **CAP Theorem Placement**:
    - Cassandra (default): AP — Available + Partition tolerant, eventually consistent.
    - BigTable: CP — Consistent + Partition tolerant (relies on Chubby for coordination).
    - Dynamo: AP — Always available, eventually consistent.

11. **Design your data model for your access patterns** — NoSQL does not support ad-hoc queries efficiently. Partition key and clustering column choices in Cassandra, row key design in BigTable, and access patterns in DynamoDB are all first-class design concerns.
