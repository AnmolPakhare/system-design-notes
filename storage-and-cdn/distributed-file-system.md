# Distributed File Systems

A distributed file system (DFS) stores and manages files across multiple machines, providing a unified namespace, fault tolerance, and high throughput. This document covers the major architectures—GFS/HDFS, Ceph, Amazon S3—and the fundamental tradeoffs between object, block, and file storage.

---

## GFS — Google File System

GFS was published in 2003 and became the blueprint for all large-scale distributed file systems that followed. It was designed for Google's internal workloads: large sequential reads, append-heavy writes, and fault tolerance on commodity hardware.

### Architecture

**Master (single)**
- Stores all file system metadata: namespace, access control, file-to-chunk mapping, chunk locations.
- Does NOT serve file data — it only handles control plane operations.
- Keeps metadata in memory for fast access; metadata changes logged to an operation log on disk.
- Has shadow masters that replicate the log for high availability.
- Metadata includes: file namespace, mapping from file to chunk IDs, current locations of each chunk replica.

**Chunk Servers (many)**
- Store 64 MB chunks on local disk as Linux files.
- Each chunk has a globally unique 64-bit chunk handle assigned by the master.
- Serve read/write requests directly from clients after client gets location from master.
- Report chunk inventory to master on startup and periodically via heartbeats.

**Clients**
- Link in GFS client library.
- Contact master to find chunk server locations.
- Cache chunk location info and communicate directly with chunk servers for data.
- No POSIX compliance required — designed for batch workloads.

### Replication Factor
- Default replication factor: 3 (one primary + two secondaries).
- Master manages replica placement across chunk servers and racks.
- On write: client sends data to a pipeline of chunk servers (not via master).

### Heartbeats
- Chunk servers send heartbeats to master every few seconds.
- Heartbeat carries: list of chunks stored, disk usage, server status.
- Master detects failures when heartbeats stop; schedules re-replication on other chunk servers.

### Rack Awareness
- Master attempts to place replicas on different racks to tolerate rack-level failures (power, switch).
- One replica on the local rack, others on different racks.
- Tradeoff: cross-rack writes use more network bandwidth than intra-rack writes.

### Append-Only Writes
- GFS is optimized for append-only workloads (log aggregation, MapReduce output).
- Random writes are supported but not optimized.
- Atomic record append: GFS guarantees appends are atomic even with concurrent writers; offset chosen by primary.
- Consistency model: GFS relaxes POSIX — files can have padding/duplicate records; applications must handle.

### Consistency Model
- Consistent: all replicas have the same data.
- Defined: consistent AND clients see what was written.
- GFS guarantees defined regions after successful mutations; undefined (but consistent) regions can exist after concurrent writes — clients must handle this.

---

## HDFS — Hadoop Distributed File System

HDFS is an open-source re-implementation of GFS for the Hadoop ecosystem. Same conceptual model with some differences.

### NameNode (master equivalent)
- Single NameNode stores all filesystem metadata in memory.
- Metadata stored in two files: `fsimage` (full snapshot) + `edit log` (incremental changes).
- Secondary NameNode periodically merges fsimage + edits to create new checkpoint — it is NOT a hot standby.
- **HA NameNode** (Hadoop 2+): two NameNodes — active and standby — using shared edit log (NFS or QJM — Quorum Journal Manager).
- Shared edit log written to JournalNodes (odd number, majority quorum). Standby replays log.

### DataNodes (chunk server equivalent)
- Store 128 MB blocks (default; configurable, was 64 MB in early versions).
- Each block replicated to multiple DataNodes (default replication factor: 3).
- Block reports sent to NameNode at startup and periodically.
- Heartbeat every 3 seconds; NameNode marks DataNode dead after ~10 minutes of no heartbeat.

### Block Placement
- First replica: same node as writer (if writer is a DataNode), or random node.
- Second replica: different rack.
- Third replica: same rack as second replica but different node.
- This optimizes for fault tolerance while minimizing cross-rack bandwidth.

