# YouTube Architecture and Scalability

YouTube serves over 500 hours of video uploaded per minute and billions of views per day. Understanding how YouTube scaled from a startup to one of the most trafficked sites on the internet provides critical lessons in distributed systems design. This document covers YouTube's architecture, upload pipeline, Vitess MySQL sharding, CDN serving, and key scalability lessons.

---

## YouTube at Scale — Overview

- Launched 2005; acquired by Google 2006.
- As of 2024: 500+ hours of video uploaded per minute, 2 billion logged-in users per month, 1 billion hours watched per day.
- Primary tech stack (2012 era, public talks): Python (web serving), MySQL (data storage), BigTable (metadata), Vitess (MySQL sharding), Apache Zookeeper (coordination), custom video serving infrastructure.
- CDN: YouTube has its own massive CDN with Google edge caches placed in ISP networks globally (similar to Netflix Open Connect), plus Google's own global fiber backbone.

---

## Video Upload Pipeline

The upload pipeline transforms raw user-submitted video into a multi-quality, CDN-distributed, searchable asset.

### Step 1: Chunked Upload
- Large files cannot be uploaded as single HTTP requests (timeouts, bandwidth drops, file size limits).
- YouTube uses resumable upload protocol (similar to Google APIs resumable upload).
- Process:
  1. Client initiates upload session (POST), gets upload URI.
  2. Client sends video in chunks (1–100 MB each) with `Content-Range` headers.
  3. On network failure: client queries upload status, resumes from last received byte.
- Backend: upload servers receive chunks, write to distributed storage.
- Chunked upload allows browser, mobile app, and YouTube Studio desktop all to reliably upload large files.

### Step 2: Upload to Raw Storage
- Received video immediately written to durable raw storage (Google Colossus — successor to GFS).
- Metadata record created in database: `video_id`, `uploader_id`, `upload_timestamp`, `status=PROCESSING`.
- Upload server publishes message to transcoding queue: `{video_id, raw_storage_path}`.

### Step 3: Virus Scanning and Content Analysis
- Before transcoding begins, video scanned for malware (file-level), CSAM (hash-matching against known databases, PhotoDNA), and copyright content (Content ID).
- Content ID: fingerprints extracted from uploaded video and audio; compared against a database of partner-submitted fingerprints. Match → claim or block depending on partner policy.
- Parallel with transcoding for speed; video may be transcoded but held pending content policy checks.

### Step 4: Transcoding Queue
- Message-driven architecture: upload event → transcoding workers pick up jobs.
- Transcoding priority: new uploads get high priority; re-encodes of existing videos for new formats (e.g., adding AV1 rendition) get lower priority.
- Multiple workers process the video in parallel: each rendition (360p, 480p, 720p, 1080p, 4K) encoded concurrently.
- Segmented encoding: video split into chunks for even more parallelism within a single rendition.
- Codec history: Flash Video (FLV/VP6) → H.264 → VP9 → AV1 (ongoing rollout for new uploads).

### Step 5: Thumbnail Generation
- Multiple thumbnail candidates extracted at regular intervals and at scene-detected boundaries.
- ML models score thumbnails on: face presence, brightness, clarity, predicted click-through rate.
- Users can choose from 3 candidates or (monetized channels) upload custom thumbnail.
- Thumbnails served at multiple resolutions (120px, 320px, 480px, 720px) from separate image CDN.
- Custom thumbnails: resized, optimized (WebP), CDN-cached.

### Step 6: Metadata Storage
- Video metadata: title, description, tags, category, privacy setting, language, chapters.
- Stored in MySQL (via Vitess sharding) for structured queries and user-facing data.
- Search indexing: title, description, tags sent to YouTube's internal search indexing pipeline.
- Recommendations: signals sent to recommendation system (watch history, engagement patterns).

### Step 7: Video Becomes Available
- Once at least one rendition is processed and content checks pass, video status set to `PUBLIC`.
- Manifest files (DASH/HLS) generated or generated on demand.
- CDN pre-warms for popular uploads (channels with large subscriber base).
- Video appears in search, recommendations, subscriptions feed.

---

## CDN and Video Serving

### Google's CDN Infrastructure
- YouTube does not primarily use third-party CDNs (Akamai, CloudFront) — Google operates its own.
- **Google Global Cache (GGC)**: Google-owned servers deployed inside ISP networks (co-located at ISP data centers or IXPs). Similar to Netflix Open Connect.
- When a user in a given ISP watches YouTube, traffic often stays within that ISP's network to a co-located GGC node. Zero transit cost for ISP.
- Reduces RTT to tens of milliseconds for most users.
- Google's private backbone: edge PoPs connected to Google's own undersea and terrestrial fiber network, not public internet.

