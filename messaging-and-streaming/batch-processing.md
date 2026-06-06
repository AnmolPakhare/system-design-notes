# Batch Processing: MapReduce, Spark, and Hadoop

Batch processing is the paradigm of processing large, bounded datasets at rest in periodic jobs. Rather than reacting to each event as it arrives, batch systems ingest a dataset, process it in bulk, and produce results. Despite the rise of stream processing, batch processing remains essential for large-scale ETL, ML training pipelines, reporting, and historical data analysis. This document covers Google MapReduce (the foundational paper), Apache Hadoop (the open-source ecosystem), Apache Spark (the modern standard), their architectural tradeoffs, and key use cases.

---

## Why Batch Processing?

**When to use batch over stream**:
- Processing historical data (full dataset, not just recent events).
- ETL jobs that prepare data for analytics warehouses.
- ML training: training a model on months of data is inherently batch.
- Reporting: daily or hourly aggregations that don't need real-time results.
- Correctness-critical computations: batch allows complete data before computing (no late-data issues).
- Reprocessing: when stream processing jobs have bugs, you reprocess with a batch job.

**Scale that drives batch design**:
- Input datasets: terabytes to petabytes.
- Processing time: minutes to hours.
- Cannot fit in memory of a single machine.
- Network I/O between nodes is a major bottleneck.
- Fault tolerance is critical (jobs run for hours; node failures are inevitable).

---

## Google MapReduce

### Background

The MapReduce paper (Dean & Ghemawat, Google, 2004) is one of the most influential systems papers ever written. It described how Google processed petabytes of web crawl data for building the search index using a simple programming model that could be parallelized across thousands of commodity machines.

Key insight: **Most large-scale data processing can be expressed as two operations — Map (filter/transform per record) and Reduce (aggregate across records).** By standardizing on this model, the framework handles parallelization, fault tolerance, and data distribution automatically.

### Programming Model

A MapReduce job consists of two user-defined functions:

**Map Function**:
```
map(key1, value1) → list(key2, value2)
```
- Input: a key-value pair (one record from the input dataset).
- Output: zero or more intermediate key-value pairs.
- Runs independently on each input record — embarrassingly parallel.
- Example: Parse a log line, emit `(user_id, 1)` for each page view.

**Reduce Function**:
```
reduce(key2, list(value2)) → list(value3)
```
- Input: an intermediate key and the list of all values emitted for that key by all mappers.
- Output: the aggregated result for that key.
- Example: Sum all values for a `user_id` → `(user_id, total_pageviews)`.

### The Shuffle Phase (Sort and Group)

Between Map and Reduce is the **Shuffle and Sort** phase — the most expensive part of MapReduce. The framework:

1. **Partitions** intermediate key-value pairs from mappers by key (using a hash partition function).
2. **Sorts** intermediate data by key within each partition.
3. **Transfers** sorted intermediate data from mapper nodes to reducer nodes over the network.
4. **Merges** sorted intermediate data from multiple mappers so each reducer sees all values for its key range.

The shuffle involves heavy network I/O and disk I/O. This is why MapReduce is slow for iterative algorithms — every iteration requires a full shuffle.

### Execution Flow

```
Input Data (split into blocks):
  Block1 → Mapper1 → intermediate (k,v) pairs → sort/partition
  Block2 → Mapper2 → intermediate (k,v) pairs → sort/partition
  Block3 → Mapper3 → intermediate (k,v) pairs → sort/partition
                              ↓ SHUFFLE (network transfer)
  Reducer1: receives all values for keys in range [a-m] → aggregate → output
  Reducer2: receives all values for keys in range [n-z] → aggregate → output
```

### Data Locality Optimization

**The principle**: Move computation to the data, not data to the computation.

HDFS (the storage layer) stores data blocks replicated across multiple nodes. The MapReduce scheduler tries to assign map tasks to nodes that already have the input data block locally. If the data-local node is busy, it assigns to a node in the same rack. If that's also busy, it assigns to any node.

**Why this matters**: Moving 1 TB of data across a network is much slower than reading it from local disk. Data locality is the core scalability optimization in Hadoop-era systems.

