# Redis In-Memory Data Store

Redis (Remote Dictionary Server) is an open-source, in-memory data structure store used as a database, cache, message broker, and streaming engine. Created by Salvatore Sanfilippo in 2009. This document covers Redis data structures, persistence, clustering, sentinel, and real-world use cases.

---

## Redis Data Structures

Redis is not just a simple key-value store. It supports rich data structures, each with purpose-built commands that enable powerful operations server-side without round-trips.

### Strings
- The simplest type: binary-safe, up to 512 MB.
- Common commands: `SET`, `GET`, `INCR`, `DECR`, `INCRBY`, `APPEND`, `STRLEN`, `GETSET`, `SETNX`, `SETEX`.
- Atomic increment: `INCR key` is atomic — no race conditions for counters.
- Expiry: `SET key value EX 3600` or `EXPIRE key 3600`.
- Use cases: page view counters, API response caching, feature flags, simple session tokens.
- Encoding internally: int (for integer values), embstr (short strings ≤44 bytes), raw (larger strings).

### Hashes
- Map between field-value pairs within a single key. Like a dictionary of dictionaries.
- Commands: `HSET`, `HGET`, `HMSET`, `HMGET`, `HGETALL`, `HDEL`, `HEXISTS`, `HLEN`, `HINCRBY`.
- Efficient for representing objects (user profile, product details).
- Memory efficient for small hashes (ziplist encoding ≤128 fields, ≤64 bytes per value).
- Use case: user session objects (`user:123 → {name, email, preferences, last_login}`).
- Use case: product catalog items with multiple attributes.

### Lists
- Doubly linked list of strings. Supports push/pop from both ends.
- Commands: `LPUSH`, `RPUSH`, `LPOP`, `RPOP`, `LRANGE`, `LLEN`, `LINDEX`, `LINSERT`, `LREM`.
- Blocking variants: `BLPOP`, `BRPOP` — block until element available (message queue pattern).
- O(1) push/pop from either end; O(N) for index-based access.
- Use cases: activity feeds (recent N items), job queues (RPUSH to enqueue, BLPOP to dequeue), log buffering.
- Encoding: ziplist for small lists, quicklist (linked list of ziplists) for larger ones.

### Sets
- Unordered collection of unique strings. Supports O(1) add/remove/test.
- Commands: `SADD`, `SREM`, `SMEMBERS`, `SISMEMBER`, `SCARD`, `SUNION`, `SINTER`, `SDIFF`, `SRANDMEMBER`, `SPOP`.
- Set algebra: union, intersection, difference — powerful for relationship queries.
- Use cases: tags on articles, unique visitors per day, mutual friends computation, blacklists.
- Example: find users who follow both user A and user B → `SINTER followers:userA followers:userB`.
- Encoding: intset (all integers, ≤512 elements), hashtable otherwise.

### Sorted Sets (ZSets)
- Like sets but each member has a floating-point score. Members are unique; scores can repeat.
- Ordered by score (ascending). O(log N) for most operations.
- Commands: `ZADD`, `ZREM`, `ZSCORE`, `ZRANK`, `ZREVRANK`, `ZRANGE`, `ZREVRANGE`, `ZRANGEBYSCORE`, `ZINCRBY`, `ZCOUNT`, `ZPOPMIN`, `ZPOPMAX`.
- Use cases: leaderboards (score = game score), rate limiting (score = timestamp), priority queues (score = priority), time-series indexes.
- Leaderboard: `ZADD leaderboard 9500 "playerX"` → `ZREVRANGE leaderboard 0 9 WITHSCORES` for top 10.
- Encoding: ziplist (≤128 members, ≤64 bytes), skiplist + hashtable otherwise.
- Skiplist: probabilistic data structure enabling O(log N) rank/range queries.

### Bitmaps
- Not a standalone type — implemented on top of strings.
- String treated as array of bits. Commands: `SETBIT`, `GETBIT`, `BITCOUNT`, `BITOP`, `BITPOS`.
- Very memory efficient: 1 bit per user → 100M users = 12.5 MB.
- Use cases: daily active users (bit per user per day), feature flags per user, bloom filter approximation.
- Example: DAU for Jan 1: `SETBIT dau:20240101 userId 1`. Count: `BITCOUNT dau:20240101`.
- Multiple days intersection: `BITOP AND result dau:20240101 dau:20240102` → users active both days.

### HyperLogLog
- Probabilistic data structure for approximate cardinality estimation (count distinct).
- Uses constant memory: ~12 KB per key regardless of number of elements tracked.
- Error rate: ±0.81%.
- Commands: `PFADD`, `PFCOUNT`, `PFMERGE`.
- Use case: count unique visitors to a page (exact count would require storing all IPs).
- Cannot retrieve individual elements — only count.
- Example: `PFADD visitors:page:/home user1 user2 user3` → `PFCOUNT visitors:page:/home`.