### Read Path
1. Client calls `open()` on HDFS client.
2. Client contacts NameNode for block locations (sorted by network distance).
3. Client streams blocks directly from DataNodes, choosing closest replica.
4. On DataNode failure, client picks next replica automatically.

### Write Path
1. Client calls `create()`, NameNode creates empty file in namespace.
2. Client asks NameNode for DataNode list for first block.
3. Client builds a pipeline: DN1 → DN2 → DN3.
4. Client writes data to DN1; DN1 forwards to DN2; DN2 forwards to DN3.
5. Acknowledgments flow back: DN3 → DN2 → DN1 → client.
6. When block is full, repeat for next block.
7. `close()` signals NameNode to complete file.

### HDFS Federation
- Multiple NameNodes, each managing a portion of the namespace (namespace volumes).
- All NameNodes share the same pool of DataNodes.
- Improves scalability beyond single NameNode memory limit.

### Tradeoffs vs GFS
| Aspect | GFS | HDFS |
|--------|-----|------|
| Master | Single master + shadow | Active/Standby NameNode |
| Block size | 64 MB | 128 MB (default) |
| Consistency | Relaxed | Strict single-writer |
| Append | Concurrent atomic appends | Single writer, no concurrent appends (pre-3.x) |
| Ecosystem | Google-internal | Open source / Hadoop |

---

## Ceph Architecture

Ceph is an open-source, software-defined storage platform providing object, block, and file storage from a single unified cluster. It is designed for self-healing, self-managing, and petabyte-scale deployments.

### RADOS — Reliable Autonomic Distributed Object Store
- The core storage layer. All higher-level interfaces (RBD, RGW, CephFS) are built on RADOS.
- Provides a flat namespace of objects, each identified by a pool name + object ID.
- Handles replication, fault tolerance, and recovery autonomously.
- No single point of failure.

### OSDs — Object Storage Daemons
- Each OSD manages one physical disk (or partition).
- Handles: reads/writes to its disk, replication to peer OSDs, recovery, and heartbeats.
- OSDs communicate directly with each other for replication — no central bottleneck.
- Typical cluster: hundreds to thousands of OSDs.
- Reports health to Monitors via heartbeats.

### Monitors (MONs)
- Maintain the authoritative cluster map: monitor map, OSD map, CRUSH map, PG map, MDS map.
- Use Paxos to maintain consensus — typically 3 or 5 Monitors for quorum.
- Clients and OSDs contact Monitors to get/update cluster maps.
- Do NOT serve data — only serve cluster state.
- Relatively lightweight; do not need to be on storage nodes.

### CRUSH Algorithm — Controlled Replication Under Scalable Hashing
- The key innovation in Ceph. Deterministic, pseudo-random placement of data across OSDs.
- No central lookup table required — any client or OSD can compute where data lives.
- Inputs: object ID + pool parameters → outputs: list of OSDs to store replicas.
- Process:
  1. Hash object name → placement group (PG) ID.
  2. Apply CRUSH map to PG ID → list of OSDs.
- CRUSH map encodes cluster topology: datacenter → room → rack → host → OSD.
- Failure domains configurable: spread replicas across racks or datacenters.
- On OSD add/remove: only a fraction of data needs to migrate (no full reshuffle).

### Placement Groups (PGs)
- Intermediate layer between objects and OSDs.
- Many objects → fewer PGs → OSDs.
- Benefits: reduces per-OSD metadata overhead; enables efficient rebalancing.
- PG count is configured per pool. Recommended: ~100 PGs per OSD.
- Each PG maps to a primary OSD + N-1 replica OSDs.

### Replication and Erasure Coding
- Default: 3-way replication (size=3, min_size=2).
- Erasure coding: k data + m coding chunks. Example: 4+2 = can survive 2 OSD failures, stores 1.5x data (vs 3x for replication). More CPU, higher latency, better space efficiency for cold data.