### Fault Tolerance

MapReduce uses **task re-execution** for fault tolerance:

- The **JobTracker** (master) monitors task progress via heartbeats.
- If a worker node fails (heartbeat timeout) or a task fails (exception), the JobTracker reschedules the failed task on another node.
- No state is shared between tasks — each task reads from HDFS and writes to HDFS. Re-execution is safe and produces the same result (assuming pure functions).
- A straggler (slow task) is mitigated by **speculative execution**: the framework launches duplicate copies of slow tasks on other nodes. Whichever finishes first is used; the other is killed.

**Why re-execution works**: Map and reduce tasks are **deterministic** and **side-effect free** (ideally). Running a map task twice on the same input produces the same output.

### Combiner (Mini-Reducer)

A **combiner** is an optional optimization that reduces the amount of data shuffled across the network:

- The combiner runs on the mapper node, locally aggregating intermediate output **before** the shuffle.
- Effectively a reduce that runs on the mapper side.
- Must be associative and commutative (same function as reduce, or a compatible one).
- Example: Instead of emitting `(user_id, 1)` for every pageview and summing at the reducer, the combiner sums locally: each mapper emits `(user_id, local_count)`. The reducer sums these partial counts. Network traffic reduced dramatically.

Without combiner: N mappers each emit 1000 `(user_id, 1)` pairs → shuffle 1000N pairs
With combiner: N mappers each emit 1 `(user_id, 1000)` pair → shuffle N pairs (1000x reduction)

### Limitations of MapReduce

1. **Iterative algorithms are slow**: Machine learning (gradient descent, PageRank) requires many passes over data. Each pass is a separate MapReduce job, requiring writing intermediate results to HDFS and reading them back. The disk I/O is the bottleneck.

2. **High latency**: Job startup overhead (JVM startup, task scheduling) means even small jobs take 30-60 seconds. Not suitable for interactive queries.

3. **Rigid two-phase model**: Complex pipelines (filter → join → aggregate → filter) must be expressed as a chain of MapReduce jobs. This is verbose and inefficient.

4. **No in-memory processing**: All intermediate data is written to disk, even when it fits in memory.

5. **Limited expressiveness**: The Map/Reduce API is low-level. Writing a join requires significant boilerplate.

---

## Apache Hadoop Ecosystem

### HDFS (Hadoop Distributed File System)

HDFS is the distributed storage layer for Hadoop. Designed for:
- **Fault tolerance**: Files are replicated across multiple nodes (default replication factor = 3).
- **Sequential access**: Optimized for large sequential reads/writes. Not suitable for random access or small files (high overhead per file).
- **Commodity hardware**: Assumes nodes will fail; handles it in software.

**HDFS Architecture**:

**NameNode** (master): Stores filesystem metadata — file names, directory structure, block locations, replication info. All metadata is in memory → fast lookups. The NameNode is the single point of failure (HA via standby NameNode with shared edit log).

**DataNodes** (workers): Store actual data blocks (default block size: 128 MB). Periodically send block reports and heartbeats to the NameNode. Replicate blocks to peer DataNodes as instructed by NameNode.

**Write path**: Client contacts NameNode → NameNode assigns DataNode locations → Client streams data to first DataNode → DataNode pipelines to second → pipelines to third → client receives ACK.

**Read path**: Client contacts NameNode → NameNode returns block locations (prioritizing nearby nodes) → Client reads directly from DataNodes.

**HDFS is not suitable for**:
- Frequent small writes or random writes (no in-place update).
- Low-latency queries.
- Small files (too much NameNode metadata overhead).

### YARN (Yet Another Resource Negotiator)

YARN is the resource management layer introduced in Hadoop 2 to decouple resource management from MapReduce.

Before YARN: Hadoop could only run MapReduce jobs. The JobTracker managed both resource allocation and job scheduling — tightly coupled.

With YARN: YARN manages cluster resources. Any processing framework (MapReduce, Spark, Flink, Tez) can run on YARN by implementing a YARN application.