### Video Serving Architecture
- Video segments stored in Google's distributed storage (Colossus/GCS).
- GGC nodes cache popular video segments (LRU eviction).
- For popular videos: segment likely in GGC cache closest to user.
- For less popular videos (long tail): GGC miss → request to Google data center → Colossus.
- Serving at scale: YouTube serves at aggregate bandwidth of hundreds of terabits per second.

### Adaptive Bitrate at YouTube
- YouTube uses DASH for desktop (Chrome, Firefox) with VP9 or AV1 for 1080p+, H.264 for lower resolutions.
- HLS for iOS/Safari.
- Player bandwidth estimation: YouTube player estimates bandwidth from download speed of segments; switches rendition accordingly.
- Buffer health: player maintains buffer of 30+ seconds of video; starts degrading quality only when buffer threatens to empty.
- QUIC/HTTP3: YouTube was early adopter; reduces HOL blocking, improves performance on lossy networks.

---

## Horizontal Scaling Patterns

### Stateless Web Servers
- YouTube web servers (handling search, browse, video page rendering) are stateless — no session state on the server.
- Any request can be routed to any server; load balancers distribute traffic freely.
- Session data: stored in distributed session store (Redis/memcached) keyed by session cookie.
- Advantages: horizontal scaling is trivial — add more servers behind load balancer; failover is automatic.
- Scaling: YouTube uses Google's global load balancing infrastructure (GFE — Google Front End), anycast-based, routing to nearest healthy data center.

### Read Replicas for MySQL
- MySQL primary handles all writes; multiple read replicas handle read traffic.
- Most YouTube traffic is reads (viewing, searching, browsing) — replicas absorb this load.
- Replication lag: async replication means replicas may be slightly behind primary (milliseconds to seconds).
- Read-your-writes consistency: after a user action (upload, comment), user's own subsequent reads routed to primary or handled via sticky routing briefly.

### Caching Layers
- **Application-level cache**: Python code caches frequently accessed objects in memory (short-lived).
- **Memcached**: distributed cache for database query results, rendered page fragments, user metadata.
- Cache hierarchy: L1 (local process) → L2 (memcached cluster) → MySQL.
- Cache invalidation: on write, explicit invalidation of affected cache keys. Or TTL-based expiry for less critical data.

### Sharding User Data
- User data (accounts, subscriptions, watch history) must be partitioned as user base grows.
- Shard key: user ID. All data for a user lives on the same shard.
- Cross-shard queries (e.g., find all users subscribed to channel X): avoided or handled with denormalization and fan-out.
- Vitess manages MySQL sharding transparently (see next section).

---

## YouTube Vitess — MySQL at Scale

Vitess was created at YouTube to scale MySQL to handle YouTube's database workload. Open-sourced in 2012; now a CNCF graduated project.

### The Problem with Raw MySQL
- Single MySQL instance: limited by CPU/memory/disk of one machine.
- Manual sharding: application code must know which shard to query; complex scatter-gather for range queries; resharding is a nightmare.
- Connection overhead: MySQL is not connection-efficient; each connection consumes significant server resources. Thousands of app servers × many connections = millions of connections MySQL cannot handle.

### Vitess Architecture
- **VTGate**: stateless proxy layer. App servers connect to VTGate (not directly to MySQL). VTGate routes queries to correct shard(s), aggregates results, handles connection multiplexing.
- **VTTablet**: agent running alongside each MySQL instance. Manages the MySQL process, enforces query rules, handles row-based replication, reports health to topology.
- **Topology Service (Zookeeper/etcd)**: stores cluster metadata: shard assignments, tablet locations, schema.
- App servers talk only to VTGate. VTTablet manages MySQL instances. Topology service is the source of truth for cluster state.

### Connection Pooling
- Critical feature: VTGate and VTTablet maintain connection pools to MySQL.
- Thousands of app server connections → VTGate → small pool of connections → MySQL.
- Example: 10,000 app server connections → 100 MySQL connections. Drastically reduces MySQL connection overhead.
- MySQL can serve many more queries/second when not overwhelmed by connection management.

### Query Routing
- VTGate parses SQL and extracts the shard key (e.g., `WHERE user_id = 12345`).
- Looks up shard assignment in topology cache.
- Routes query to correct VTTablet/MySQL shard.
- For scatter queries (no shard key): fan out to all shards, aggregate results.
- Query rewriting: Vitess rewrites queries for MySQL compatibility, adds query timeouts, enforces query rules (blocks dangerous full-table scans).

### Resharding with Vitess
- Adding a shard to an existing Vitess cluster (horizontal resharding):
  1. New shard(s) created; Vitess begins copying data from source shard.
  2. During copy: Vitess reads from source, applies changes.
  3. After copy: Vitess applies binlog events (changes that happened during copy) — catch-up phase.
  4. Switch: Vitess atomically updates topology to route traffic to new shard.
  5. Verification: compare row counts, checksums.
