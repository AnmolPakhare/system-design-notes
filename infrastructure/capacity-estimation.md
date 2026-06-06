# Capacity Estimation

Capacity estimation (back-of-envelope calculations) is a critical skill in system design interviews and in real engineering work. The goal is to develop intuition for orders of magnitude — not to arrive at exact numbers, but to determine whether a design is feasible, what bottlenecks to expect, and how to size infrastructure. This document covers Jeff Dean's latency numbers, the estimation framework, common patterns, and worked examples for Twitter, YouTube, and WhatsApp scale.

---

## Jeff Dean's Numbers — Latency Every Engineer Should Know

Jeff Dean (Google Senior Fellow) compiled these numbers to help engineers develop intuition about the relative costs of different operations. Memorize these orders of magnitude.

### The Numbers (circa 2020 — updated from original ~2012 version)

| Operation | Latency | Notes |
|-----------|---------|-------|
| L1 cache reference | 1 ns | CPU on-die cache, 32–64 KB |
| Branch misprediction | 3 ns | CPU pipeline flush |
| L2 cache reference | 4 ns | On-die, 256 KB – 1 MB |
| Mutex lock/unlock | 17 ns | Kernel mutex |
| Main memory reference (RAM) | 100 ns | ~100x L1 cache |
| Compress 1 KB with Snappy | 3 μs (3,000 ns) | Fast compression |
| Read 1 MB sequentially from memory | 9 μs | ~9 GB/s memory bandwidth |
| Read 4 KB randomly from SSD | 150 μs | NVMe SSD random read |
| Read 1 MB sequentially from SSD | 1 ms | NVMe SSD sequential |
| Round trip within same datacenter | 500 μs | Same AZ network RTT |
| Read 1 MB sequentially from spinning disk (HDD) | 2 ms | Sequential HDD read |
| Disk seek (HDD) | 10 ms | Rotational latency + arm movement |
| Send packet CA → Netherlands → CA | 150 ms | Trans-Atlantic round trip |

### What These Numbers Mean for Design

#### Memory vs. Disk
- RAM access is **~100,000x faster than disk seek (HDD)** and ~**1,500x faster than SSD random read**.
- Implication: always try to serve hot data from memory (cache). A single disk seek can cost as much as reading 1,000 values from RAM.
- When cache misses are expensive (cold start, eviction), the system's latency degrades dramatically.

#### Network Within a Datacenter
- **0.5 ms RTT** for intra-datacenter calls. This means you can make ~2,000 RPC calls per second from a single thread (ignoring processing time) while staying under 1 second of total latency budget.
- A system that chains 10 synchronous RPCs incurs 5 ms of network time minimum — even with zero processing time. Design for parallelism (fan-out) when latency matters.

#### Cross-Region Network
- **150 ms trans-Atlantic RTT**. Cross-region synchronous calls are extremely expensive in latency terms.
- A synchronous cross-region write (e.g., synchronously replicating every database write to another region) adds 150 ms to every write's latency.
- Implication: cross-region consistency must use asynchronous replication (accept eventual consistency) or only for rare operations that genuinely need strong global consistency.

#### Disk Seek vs. Sequential Read
- Disk seek = 10 ms. Sequential HDD read of 1 MB = 2 ms.
- If you must read 1 MB from disk, sequential reads are **5x faster** than accessing the same 1 MB via multiple random seeks.
- Implication: store related data physically adjacent on disk. B-tree pages, columnar storage, log-structured merge trees (LSM) are all designed around sequential access patterns.

#### Compression is Cheap
- Compressing 1 KB with Snappy takes 3 μs — much cheaper than a network round trip (500 μs) or disk read.
- Always compress data in transit and at rest for large payloads. The CPU cost is negligible compared to I/O savings.

### Powers-of-Two Reference
| Power | Value | Human-readable |
|-------|-------|----------------|
| 2^10 | 1,024 | ~1 thousand (1 KB) |
| 2^20 | 1,048,576 | ~1 million (1 MB) |
| 2^30 | 1,073,741,824 | ~1 billion (1 GB) |
| 2^40 | ~1 trillion | ~1 TB |
| 2^50 | ~1 quadrillion | ~1 PB |