**YARN Components**:

**ResourceManager** (master): The central resource allocator. Knows about cluster capacity (total CPU, memory per node). Receives resource requests from ApplicationMasters and allocates containers.

**NodeManager** (per node): Manages resources on a single node. Launches containers, monitors resource usage, reports to ResourceManager.

**ApplicationMaster** (per job): A framework-specific process that manages the execution of a single job. Requests containers from ResourceManager, launches tasks in those containers, monitors task progress, handles failures.

**Container**: An allocation of resources (CPU + memory) on a specific node. A container runs one task (map task, reduce task, Spark executor).

**YARN Resource Allocation Flow**:
1. Client submits job to ResourceManager.
2. ResourceManager starts an ApplicationMaster in a container.
3. ApplicationMaster requests containers for tasks.
4. ResourceManager grants containers on specific NodeManagers.
5. ApplicationMaster launches tasks in those containers.
6. Tasks complete, containers released.

### Hadoop MapReduce (the framework)

With HDFS + YARN, Hadoop MapReduce provides the programming model described in the Google MapReduce section. The key Hadoop-specific details:

- **Input Splits**: HDFS files are split into logical InputSplits (typically one per HDFS block). Each split becomes one map task.
- **RecordReader**: Parses an InputSplit into key-value pairs for the mapper.
- **OutputFormat**: Writes reducer output to HDFS.
- **Counters**: Shared counters (e.g., number of malformed records) aggregated across all tasks.
- **DistributedCache**: Mechanism to distribute small reference files (e.g., lookup tables) to all nodes before the job starts. Avoids small lookups being expressed as joins.

---

## Apache Spark

### Background

Apache Spark was developed at UC Berkeley's AMPLab and open-sourced in 2010. It was designed to address the key limitation of MapReduce: slow iterative processing due to disk I/O between stages.

**Core insight**: Keep data in memory across operations. Represent the computation as a DAG (Directed Acyclic Graph) of transformations and execute them in a pipelined, in-memory fashion.

Result: Spark is typically **10-100x faster than MapReduce** for iterative algorithms and interactive queries.

### RDDs (Resilient Distributed Datasets)

The foundational data abstraction in Spark (Spark 1.x, still present in Spark 2.x/3.x):

**RDD**: An immutable, partitioned collection of elements that can be operated on in parallel. "Resilient" because it can be recomputed from its lineage if a partition is lost.

**Properties**:
- **Immutable**: Once created, an RDD never changes. Transformations produce new RDDs.
- **Partitioned**: Divided across nodes. Each partition is processed by one task.
- **Lazy evaluation**: Transformations are not executed until an action is called. Spark builds a logical plan (DAG) and optimizes it before execution.
- **Lineage graph**: Each RDD remembers how it was derived from parent RDDs. On failure, lost partitions are recomputed by re-executing the lineage.

**Modern Spark**: DataFrames (structured, typed) and Datasets are preferred over raw RDDs. DataFrames use the Catalyst query optimizer, which generates optimized execution plans (similar to a SQL optimizer).

### DAG Execution

Spark represents a job as a **DAG of stages**:

1. **Transformations** build a logical DAG: `rdd.filter(...).map(...).groupByKey(...).mapValues(...)`
2. **An action** (e.g., `collect()`, `saveAsTextFile()`, `count()`) triggers DAG execution.
3. Spark's **DAG Scheduler** analyzes the DAG and divides it into **stages**. A new stage begins wherever there is a **shuffle** (wide transformation that requires data exchange between nodes).
4. Within a stage, transformations are **pipelined** in memory — no intermediate disk write.
5. Between stages, a **shuffle** occurs (similar to MapReduce shuffle): intermediate data is written to disk, partitioned, and transferred to the next stage's executors.

**Why pipelining is faster than MapReduce**: In MapReduce, every step writes to HDFS. In Spark, multiple transformations within a stage are pipelined in memory. Only shuffles require disk + network I/O.

### Transformations vs Actions