### Ceph Interfaces
- **RBD (RADOS Block Device)**: block storage for VMs. Thin provisioning, snapshots, clones. Used with OpenStack Cinder and Kubernetes PVs.
- **RGW (RADOS Gateway)**: S3 and Swift compatible object storage API. Handles large objects by striping across RADOS objects.
- **CephFS**: POSIX-compliant distributed file system. Uses MDS (Metadata Server) for namespace operations; data stored directly in RADOS. MDS can be clustered for scale.

### Cluster Map Propagation
- Clients cache cluster maps and update lazily when they receive map epochs in OSD replies.
- On OSD failure: Monitors update OSD map; new map epoch propagates to clients on next interaction.
- Avoids polling; clients always know current state with bounded staleness.

---

## Amazon S3 Architecture

S3 is Amazon's object storage service, launched in 2006. It stores objects in buckets with a flat namespace (no real directories — prefixes simulate hierarchy).

### Eventual Consistency → Strong Consistency
- Original S3: read-after-write consistency for new PUTs; eventual consistency for overwrites/deletes.
- December 2020: S3 upgraded to strong read-after-write consistency for all operations at no extra cost.
- Mechanism: S3 uses a version-based consistency model internally; strongly consistent reads check all replicas.

### Multipart Upload
- For objects > 100 MB, multipart upload is recommended. Required for objects > 5 GB.
- Parts can be uploaded in parallel from different clients/threads.
- Each part: minimum 5 MB (except last part).
- Process: `CreateMultipartUpload` → upload parts (get ETags) → `CompleteMultipartUpload` (assembles object).
- Aborted uploads consume storage until explicitly aborted or lifecycle rule cleans them up.
- Benefits: retry individual parts, parallel upload, resume interrupted uploads.

### Presigned URLs
- Temporary URLs granting access to a specific S3 object without requiring AWS credentials.
- Generated by an authorized entity; valid for a specified duration (up to 7 days for standard credentials).
- Use cases: allow browser direct upload (bypasses server), share private content temporarily, avoid exposing bucket to public.
- Signature covers: bucket, key, HTTP method, expiry.

### Storage Classes
| Class | Durability | Availability | Min Storage | Use Case |
|-------|-----------|--------------|-------------|----------|
| S3 Standard | 11 nines | 99.99% | None | Frequently accessed |
| S3 Intelligent-Tiering | 11 nines | 99.9–99.99% | None | Unknown access pattern |
| S3 Standard-IA | 11 nines | 99.9% | 30 days | Infrequent, rapid access |
| S3 One Zone-IA | 11 nines | 99.5% | 30 days | Infrequent, single AZ |
| S3 Glacier Instant | 11 nines | 99.9% | 90 days | Archive with ms retrieval |
| S3 Glacier Flexible | 11 nines | 99.99% | 90 days | Archive, 1–12 hr retrieval |
| S3 Glacier Deep Archive | 11 nines | 99.99% | 180 days | Long-term, 12–48 hr retrieval |

### Lifecycle Policies
- Rules that automatically transition objects between storage classes or expire (delete) objects.
- Example: Standard → Standard-IA after 30 days → Glacier after 90 days → delete after 365 days.
- Also: expire incomplete multipart uploads, delete old versions in versioned buckets.
- Evaluated daily; transitions are not instantaneous.

### S3 Select
- Server-side query to retrieve subset of an object using SQL expressions.
- Supports CSV, JSON, Parquet (with or without compression).
- Reduces data transferred over network — only matching rows/columns returned.
- Use case: query log files or datasets without downloading entire object.
- Similar: Athena for cross-object queries; S3 Select for single-object queries.

### S3 Internal Design (known from public talks)
- Objects stored as blobs across many storage nodes; metadata in a separate highly-available metadata store.
- Bucket namespace is globally unique; bucket creation touches global metadata.
- Durability achieved via multiple AZs, erasure coding within AZ.
- Index layer handles prefix listings; listing very large buckets can be slow (lexicographic scan).

---

## Object vs Block vs File Storage Tradeoffs