### Streams
- Append-only log data structure. Each entry has a unique auto-generated ID (timestamp + sequence).
- Commands: `XADD`, `XREAD`, `XRANGE`, `XREVRANGE`, `XLEN`, `XTRIM`, `XDEL`.
- Consumer Groups: `XGROUP CREATE`, `XREADGROUP`, `XACK` — Kafka-style consumer groups.
- Each consumer in a group gets different messages; messages must be ACKed or redelivered.
- Use cases: event sourcing, audit logs, activity streams, IoT sensor data, microservice event bus.
- Compared to Pub/Sub: streams persist messages, support replay, support consumer groups (at-least-once delivery). Pub/Sub is fire-and-forget.

### Geospatial Indexes
- Store longitude/latitude coordinates and query by distance or bounding box.
- Implemented as a sorted set with GeoHash scores.
- Commands: `GEOADD`, `GEODIST`, `GEOPOS`, `GEOSEARCH` (replaces GEORADIUS).
- Use cases: find nearby stores, delivery radius queries, location-based features.
- Example: `GEOADD stores 77.5946 12.9716 "store:bangalore"` → `GEOSEARCH stores FROMMEMBER "store:bangalore" BYRADIUS 5 km ASC COUNT 10`.

---

## Redis Persistence

Redis is an in-memory store but provides persistence options to survive restarts.

### RDB — Redis Database Snapshots
- Point-in-time snapshot of the dataset, saved as a compact binary file (`dump.rdb`).
- **How it works**: Redis forks a child process; child writes snapshot to disk while parent continues serving requests. Copy-on-write semantics; parent's memory not blocked.
- Configured by save rules: `save 900 1` (save if 1 key changed in 900s), `save 300 10`, `save 60 10000`.
- Manual trigger: `BGSAVE` (background), `SAVE` (blocking — avoid in production).
- **Pros**: compact file, fast restart (load entire RDB at startup), no performance overhead during normal operation.
- **Cons**: data loss risk — if Redis crashes between snapshots, all changes since last snapshot are lost. Fork can be expensive for very large datasets (memory pressure, copy-on-write overhead).

### AOF — Append-Only File
- Logs every write operation. On restart, Redis replays all AOF commands to reconstruct state.
- **How it works**: write commands appended to AOF file (`appendonly.aof`) after executing.
- `fsync` policy controls durability vs performance:
  - `appendfsync always`: fsync after every command. Most durable, slowest (hundreds of writes/sec).
  - `appendfsync everysec` (default): fsync every second. At most 1 second of data loss. Good balance.
  - `appendfsync no`: OS controls fsync timing. Fastest, most data loss risk.
- **AOF Rewrite**: AOF grows over time; `BGREWRITEAOF` rewrites it to minimal equivalent commands (no dead writes). Runs in background child process.
- **Pros**: much less data loss than RDB (at most 1 second with everysec), more durable.
- **Cons**: AOF file is larger than RDB; restart time is slower (replay all commands); some historical performance overhead.

### Hybrid Persistence (Redis 4.0+)
- AOF file starts with RDB snapshot, then appends incremental AOF changes since that snapshot.
- On restart: load RDB portion quickly, then replay only incremental AOF.
- Benefits: fast restarts of RDB + durability of AOF.
- Enable with: `aof-use-rdb-preamble yes` (default in Redis 6+).

### No Persistence
- `save ""` and `appendonly no` — pure in-memory cache.
- Data lost on restart; acceptable for pure caching (data can be rebuilt from database).
- Fastest configuration; no disk I/O overhead.

### Persistence Tradeoffs
| | RDB | AOF (everysec) | Hybrid |
|--|-----|----------------|--------|
| Data loss risk | Minutes–hours | ~1 second | ~1 second |
| Restart speed | Fast | Slow | Fast |
| File size | Small | Large | Medium |
| Performance impact | Low (fork) | Low (background) | Low |
| Use case | Cache backup | Durable data | Best of both |

---

## Redis Cluster

Redis Cluster provides horizontal scaling and automatic failover for datasets that exceed single-node capacity.

### Hash Slots
- Key space divided into 16,384 hash slots (0–16383).
- Each master node owns a subset of slots (e.g., 3 masters: 0–5460, 5461–10922, 10923–16383).
- Slot assignment: `CRC16(key) mod 16384`.
- Hash tags: `{user}.profile` and `{user}.posts` both hash on `user` — guaranteed same slot. Enables multi-key operations.