**Transformations** (lazy — build the DAG):
- **Narrow transformations**: Each output partition depends on only one input partition. No shuffle. Examples: `map`, `filter`, `flatMap`, `union`. These are pipelined within a stage.
- **Wide transformations (shuffle)**: Output partitions depend on multiple input partitions. Require data redistribution. Examples: `groupByKey`, `reduceByKey`, `join`, `sortByKey`, `repartition`. Each wide transformation creates a new stage boundary.

```python
# All these transformations are lazy - no computation yet
rdd = sc.textFile("hdfs://data/access.log")
filtered = rdd.filter(lambda line: "ERROR" in line)
mapped = filtered.map(lambda line: (extract_user(line), 1))
counted = mapped.reduceByKey(lambda a, b: a + b)  # wide transformation

# Action - triggers execution
result = counted.collect()  # NOW the DAG executes
```

**Actions** (trigger execution):
- `collect()`: Return all elements to driver.
- `count()`: Count elements.
- `saveAsTextFile()`: Write to disk.
- `first()`, `take(n)`: Return first N elements.
- `reduce()`: Aggregate with a function.

### Shuffle in Spark

The shuffle is the most expensive operation in Spark:
1. **Map phase**: Mappers write shuffle files (sorted, partitioned intermediate data) to local disk.
2. **Shuffle write**: Shuffle files are organized by destination partition.
3. **Shuffle read**: Next stage's tasks fetch their partition from all mapper nodes over the network.
4. **Sort/merge**: Fetched data is merged and sorted.

**Shuffle optimization tips**:
- Use `reduceByKey` instead of `groupByKey` + map: `reduceByKey` combines values locally before shuffle (like a combiner in MapReduce). `groupByKey` shuffles all raw values — expensive.
- Broadcast joins: For small lookup tables (< 10 MB), broadcast the table to all executors instead of shuffling the large table. Eliminates the shuffle entirely.
- Repartition strategically: Before a join, repartition both datasets by the join key with the same partition count. Subsequent operations on the same key avoid further shuffles.
- Avoid too many small partitions (task overhead) or too few large partitions (GC pressure, OOM).

### In-Memory Processing and Caching

Spark's killer feature: you can persist (cache) an RDD/DataFrame in memory:

```python
# Cache the DataFrame in memory after first computation
popular_users = df.filter(col("views") > 1000).cache()

# Multiple actions on cached data - no recomputation
popular_users.count()
popular_users.show()
popular_users.write.parquet("hdfs://output")
```

Without caching, each action re-executes the full lineage from scratch. With caching, the result is stored in executor memory (or disk if memory is insufficient — `MEMORY_AND_DISK` storage level).

**Cache storage levels**:
- `MEMORY_ONLY`: Store as deserialized Java objects. Fastest access; highest memory use.
- `MEMORY_AND_DISK`: Spill to disk if memory is insufficient.
- `MEMORY_ONLY_SER`: Serialized format in memory. More compact; slower to deserialize.
- `DISK_ONLY`: Store on disk only.

### Spark Architecture

**Driver**: The process that runs the user's main() function. Creates SparkContext/SparkSession. Constructs the DAG. Communicates with the Cluster Manager to request resources. Schedules tasks on executors.

**Cluster Manager**: Allocates resources. Options: YARN, Mesos, Kubernetes, Spark Standalone.

**Executor**: A JVM process on a worker node. Runs tasks. Stores cached data. Sends results back to driver. Multiple executors per node possible.

**Task**: The smallest unit of work. One task processes one partition of data. Tasks run inside executors.

**Job**: Triggered by one action. Contains one or more stages.
**Stage**: A set of parallel tasks with no shuffle between them.
**Task**: One unit of work = one partition = one task.

### Spark Partitioning

**Default partitioning**: When reading from HDFS, one partition per HDFS block (128 MB). When shuffling, default is `spark.sql.shuffle.partitions` (default: 200).

**Repartitioning**:
- `repartition(n)`: Full shuffle, evenly redistributes data into n partitions.
- `coalesce(n)`: Reduces partition count without full shuffle (merges partitions). Only for reducing.