### Availability Numbers

| Availability | Annual Downtime | Monthly Downtime | Use Case |
|---|---|---|---|
| 99% ("two nines") | 3.65 days | 7.2 hours | Internal tools |
| 99.9% ("three nines") | 8.7 hours | 43.2 minutes | Standard SaaS |
| 99.99% ("four nines") | 52.6 minutes | 4.3 minutes | High-value B2B |
| 99.999% ("five nines") | 5.26 minutes | 26 seconds | Telecom, payments |

---

## Back-of-Envelope Calculations Framework

### The Framework Steps
1. **Clarify the scope**: What features are we estimating? Read-heavy or write-heavy? What's the user base?
2. **Estimate scale assumptions**: Daily active users (DAU), actions per user per day.
3. **Calculate QPS (Queries Per Second)**: `QPS = (DAU × actions/day) / 86,400 seconds/day`.
4. **Calculate storage**: `storage = records × record_size`, accounting for replication factor.
5. **Calculate bandwidth**: `bandwidth = QPS × payload_size`.
6. **Calculate memory for caching**: apply 80/20 rule — cache the hot 20% of data that serves 80% of reads.
7. **Estimate machine count**: given per-machine limits, divide total requirements.

### Key Constants to Memorize
- Seconds per day: **86,400** (round to 100,000 for quick math)
- Seconds per hour: **3,600**
- 1 char = 1 byte (ASCII); 1 Unicode char = 2-4 bytes
- 1 int = 4 bytes; 1 long = 8 bytes; 1 UUID = 16 bytes
- Average photo: **300 KB** (compressed JPEG)
- Average video (1 min, 1080p): **~50-150 MB** (depends on codec/bitrate)
- Average audio message (1 min): **~1 MB** (compressed)
- Average tweet/post text: **~200 bytes**
- Typical server handles: **1,000-10,000 RPS** for CPU-bound; **10,000-100,000 RPS** for I/O-bound with async

---

## Traffic Estimation

### QPS Calculation
```
QPS = (DAU × average_requests_per_user_per_day) / 86,400
Peak QPS ≈ 2x to 3x average QPS (traffic is not uniform)
```

### Read/Write Ratio
- Read-heavy systems (Twitter timeline, Google Search): 100:1 read-write ratio typical.
- Write-heavy systems (logging, event streaming): 1:1 or even write-heavy.
- Mixed (messaging, ride-sharing): varies by feature.

### Traffic Spikes
- Plan for **3–5x peak over average** for consumer applications (assume super-bowl-level spikes).
- For business applications, peak is more predictable (end of month, fiscal quarter end).

---

## Storage Estimation

### Storage Formula
```
storage_per_day = write_QPS × 86,400 × bytes_per_write
total_storage = storage_per_day × retention_days × replication_factor
```

### Replication Factor
- Most systems use 3x replication (3 copies of data): 1 primary + 2 replicas.
- Some use 2x for hot data and 1x (tape/cold storage) for archival.
- Always multiply raw storage by replication factor for true disk requirement.

### Compression
- Text data compresses at 5:1 to 10:1 with gzip/LZ4.
- Video is already compressed — minimal additional savings.
- Factor in compression ratios for storage estimates.

---

## Bandwidth Estimation

### Bandwidth Formula
```
ingress_bandwidth = write_QPS × payload_size_bytes × 8 / 1,000,000  [Mbps]
egress_bandwidth = read_QPS × payload_size_bytes × 8 / 1,000,000    [Mbps]
```

### Bandwidth Reference Points
- A single 10 Gbps NIC: 10,000 Mbps (1.25 GB/s)
- Typical server NIC: 1-10 Gbps (depends on generation)
- CDN edge nodes: 100 Gbps+ aggregate
- Bandwidth is usually the bottleneck for media-heavy workloads (video, images)

---

## Cache Sizing