### Gossip Protocol
- Cluster nodes use gossip to maintain a consistent view of cluster topology.
- Each node exchanges cluster state messages with random other nodes periodically.
- Nodes detect failures, propagate slot assignments, and discover new nodes via gossip.
- Lightweight: O(N log N) messages per time period for N nodes.

### Master/Replica Configuration
- Each master has 0 or more replicas.
- Replicas replicate from their master asynchronously.
- On master failure, a replica is promoted via election (majority of masters agree).
- `cluster-require-full-coverage yes` (default): if any slot is uncovered, cluster stops accepting writes. Set `no` for partial availability.

### Resharding
- Moving hash slots between nodes as cluster scales.
- Process: `redis-cli --cluster reshard` moves slots from source to destination.
- During resharding: migrating keys are accessible from both source and destination until complete.
- MIGRATE command atomically moves individual keys.
- Clients receive MOVED or ASK redirects during migration.

### MOVED vs ASK Redirects
- **MOVED**: the slot has permanently moved to a different node. Client should update its slot map and retry at the new node. Redis Cluster clients cache the slot → node mapping.
- **ASK**: temporary redirect during slot migration. Client should ASKING + retry at new node for this one request only; do not update slot map cache.
- Smart clients (jedis, lettuce, StackExchange.Redis) handle these automatically, maintaining a local hashslot → node map and updating it on MOVED responses.

### Cross-Slot Operations Limitation
- `MGET`, `MSET`, and Lua scripts spanning multiple slots are not supported in cluster mode.
- Workaround: hash tags to colocate keys; or accept that multi-key ops are per-slot.

---

## Redis Sentinel

Sentinel provides high availability for non-cluster Redis deployments (single master + replicas).

### Components
- **Sentinel processes**: independent processes monitoring Redis master and replicas.
- Typically 3 or more Sentinel instances for quorum.
- Sentinels monitor: master, replicas, and each other.