**Partition count heuristic**: Target 2-4 partitions per CPU core. For shuffle partitions: `total data size / 128 MB`. Tuning partition count is one of the most impactful Spark performance optimizations.

### Spark SQL and DataFrames

Modern Spark programs use DataFrames/Datasets and Spark SQL:
- Typed, structured API.
- **Catalyst optimizer**: Rule-based and cost-based query optimizer that rewrites logical plans into optimized physical plans (predicate pushdown, column pruning, join reordering).
- **Tungsten**: Binary memory format and code generation for CPU efficiency.
- **Adaptive Query Execution (AQE)**: Spark 3.0+ dynamically re-optimizes the plan at runtime based on actual partition statistics (e.g., optimizing join strategy after seeing actual partition sizes).

---

## MapReduce vs Spark: Detailed Comparison

| Dimension | MapReduce | Spark |
|---|---|---|
| **Processing model** | Map → Shuffle → Reduce (two phases) | DAG of transformations (multi-phase) |
| **Intermediate storage** | HDFS (disk) between every step | In-memory between stages (within a stage, pipelined) |
| **Iterative algorithms** | Very slow (disk I/O each iteration) | Fast (cache intermediate results in memory) |
| **Latency** | High (minutes, JVM startup overhead) | Low (seconds for cached data; minutes for cold) |
| **API** | Low-level (Mapper/Reducer classes) | High-level (DataFrame SQL, RDD lambdas) |
| **Fault tolerance** | Task re-execution from HDFS | Lineage-based recomputation; checkpointing for long lineages |
| **Shuffle** | All intermediate data sorted and written to disk | Shuffle still writes to disk, but within-stage pipelined |
| **Memory management** | Limited (JVM heap) | Sophisticated (off-heap with Tungsten, storage levels) |
| **SQL support** | Hive on MapReduce (slow) | Native Spark SQL with Catalyst optimizer |
| **Machine learning** | Mahout (limited, slow) | MLlib (fast, iterative algorithms) |
| **Streaming** | Not supported | Spark Structured Streaming (micro-batch or continuous) |
| **Ecosystem maturity** | Mature, battle-tested | Very mature, industry standard |
| **Resource usage** | Fixed slots (mapper/reducer count set upfront) | Dynamic allocation based on actual needs |