### Block Storage
- Exposes raw block devices (like a hard drive).
- OS/application manages the file system on top.
- Examples: AWS EBS, local SSD, SAN (iSCSI, Fibre Channel).
- Latency: lowest (microseconds for local NVMe).
- Use cases: databases (PostgreSQL, MySQL), VMs (OS disks), anything needing low-latency random I/O.
- Tradeoff: attached to one host at a time (EBS); no built-in sharing.

### File Storage
- POSIX file system semantics: directories, files, permissions, locking.
- Examples: NFS, SMB/CIFS, Amazon EFS, Lustre, GPFS.
- Latency: low to medium (network adds overhead vs local block).
- Use cases: shared home directories, lift-and-shift applications, HPC with shared data.
- Tradeoff: scaling to many clients and very large files is complex; metadata operations (ls on large dirs) can be slow.

### Object Storage
- Flat namespace: bucket + key + value (arbitrary bytes) + metadata.
- No hierarchy (prefix simulation only), no locking, no partial overwrites (whole object).
- Examples: S3, GCS, Azure Blob, Ceph RGW, MinIO.
- Latency: higher (tens to hundreds of milliseconds for first byte).
- Throughput: very high for large objects.
- Use cases: media files, backups, data lakes, static web content, ML training data.
- Advantages: unlimited scale, simple API, built-in versioning, lifecycle, replication.
- Tradeoff: not suitable for databases, high-frequency small writes, or POSIX workloads.

### Comparison Table
| Dimension | Block | File | Object |
|-----------|-------|------|--------|
| Access | Device I/O | POSIX syscalls | HTTP REST API |
| Granularity | Sector (512B–4KB) | File/directory | Object (whole) |
| Max size | Volume size | File system limit | 5 TB (S3) |
| Sharing | Single host | Multi-host | Multi-client |
| Latency | Microseconds | Milliseconds | 10s–100s ms |
| Hierarchy | None | Full | Flat (prefixes) |
| Partial write | Yes | Yes | No (full replace) |
| Versioning | No | No (usually) | Yes (S3/GCS) |
| Metadata | Limited | Extended attrs | Rich key-value |
| Scale | TB–PB per volume | TB–PB | Unlimited |
| Cost | Highest $/GB | Medium $/GB | Lowest $/GB |

### When to Choose Each
- **Block**: Relational databases, transactional workloads, VM operating system disks.
- **File**: Shared application state, home directories, legacy apps requiring POSIX, HPC scratch space.
- **Object**: Any large-scale content storage, data lake, backup/archive, CDN origin, microservice asset storage, ML datasets.

---

## Key Takeaways

1. **GFS/HDFS** use a single master/NameNode for metadata with multiple chunk/block servers for data; master is a potential bottleneck but kept lightweight by keeping all metadata in memory and having data flow directly between clients and storage nodes.
2. **Rack awareness** is essential in large clusters — spreading replicas across racks protects against power/switch failures that take out entire racks.
3. **Ceph's CRUSH algorithm** eliminates the need for a central lookup table; any client can independently calculate where data lives, enabling massive horizontal scale without bottlenecks.
4. **Placement groups** are an important indirection layer between objects and OSDs — they make rebalancing efficient because only PG→OSD mappings change, not individual object locations.
5. **S3 achieved strong consistency** in 2020 without extra cost by leveraging a version-based internal system — this eliminated an entire class of read-after-write bugs in application code.
6. **Multipart upload** is critical for large files: parallelism, retry granularity, and the 5 GB single PUT limit all make it mandatory above ~100 MB.
7. **Presigned URLs** allow temporary, scoped access without credential sharing — essential for direct browser-to-S3 uploads in web applications.
8. **S3 storage classes** provide 10x–100x cost savings for cold data; Intelligent-Tiering automates movement with no retrieval charges.
9. **Object storage is not a replacement for block storage**: it lacks POSIX semantics, partial write, and the low latency required by databases.
10. **HDFS HA** requires the Quorum Journal Manager (JournalNodes) pattern — the Secondary NameNode is NOT a hot standby and does not provide HA.