### 80/20 Rule (Pareto Principle)
- 20% of content accounts for 80% of traffic (popular content is accessed frequently).
- Cache size target: store the hot 20% of total content size.
- `cache_size = 0.2 × total_content_size`

### Cache Hit Rate and Effectiveness
- A 95% hit rate means 95% of reads are served from cache, only 5% hit the database.
- At 1,000,000 RPS with 95% hit rate: 50,000 RPS to the database (manageable) vs 1,000,000 RPS (unmanageable without cache).
- Redis can handle 100,000-1,000,000 ops/sec per node (depending on data size and operation type).

---

## Machine Count Estimation

### Server Sizing Assumptions (interview defaults)
- Commodity server (2024): 32-64 CPU cores, 256 GB RAM, 10 Gbps NIC, 4-16 TB SSD.
- Typical web/app server: handles 10,000 RPS for simple request-response.
- Typical database server (PostgreSQL/MySQL): handles 10,000-50,000 simple queries/second with proper indexing.
- Cache server (Redis): handles 100,000-500,000 ops/sec.

```
num_servers = ceil(peak_QPS / RPS_per_server)
Add 20-30% headroom for safety margin
```

---

## Example: Twitter-Scale Estimation

### Assumptions
- **DAU (Daily Active Users)**: 200 million
- **Tweets per day**: On average, each DAU reads a timeline 5 times per day and posts 0.1 tweets per day (1 tweet per 10 active days)
- **Timeline read**: fetches 20 tweets per request
- **Media**: 20% of tweets contain an image, 5% contain a video
- **Average tweet size**: 280 chars = ~280 bytes text + metadata = ~500 bytes total (without media)

### Write QPS (Tweets)
```
Tweets per day = 200M users × 0.1 tweets/user/day = 20M tweets/day
Write QPS = 20,000,000 / 86,400 ≈ 230 tweet writes/sec
Peak write QPS ≈ 3 × 230 ≈ 700 writes/sec
```
Note: Twitter also processes retweets, likes, follows — total write QPS is ~5,000-10,000 writes/sec across all event types.

### Read QPS (Timeline)
```
Timeline reads per day = 200M users × 5 reads/day = 1B reads/day
Timeline read QPS = 1,000,000,000 / 86,400 ≈ 11,600 reads/sec
Each read fetches 20 tweets → 11,600 × 20 = 232,000 tweet fetches/sec
Peak read QPS ≈ 3 × 11,600 ≈ 35,000 timeline reads/sec
```
**Read:Write ratio ≈ 50:1** — Twitter is heavily read-dominated.

### Storage (Tweets)
```
Tweet size ≈ 500 bytes (text + metadata)
Daily tweet storage = 20M × 500 bytes = 10 GB/day (text only)
Annual tweet storage = 10 GB × 365 = 3.65 TB/year (text)
With 3x replication = ~11 TB/year for text
```

### Media Storage
```
Images: 20% of 20M tweets = 4M images/day × 300 KB = 1.2 TB/day
Videos: 5% of 20M tweets = 1M videos/day × 30 MB (short clip) = 30 TB/day
Total media: ~31 TB/day with 3x replication = ~93 TB/day
Annual media storage ≈ 93 TB × 365 ≈ 34 PB/year
```
Note: Twitter uses CDN (Akamai, Fastly) for media — origin storage is write-once, CDN handles read serving.

### Cache Sizing
```
Active tweets (past week): 20M/day × 7 = 140M tweets
Hot tweets (top 20%): 28M tweets × 500 bytes = 14 GB
Redis can hold this easily — a single 64 GB Redis node caches all hot tweets
For tweet metadata cache: 14 GB is very manageable
```

### Timeline Fan-Out Problem
- A celebrity with 10M followers tweets → must update 10M timelines.
- At 700 writes/sec tweets, if 1% are from celebrities with 1M+ followers: 7 celebrity tweets/sec × 1M followers = 7M fanout writes/sec.
- Twitter solves this with a hybrid approach: pre-compute timelines for most users (push model); for celebrities, use pull model (don't push to all followers, instead fetch celebrity's latest tweets on timeline read).