**When MapReduce is still relevant**:
- Legacy systems already built on Hadoop MapReduce.
- Extremely large datasets where memory is the bottleneck and disk-based shuffle is unavoidable anyway.
- Environments where JVM heap memory is very limited.
- When running on Hive (Hive can use Tez or Spark execution engines today — MapReduce is largely obsolete as Hive's engine).

---

## Use Cases for Batch Processing

### ETL (Extract, Transform, Load)

Batch ETL is the dominant use case for Spark and Hadoop.

**Pattern**:
1. **Extract**: Read raw data from source systems (RDBMS, S3, HDFS, Kafka history).
2. **Transform**: Clean, deduplicate, join, aggregate, enrich.
3. **Load**: Write to data warehouse (Snowflake, BigQuery, Redshift) or analytical store (Parquet on S3).

**Example**: Nightly ETL to populate a data warehouse:
- Read 24 hours of event data from S3 (JSON).
- Parse, validate, deduplicate.
- Join with user dimension table and product dimension table.
- Aggregate metrics (daily active users, revenue per product).
- Write Parquet files to S3 → load into Redshift.

**Spark advantages for ETL**:
- Reads many formats (JSON, CSV, Parquet, Avro, ORC).
- DataFrame API + Spark SQL makes transformations concise.
- Catalyst optimizer pushes predicates into file reads (column pruning, partition pruning).
- Parallel writes to S3/HDFS.

### Log Processing

Large-scale log processing is a classic batch use case.

**Pattern**:
- Web servers, application servers, CDN nodes generate terabytes of access logs per day.
- Batch job reads compressed logs from S3/HDFS.
- Parse log lines (regex or structured parsing).
- Aggregate: count 5xx errors per service, per hour; identify top failing endpoints; compute P99 latency.
- Write results to metrics store or data warehouse.

**MapReduce era**: Each log processing job was a separate MapReduce job. Slow iteration.
**Spark era**: Complex multi-step log analysis in a single Spark job, 10-100x faster.

**Key considerations**:
- Logs may be malformed — need robust error handling (count and skip bad records).
- Timestamps require time zone handling.
- Partial logs (incomplete lines at file boundaries) require special handling.

### ML Training Data Preparation

Machine learning models require large, clean, feature-engineered datasets. Batch processing prepares these.

**Pipeline**:
1. **Data collection**: Raw events from Kafka → S3 (batch archival).
2. **Label generation**: Join event data with outcome data (e.g., did the user convert?).
3. **Feature engineering**: Compute features per user per session: click rate, time on page, recency, frequency.
4. **Deduplication**: Remove duplicate training examples.
5. **Train/validation/test split**: Partition by time (not random) to avoid data leakage.
6. **Serialization**: Write to TFRecords or Parquet for fast I/O during training.

**Why batch**: ML training datasets are large (often months of data). Feature computation over a large time window (e.g., "user's 30-day average purchase value") is inherently batch. Training itself is not a streaming problem.

**Spark MLlib**: Provides distributed implementations of common ML algorithms (linear regression, random forests, k-means) that run on Spark's execution engine. For deep learning, Spark prepares the data; training is done on GPU clusters.

### Large-Scale Data Aggregation

Aggregating metrics for reporting and analytics:
- Daily active users, monthly active users.
- Revenue by region, product, channel.
- Funnel analysis (conversion rates through multi-step flows).
- Cohort analysis (retention curves).

These are typically batch jobs because:
- Complete data for a time window is needed (e.g., monthly rollup needs all 30 days of data).
- Results are needed once (daily report) not continuously.
- The aggregation is resource-intensive and doesn't need to run in real time.

### Data Compaction and Maintenance

- **Small file problem**: Streaming pipelines often write many small files to S3. Spark batch jobs compact them into fewer, larger Parquet files for efficient downstream reads.
- **Schema evolution**: When adding a new column to a dataset, a batch job backfills the historical data.
- **Data repair**: When a bug is found in stream processing, a batch job reprocesses historical data to produce corrected output.

---

## Key Takeaways

1. **MapReduce's core contribution is fault tolerance via re-execution**: Any task can fail and be re-executed safely because tasks are pure functions reading from and writing to durable storage.

2. **The shuffle is the most expensive operation in both MapReduce and Spark**: Minimize shuffles by using combiners (MapReduce), `reduceByKey` instead of `groupByKey` (Spark), and broadcast joins for small tables.

3. **Data locality is why Hadoop stores compute and storage on the same machines**: Moving computation is cheaper than moving terabytes of data across a network.

4. **Spark's in-memory model makes iterative algorithms practical**: MapReduce's disk-based intermediate storage made ML algorithms impractical; Spark's RDD caching solved this.

5. **Spark's DAG execution is fundamentally more expressive than MapReduce's two-phase model**: Complex pipelines are expressed as a single DAG instead of a chain of separate jobs.

6. **YARN decoupled resource management from the processing model**: This allowed Spark, Flink, and others to run on Hadoop clusters without reimplementing resource management.

7. **Partition count is the most impactful tuning parameter in Spark**: Too few partitions = underutilized cluster; too many = excessive task overhead. Target 2-4 partitions per CPU core, 100-200 MB per partition.

8. **Broadcast joins eliminate shuffle for small tables**: When joining a large table with a small lookup table, broadcasting the small table to all executors avoids the expensive shuffle. This is one of the highest-impact optimizations.

9. **Adaptive Query Execution (Spark 3.0+) reduces manual tuning**: AQE automatically adjusts partition count, join strategy, and skew handling at runtime based on actual data statistics.

10. **Batch and stream processing are complementary**: The Lambda Architecture (batch layer + speed layer) and Kappa Architecture (stream-only with reprocessing capability) are two approaches to combining both. Most modern systems use Spark for batch and Flink or Spark Structured Streaming for real-time, sharing the same codebase where possible.