### Automatic Failover
1. Sentinel detects master is unreachable (subjectively down: one sentinel's view).
2. After `down-after-milliseconds`, sentinel marks master as SDOWN.
3. Sentinel gossips with other sentinels; when quorum agree → master is ODOWN (objectively down).
4. Failover election: sentinel with the most votes leads the failover.
5. Leader selects the best replica (most up-to-date, user-configurable priority).
6. Leader issues `SLAVEOF NO ONE` to chosen replica (promotes to master).
7. Other replicas and clients are notified of new master.

### Quorum
- Number of sentinels that must agree a master is down before failover.
- Separate from number of sentinels needed to elect a leader (majority of sentinel processes).
- Typical setup: 3 sentinels, quorum=2.
- Setting quorum=1 risks split-brain; quorum=all-sentinels risks unavailability if one sentinel is down.

### Client Integration with Sentinel
- Clients query Sentinel to discover current master address (not hardcoded).
- On failover, Sentinel notifies clients via Pub/Sub or clients re-query on connection failure.
- Libraries like Jedis, lettuce, and redis-py support Sentinel natively.

### Sentinel vs Cluster
| Aspect | Sentinel | Cluster |
|--------|----------|---------|
| Purpose | HA for single master | HA + horizontal scaling |
| Data partitioning | No | Yes (16384 slots) |
| Max dataset size | Single node | N × node size |
| Multi-key ops | Full support | Within-slot only |
| Complexity | Lower | Higher |
| When to use | Dataset fits one node | Dataset exceeds one node |

---

## Redis Use Cases

### Caching
- Most common use case: cache database query results, API responses, HTML fragments.
- Pattern: check Redis first; on miss, query DB, store in Redis with TTL.
- Cache-aside (lazy loading): application manages cache.
- Write-through: write to Redis and DB together.
- Write-behind (write-back): write to Redis immediately, flush to DB asynchronously.
- Key design: `user:profile:{userId}`, `product:{productId}`, `feed:{userId}:page:{page}`.
- Eviction policies when memory full: `allkeys-lru` (evict least recently used from all keys), `volatile-lru` (LRU from keys with TTL), `allkeys-lfu` (least frequently used), `noeviction` (return error).

### Session Store
- Store user session data (login state, cart, preferences) in Redis.
- Each session has a unique ID stored in browser cookie; session data in Redis key.
- TTL-based expiry for session timeout.
- Advantage over sticky sessions: any app server can serve any user → true stateless apps.
- Advantage over DB sessions: microsecond access times, no DB load.

### Rate Limiting
- **Simple counter**: `INCR rate:api:userId:minute`, `EXPIRE rate:api:userId:minute 60`. If count > limit, reject.
- **Sliding window with sorted set**: score = timestamp, value = request ID. `ZREMRANGEBYSCORE` to remove old requests; `ZCARD` to count current window.
- **Token bucket / leaky bucket**: INCR with a refill process or Lua script.
- Lua scripts for atomicity: INCR + check + expire in one atomic operation.
- Example Lua: `local count = redis.call('INCR', key); if count == 1 then redis.call('EXPIRE', key, window) end; return count`.
- Distributed rate limiting across multiple app servers: Redis is the shared counter.

### Leaderboards
- Sorted sets are perfect for leaderboards.
- `ZADD leaderboard 9500 userId` — add/update score.
- `ZINCRBY leaderboard 100 userId` — increment score atomically.
- `ZREVRANGE leaderboard 0 9 WITHSCORES` — top 10.
- `ZREVRANK leaderboard userId` — get user's rank (0-indexed).
- `ZRANGEBYSCORE leaderboard 8000 +inf` — all players above a score threshold.
- Real-time leaderboard updates at scale without complex DB queries.

### Pub/Sub
- Publish/Subscribe messaging: publishers send to channels; subscribers receive.
- Commands: `PUBLISH channel message`, `SUBSCRIBE channel`, `PSUBSCRIBE pattern`.
- Fire-and-forget: messages not persisted; offline subscribers miss messages.
- No consumer groups: all subscribers to a channel receive all messages.
- Use cases: real-time notifications, live chat, event broadcast, cache invalidation signals.
- For durable messaging: use Redis Streams instead.

### Distributed Locks
- **Simple lock (SET NX EX)**: `SET lock:resource uuid NX EX 30` — atomic set-if-not-exists with TTL.
- Returns 1 if lock acquired; 0 if already held.
- Release: Lua script to check UUID and delete atomically (prevent releasing another client's lock):
  ```lua
  if redis.call('GET', key) == ARGV[1] then
      return redis.call('DEL', key)
  else
      return 0
  end
  ```
- **Redlock algorithm**: acquire lock on N/2+1 masters; check total elapsed time < TTL. Provides stronger guarantees in multi-instance scenarios (controversial — Martin Kleppmann vs. Salvatore Sanfilippo debate).
- Use cases: prevent duplicate job processing, database migration locks, rate limiter.

### Job Queues
- Lists as simple queues: `RPUSH queue:email job_data` (enqueue), `BLPOP queue:email 0` (blocking dequeue).
- Priority queues with sorted sets: score = priority or scheduled time.
- Delayed jobs: score = Unix timestamp to run at. Worker polls `ZRANGEBYSCORE queue:delayed 0 now`.
- Frameworks: Sidekiq (Ruby), RQ (Python), Bull/BullMQ (Node.js) all built on Redis.
- BullMQ uses Redis Streams internally for better durability and consumer groups.

### Real-Time Analytics
- Tracking metrics that need fast writes and reads.
- Active users: bitmap per day, HyperLogLog for approximate uniques.
- Real-time dashboards: counters in strings, sorted sets for rankings.
- Time-series with sorted sets: score = timestamp, value = data point.
- Note: for serious time-series, dedicated solutions like InfluxDB or TimescaleDB are better.

---

## Key Takeaways

1. **Redis is not just a cache** — its rich data structures (sorted sets, streams, HyperLogLog) enable powerful patterns that would require complex DB queries or separate services.
2. **Sorted sets are the Swiss Army knife** of Redis: leaderboards, priority queues, time-indexed data, and rate limiting windows all map naturally to sorted sets.
3. **AOF with `appendfsync everysec`** provides a good balance of durability (at most 1 second of data loss) with acceptable performance; hybrid persistence is the recommended default in Redis 6+.
4. **Redis Cluster** uses 16,384 hash slots; the number is fixed and nodes own ranges of slots. Hash tags (`{key}`) ensure related keys land on the same slot for multi-key operations.
5. **MOVED vs ASK redirects** reflect permanent vs temporary key location — smart clients update their slot map on MOVED but not on ASK (during active migration).
6. **Sentinel** provides HA for single-master Redis; quorum must be set correctly to avoid split-brain (too low) or unavailability (too high).
7. **SET NX EX for distributed locks** is the simple pattern; Redlock is for multi-instance Redis environments but comes with implementation complexity and debate about its safety properties.
8. **Eviction policy matters**: for cache use cases, `allkeys-lru` or `allkeys-lfu` is appropriate; `noeviction` is for cases where data loss is unacceptable and should be paired with memory alerts.
9. **Redis Pub/Sub is fire-and-forget** — use Redis Streams when you need message persistence, replay, or consumer group semantics.
10. **Session storage in Redis** enables truly stateless application servers; this is a foundational pattern for horizontal scaling of web applications.