---

## Example: YouTube-Scale Estimation

### Assumptions
- **DAU**: 50 million (conservative; YouTube is ~2B monthly active users)
- **Video uploads per day**: 500 hours of video uploaded per minute = 720,000 hours/day = 43M minutes/day
- **Video views per day**: 1 billion views/day (YouTube's actual number is ~5B, use 1B for estimation)
- **Average video watched**: 5 minutes per view
- **Video quality**: 360p = ~1 Mbps, 720p = ~5 Mbps, 1080p = ~10 Mbps; assume average 3 Mbps
- **Storage per hour of video (all resolutions)**: ~1.5 GB/hour original + transcoded copies ≈ ~4 GB/hour

### Upload Bandwidth (Ingress)
```
500 hours/minute = 500 × 60 seconds × average_bitrate
Average upload bitrate: 10 Mbps per upload
500 hours/minute × 60 min/hour × ~2 Mbps (original compressed upload) = 60,000 Mbps = 60 Gbps ingress
```

### Storage for Uploads
```
Daily upload: 500 hr/min × 60 min/hr × 24 hr/day = 720,000 hours/day
Storage per hour (raw + transcodes): ~4 GB
Daily storage = 720,000 × 4 GB = 2.88 PB/day
Annual storage = 2.88 PB × 365 ≈ 1,050 PB ≈ 1 exabyte/year
```
YouTube uses tiered storage: hot videos on fast SSDs, old videos on cheap HDDs/cold storage.

### Streaming Bandwidth (Egress)
```
1 billion views/day, average 5 minutes watched
Total watch time = 5B minutes/day = 5 × 10^9 × 60 seconds = 3 × 10^11 seconds/day
Average bitrate = 3 Mbps
Total egress = 3 × 10^11 seconds × 3 × 10^6 bits/second / 8 / 10^12 TB
             = 9 × 10^17 / 8 × 10^12 TB
             = ~112,500 TB/day ≈ 113 PB/day egress bandwidth
```
This is why YouTube needs one of the world's largest CDN networks (Google's own global CDN).

### Read QPS
```
1B views/day / 86,400 = 11,574 video starts/sec
Peak: ~35,000 video starts/sec
Each video start: metadata lookup + video segment requests (HLS/DASH: ~10 segments/minute)
Total segment requests: 35,000 × 10 = 350,000 segment requests/sec peak
```

---

## Example: WhatsApp-Scale Estimation

### Assumptions
- **MAU**: 2 billion monthly active users
- **DAU**: ~1 billion (50% of MAU active daily — WhatsApp has very high DAU/MAU ratio)
- **Messages per user per day**: 40 messages sent, 40 messages received
- **Average message size**: 100 bytes (text), 300 KB (image), 1 MB (voice), 30 MB (video)
- **Message type mix**: 80% text, 15% image, 4% voice, 1% video
- **WhatsApp design**: messages stored on server only until delivered (not permanently like Twitter timeline)

### Message QPS
```
Total messages/day = 1B users × 40 messages = 40B messages/day
Message write QPS = 40,000,000,000 / 86,400 ≈ 463,000 messages/sec
Peak QPS ≈ 3 × 463,000 ≈ 1.4M messages/sec
```
WhatsApp's actual reported number was 27B messages/day in 2012 with ~50 engineers. By 2024 it's far higher.

### Message Storage (Until Delivery)
```
Average time a message waits to be delivered ≈ 1-10 seconds (most users are online)
But offline users may not pick up messages for hours or days
Undelivered messages in-flight at any time:
  Assume 10% of messages sit undelivered for an average of 1 hour
  Messages in-flight = 463,000 messages/sec × 0.1 × 3,600 sec = 166.7M messages
  Storage = 166.7M × 100 bytes (text, worst case) ≈ 16.7 GB — very manageable in memory (Redis)
```