- Online resharding: traffic continues to source shard during migration. Brief switch window (seconds).
- Much safer and faster than manual MySQL resharding.

### Vitess Schema Management
- Schema changes (ALTER TABLE) on MySQL with large tables can be hours of table locks.
- Vitess uses gh-ost or Online DDL support: schema changes applied online without locking.
- gh-ost (GitHub Online Schema Change): creates shadow table, copies data incrementally, swaps atomically.

---

## Recommendation Engine Architecture

YouTube's recommendation engine is central to engagement (70% of watch time from recommendations).

### Candidate Generation
- Neural network (Two-Tower model): user history + context → embedding; video corpus → embedding.
- Approximate nearest neighbor search (ScaNN) finds ~hundreds of candidate videos from millions.
- Input features: recent watch history, search queries, demographic info.
- Output: ~100–200 candidate videos.

### Ranking
- Separate neural network scores candidates on expected engagement (watch time, likes, shares).
- Features: video quality signals, user-video affinity, freshness, diversity.
- Outputs ranked list of ~20–50 videos for the homepage/sidebar.
- Infrastructure: TensorFlow serving, custom ML infrastructure at Google scale.

### Serving
- Recommendations generated at request time (or pre-generated for active users).
- Results cached briefly (minutes) per user — recommendations don't need to be real-time for every page load.
- A/B testing: continuous experiments on recommendation algorithms affecting small % of traffic.

---

## Scalability Lessons (2012 YouTube Talks)

Lessons from Cuong Do's "YouTube Scalability" talk and subsequent engineering blog posts:

### "Fake It Till You Make It"
- Premature optimization is wasteful. Build simple, vertical-scale first, then add horizontal scaling as needed.
- YouTube ran on a single MySQL server far longer than expected before needing to shard.

### Partition Everything
- Anything that doesn't scale as a monolith must be partitioned.
- Video storage, user data, view counts, comments — all eventually needed independent partitioning strategies.

### Approximate When Possible
- Exact view counts are expensive (write on every view). YouTube uses approximate counters, periodically flushed to exact storage.
- HyperLogLog for unique viewer estimates. Exact numbers matter less than they seem.

### Serve Stale Data Intentionally
- Not all data needs to be real-time. View counts shown to users may be minutes old.
- Cache aggressively; accept eventual consistency for non-critical data.

### Cheat: Pre-Compute and Denormalize
- Generating a user's subscription feed by querying all subscriptions at request time is too slow.
- Fan-out on write: when a channel uploads, push notification to all subscriber feeds asynchronously.
- Denormalize: store derived data (subscriber count, view count) redundantly to avoid expensive joins.

### Fail Fast, Degrade Gracefully
- Any component can fail. Design for partial failure.
- If recommendation service is slow, show a simpler list. If comments fail to load, still show video.
- Timeouts everywhere; circuit breakers for dependent services.

### Database Is Not Always the Answer
- In-memory data structures (counters, caches) can handle many access patterns better than DB.
- Async writes: batch counter updates; write to DB less frequently.

---

## Key Takeaways

1. **Chunked/resumable upload** is essential for large file ingestion — it enables reliable uploads over unreliable networks and is the foundation of YouTube's upload experience.
2. **Transcoding is massively parallel** at two levels: multiple renditions in parallel across workers, and within each rendition by splitting the source into segments.
3. **Content ID** (fingerprint matching) runs in parallel with transcoding and is a critical legal/business requirement — it must be fast enough to not delay video availability.
4. **Vitess solved MySQL connection scaling** with a proxy (VTGate) that multiplexes thousands of app connections to a small MySQL connection pool — this pattern is reusable for any connection-expensive database.
5. **Vitess resharding** is online (live traffic continues) and safe (checksums verify migration) — contrast with manual MySQL resharding which requires downtime or extremely careful application-level coordination.
6. **Read replicas absorb the vast majority of DB load** for read-heavy applications — YouTube's ratio of reads to writes is extreme (every view = read; rarely a write).
7. **Stateless web servers** are non-negotiable for horizontal scaling — any session state must be externalized to a distributed store.
8. **Approximate counts with periodic flushes** are how YouTube handles view counts at scale — exact counts would require a lock or compare-and-swap on every single view, which doesn't scale.
9. **Fan-out on write** (push to subscriber feeds on upload) avoids expensive fan-out on read (query all subscriptions at page load time) — at scale, read-time fan-out would be too slow for users with millions of subscribers.
10. **Google's own CDN infrastructure** (GGC in ISP networks) is the key to YouTube's performance — keeping popular video traffic within ISP networks eliminates transit costs and dramatically reduces latency.