### Media Storage
```
Images: 15% × 463,000 = 69,450 images/sec × 300 KB = 20 GB/sec ingress
Videos: 1% × 463,000 = 4,630 videos/sec × 30 MB = 135 GB/sec ingress
Daily media storage ≈ (20 + 135) GB/sec × 86,400 = 13.4 PB/day
```
WhatsApp stores media temporarily until delivered, then deletes from servers. Long-term: only metadata is retained. This dramatically reduces storage requirements vs. storing all media permanently.

### Connection Handling
```
1B DAU, assume average 5 minutes active per hour → ~83M concurrent connections at any time
Each TCP connection (persistent WebSocket): ~10 KB kernel memory
83M × 10 KB = 830 GB of kernel memory just for connections
Need to distribute across many servers with connection state management
WhatsApp uses Erlang/Elixir (BEAM VM) which handles millions of lightweight processes per node
```

### Server Count Estimate
```
Peak message QPS: 1.4M messages/sec
Messages per server (WhatsApp's architecture handles efficiently with BEAM): ~50,000/sec
Servers needed: 1,400,000 / 50,000 = 28 servers for message routing
(In practice: hundreds of servers for redundancy, geographic distribution, different functions)
```
WhatsApp famously ran with ~50 engineers and a very small number of servers relative to its scale by using Erlang.

---

## Common Estimation Patterns

### URL Shortener (bit.ly scale)
```
Read:Write = 100:1
100M URLs shortened/day → 1,000 write/sec
10B redirects/day → 115,000 read/sec
URL entry: ~500 bytes → 100M × 500 bytes = 50 GB/day → 18 TB/year
Cache: 20% of URLs → 1 GB fits in memory easily
Database: simple key-value lookup, any fast KV store works
```

### Ride-Sharing (Uber/Lyft scale)
```
1M active drivers, reporting location every 4 seconds
Location updates = 1M / 4 = 250,000 writes/sec
Location size = 20 bytes (lat/long + timestamp + driver_id)
Storage = 250,000 × 20 = 5 MB/sec = 18 GB/hour (if stored — usually just latest position in memory)
Use in-memory geo-index (geohash + Redis sorted sets or specialized DB like MongoDB with 2dsphere)
```

### Web Search Index (Google scale)
```
100B web pages × 100 KB average (compressed index terms) = 10 PB raw index
Inverted index (terms → document list): ~20% of raw page size → 2 PB
With replication and serving infrastructure → ~10 PB total storage for search index
Query QPS: 8.5B searches/day → 100,000 queries/sec
```

---

## Key Takeaways

1. **L1 cache (1 ns) → RAM (100 ns) → SSD (150 μs) → HDD seek (10 ms) → network (0.5-150 ms)**: each level is 100x-10,000x slower than the previous. Design to keep hot data at the fastest accessible level.
2. **Back-of-envelope steps**: users → actions/day → QPS → storage/day → bandwidth → cache size → machine count.
3. **Peak QPS is 2-3x average QPS**. Always design for peak. Add 20-30% headroom above peak.
4. **Media storage dominates text storage by orders of magnitude** — video is the most storage and bandwidth intensive workload. CDN is not optional for video platforms.
5. **Read-heavy systems**: add caches (Redis/Memcached), read replicas. Write-heavy systems: partition/shard, use append-only logs (Kafka), denormalize.
6. **The 80/20 rule for caching**: cache 20% of data to serve 80% of requests. Memory is cheap; disk I/O is expensive.
7. **WhatsApp's Erlang lesson**: language/runtime choice can multiply server capacity 10-100x. Architecture decisions (ephemeral message storage) can reduce storage requirements by orders of magnitude.
8. **Always clarify units** in interviews: MB vs MiB, Mbps vs MB/s. Bandwidth in bits (Mbps), storage in bytes (MB, GB, TB). Be explicit.
9. **Replication factor multiplies storage**: 3x replication is standard. A "100 TB data" system actually needs 300 TB of disk.
10. **Cross-region calls cost 150 ms RTT** — synchronous cross-region calls are almost never acceptable in the latency budget of user-facing requests.
