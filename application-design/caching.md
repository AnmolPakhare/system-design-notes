# Caching: Patterns, Strategies, Eviction Policies, and Production Architectures

Comprehensive reference notes on caching patterns for system design interviews. Covers all standard caching strategies, eviction policies, failure modes, and real-world production architectures from Hazelcast and Uber.

---

## Why Caching Matters

Caching is one of the most impactful system design tools available. By storing frequently accessed data closer to the computation layer, caching reduces:
- **Latency**: Memory access (nanoseconds) vs. database query (milliseconds) vs. network call (tens of milliseconds)
- **Database load**: Fewer queries to the primary data store
- **Cost**: Cloud databases charge per query; cache hits are cheaper
- **Downstream service pressure**: Reduced API calls to external services

**Cache Hit Ratio**: The percentage of requests served from the cache. A 90% hit ratio means the database only sees 10% of actual traffic. At Uber's scale (40M+ reads/second), a 99% cache hit ratio means the database receives only 400K requests/second instead of 40M.

**When caching is NOT the answer:**
- Data changes on every read (no reuse value)
- Correctness is critical and stale data is unacceptable (e.g., bank account balance at point of transfer)
- The dataset is too large to cache meaningfully
- Access patterns are too random (no hot keys)

---

## Cache-Aside (Lazy Loading)

### How It Works

The application code manages the cache explicitly:

1. Application receives a request for data
2. Application checks the cache first (cache read)
3. **Cache HIT**: Return the cached value directly; skip database
4. **Cache MISS**: Application queries the database, stores the result in the cache with a TTL, returns the result

```
Request → App → Cache? 
  HIT  → Return cached value
  MISS → DB → Write to Cache → Return value
```

### Implementation Pattern

```python
def get_user(user_id: str) -> User:
    cache_key = f"user:{user_id}"
    
    # Step 1: Check cache
    cached = redis.get(cache_key)
    if cached:
        return deserialize(cached)
    
    # Step 2: Cache miss - query DB
    user = db.query("SELECT * FROM users WHERE id = ?", user_id)
    
    # Step 3: Populate cache
    redis.setex(cache_key, ttl=3600, value=serialize(user))
    
    return user
```

### Advantages

- **Resilient to cache failures**: If the cache goes down, the application still works — it just hits the database more
- **Only requested data is cached**: No wasted cache memory on cold data
- **Simple to reason about**: Cache and database are independently managed
- **Tolerates stale data**: TTL-based expiry is easy to tune

### Disadvantages

- **Cache miss penalty**: First request for any data always hits the database. For a cold cache (after deployment or cache restart), all requests hit the database simultaneously — the thundering herd problem
- **Stale data risk**: If the database is updated through a different code path, the cache is not invalidated immediately. The stale entry persists until TTL expires.
- **Cache stampede**: Multiple simultaneous cache misses for the same key all hit the database in parallel before any of them populate the cache

### TTL Strategy

- Short TTL (seconds to minutes): Fresher data, more cache misses, higher DB load
- Long TTL (hours to days): Fewer misses, risk of serving stale data
- Set TTL based on acceptable staleness, not technical preference

---

## Write-Through Cache

### How It Works

On every write operation, the application writes to both the cache and the database synchronously:

1. Application writes data
2. Application writes to the cache (with TTL)
3. Application writes to the database
4. Both writes complete before returning to the caller

```
Write Request → App → Cache (write) + DB (write) → Return
Read Request  → App → Cache (guaranteed hit for recently written data)
```

### Advantages

- **No stale data**: Cache and database are always in sync immediately after writes
- **High read cache hit rate**: Recently written data is always in the cache
- **Simple consistency model**: Cache reflects the latest state of the database

### Disadvantages

- **Write latency**: Every write must complete two operations (cache + DB). If either is slow, the write is slow.
- **Write amplification**: Extra write to the cache that may never be read (if written data is never queried)
- **Cache churn**: Frequently updated data may be written to the cache many times before being read

### When to Use

- Read-heavy workloads where data changes regularly and freshness matters
- When you can tolerate slightly higher write latency in exchange for always-fresh cache
- User profile data, product catalog with regular price updates

---

## Write-Behind (Write-Back) Cache

### How It Works

Writes go to the cache immediately, then are asynchronously flushed to the database later:

1. Application writes data to the cache only
2. Application returns success immediately (low write latency)
3. A background process (or the cache system itself) asynchronously writes to the database
4. The flush can be triggered by time interval, batch size, or eviction

```
Write Request → App → Cache → Return (fast!)
Background Process → Cache → DB (async)
```

### Advantages

- **Lowest write latency**: The write path is just a cache write
- **Write batching**: Multiple writes to the same key can be batched into a single database write
- **Absorbs write spikes**: If a record is updated 100 times in 5 seconds, only the final value is written to the database

### Disadvantages and Durability Risk

- **Data loss risk**: If the cache fails before the background flush completes, uncommitted writes are lost
- **Complexity**: Requires careful handling of flush ordering, failure recovery, and durability guarantees
- **Data inconsistency window**: The database lags behind the cache — any direct database queries (reporting, analytics) will see stale data
- **Not suitable for financial data**: A payment recorded in cache but not yet flushed to the database is a lost transaction if the cache crashes

### When to Use

- High write throughput where slight data loss risk is acceptable (analytics, IoT telemetry, gaming leaderboards)
- When write latency is the primary bottleneck
- Paired with durable write-ahead logs to reduce the loss window

---

## Read-Through Cache

### How It Works

The cache itself manages the data loading. The application only interacts with the cache; the cache transparently fetches from the database on a miss:

1. Application requests data from the cache
2. Cache checks internally for the entry
3. **HIT**: Cache returns the data
4. **MISS**: Cache fetches from the database, stores the result, returns it to the application

The key difference from cache-aside: **the application doesn't know or care about cache misses**. The cache library handles it transparently.

```
Request → App → Cache
  HIT  → Cache returns value
  MISS → Cache → DB → Cache stores → Cache returns
```

### Advantages

- **Simpler application code**: No cache management logic in the application
- **Single interface**: Application always talks to the cache; the database is an implementation detail of the cache

### Disadvantages

- **Vendor dependency**: Requires a cache that supports read-through (e.g., Hazelcast's `MapLoader`, NCache's `ReadThruProvider`)
- **First request penalty**: Same cold start problem as cache-aside
- **Less control**: Application can't customize cache population logic

### Comparison: Cache-Aside vs Read-Through

| Aspect | Cache-Aside | Read-Through |
|---|---|---|
| Who manages loading | Application | Cache layer |
| Application code | More complex | Simpler |
| Cache vendor dependency | None | Requires supported cache |
| Control over loading | Full | Limited |
| Common in | Manually managed Redis | Hazelcast, NCache, JCache |

---

## Cache Eviction Policies

When the cache reaches its memory limit, it must evict entries to make room for new ones. The eviction policy determines which entries are removed.

### LRU (Least Recently Used)

**Mechanism**: Evict the entry that was accessed least recently in time.

**Implementation**: Maintained via a doubly linked list + hash map. On each access, move the entry to the head. When eviction is needed, remove from the tail.

**Best for**: General-purpose workloads where recently accessed data is likely to be accessed again soon (temporal locality).

**Weakness**: A full scan of the dataset (e.g., a batch job reading all records once) will evict the entire working set because every record is "recently used" — but only once. This is called "cache pollution."

### LFU (Least Frequently Used)

**Mechanism**: Evict the entry that has been accessed the fewest total times.

**Implementation**: Maintain an access count per entry. When eviction is needed, remove the entry with the lowest count.

**Best for**: Workloads where access frequency is a reliable predictor of future access (Zipf distribution — a small fraction of items account for most accesses).

**Weakness**: 
- Old items that were popular early but are no longer relevant retain high counts (cache aging problem)
- Needs count decay over time for accurate relevance
- New items start with count=1 and may be evicted before getting a chance to prove their value

### TTL (Time-To-Live)

**Mechanism**: Each cache entry expires after a fixed duration from when it was written.

**Active TTL**: The cache periodically scans for expired entries and removes them.
**Passive TTL**: Expired entries are only removed when they are accessed (lazy expiration).

**Best for**: Any data with a natural freshness requirement (session tokens, auth tokens, rate limit counters, price quotes).

**Not a standalone eviction policy**: TTL is complementary to LRU/LFU, not a replacement. You should use TTL to bound staleness and LRU/LFU to manage memory pressure.

### ARC (Adaptive Replacement Cache)

**Mechanism**: Combines recency and frequency adaptively. Maintains four internal lists:
- T1: Recently seen once
- T2: Seen more than once (frequently used)
- B1: Ghost entries for recently evicted from T1 (tracks misses)
- B2: Ghost entries for recently evicted from T2 (tracks misses)

The algorithm adapts the relative sizes of T1 and T2 based on recent miss patterns. If B1 misses are high, it favors recency (grows T1). If B2 misses are high, it favors frequency (grows T2).

**Best for**: Workloads with mixed temporal and frequency access patterns where LRU alone is insufficient.

**Used in**: ZFS (filesystem), some database buffer pools.

### Redis Eviction Policies

Redis supports eight eviction policies (`maxmemory-policy`):
- `noeviction`: Return error when memory limit is reached (default)
- `allkeys-lru`: Evict any key using LRU
- `volatile-lru`: Evict keys with TTL set, using LRU
- `allkeys-lfu`: Evict any key using LFU (Redis 4.0+)
- `volatile-lfu`: Evict keys with TTL set, using LFU
- `allkeys-random`: Evict random key
- `volatile-random`: Evict random key with TTL set
- `volatile-ttl`: Evict key with nearest TTL expiration

**Recommendation for general caching**: `allkeys-lru` or `allkeys-lfu` depending on access pattern.

---

## Cache Stampede (Thundering Herd)

### Problem Definition

Cache stampede occurs when a hot cache entry expires and many concurrent requests all experience a cache miss simultaneously. All of them query the database at the same time, creating a spike of load that can overwhelm the database.

**Timeline:**
```
T=0: 1000 concurrent requests arrive for /popular-product/123
T=0: Cache hit for all 1000 → fast response ✓
T=60s: TTL expires for /popular-product/123
T=60s: Next 1000 requests all experience cache miss simultaneously
T=60s: All 1000 send database queries concurrently
T=60s: Database overwhelmed, latency spikes, timeouts cascade
```

### Solution 1: Mutex Locking

Only one request is allowed to repopulate the cache at a time. Others either:
- Wait for the repopulation lock to release and then serve the new cached value
- Return a stale value while the repopulation is in progress

```python
def get_with_lock(key: str) -> Value:
    value = cache.get(key)
    if value:
        return value
    
    lock_key = f"lock:{key}"
    acquired = redis.setnx(lock_key, "1", px=5000)  # 5-second lock TTL
    
    if acquired:
        try:
            value = db.query(key)
            cache.setex(key, ttl=60, value=value)
            return value
        finally:
            redis.delete(lock_key)
    else:
        # Another process is repopulating — wait and retry
        time.sleep(0.1)
        return get_with_lock(key)
```

**Drawback**: Lock contention, waiting threads, and risk of lock holder failure leaving stale data.

### Solution 2: Probabilistic Early Expiration (PER)

Instead of waiting until TTL=0, randomly begin recomputing the cache entry before it expires. The probability of recomputation increases as the TTL decreases.

Also called "jitter-based expiry" or the XFetch algorithm.

```python
def get_with_per(key: str, beta: float = 1.0) -> Value:
    entry = cache.get_with_expiry(key)
    if not entry:
        return compute_and_cache(key)
    
    value, expiry_time = entry
    current_time = time.time()
    recompute_time = -beta * compute_time * math.log(random.random())
    
    # Trigger early recomputation probabilistically
    if current_time + recompute_time >= expiry_time:
        value = compute_and_cache(key)
    
    return value
```

**Advantage**: No locking, no waiting, staleness is bounded, load is distributed over time.

### Solution 3: Stale-While-Revalidate

Serve stale data immediately while asynchronously refreshing the cache in the background. The HTTP `Cache-Control: stale-while-revalidate` header implements this at the HTTP layer.

```
Cache-Control: max-age=60, stale-while-revalidate=30
```
This tells intermediate caches to serve a stale response for up to 30 seconds after the 60-second TTL expires while asynchronously fetching a fresh value.

---

## Hazelcast Caching Patterns

### Overview

Hazelcast is an in-memory computing platform that provides distributed caching, in-memory data grids, and stream processing. Hazelcast's hitchhiker's guide to caching patterns identifies the following key patterns and their use cases.

### Near Cache (Local + Remote)

A two-tier cache topology where each application node maintains a local in-memory cache (L1) backed by a distributed cluster cache (L2):
- **L1 (Near Cache)**: Java heap memory, sub-millisecond access, limited size
- **L2 (Distributed Cache)**: Hazelcast cluster, millisecond access, horizontally scalable

**How it works:**
1. Read from L1 first (fastest)
2. On L1 miss, read from L2 (distributed cache)
3. Store the result in L1 for subsequent requests
4. On write, invalidate or update both L1 and L2

**Benefit**: Dramatically reduces latency for hot data. Reads that would take 1-2ms from the distributed cache take <0.1ms from the local near cache.

**Challenge**: L1 invalidation. When data is updated by any node, all nodes' L1 caches must be invalidated. Hazelcast provides near cache invalidation through cluster messaging.

### MapLoader and MapStore (Read-Through / Write-Through)

Hazelcast's `MapLoader` interface implements read-through:
```java
public class UserMapLoader implements MapLoader<String, User> {
    public User load(String key) {
        return userRepository.findById(key);  // Called on cache miss
    }
}
```

`MapStore` extends MapLoader with write-through and write-behind:
```java
public class UserMapStore implements MapStore<String, User> {
    public void store(String key, User user) {
        userRepository.save(user);  // Write-through: called on every cache write
    }
    
    public void storeAll(Map<String, User> map) {
        userRepository.saveAll(map.values());  // Write-behind: batch flush
    }
}
```

Configure `write-delay-seconds > 0` for write-behind behavior.

---

## Uber's 40M RPS Integrated Cache (CacheFront)

### Context

Uber's Docstore is their distributed MySQL-based database. At peak, it receives tens of millions of read requests per second. Without caching, this would require an enormous number of database replicas.

### Architecture: Integrated Cache at Query Engine Layer

CacheFront is integrated directly into Docstore's query engine layer, not as a separate application cache. This key architectural decision means:
- All Docstore reads automatically go through the cache
- No application-level cache management code needed
- Consistent caching behavior across all services using Docstore

**Request flow:**
```
Application → Docstore Query Engine → Check Redis → 
  HIT: Return value from Redis
  MISS: Read from MySQL → Write to Redis → Return value
```

### Two-Tier Cache Architecture

**Local Application Cache (L1)**: Each Docstore instance maintains a small local in-process cache for the hottest rows. Sub-millisecond reads for the top 1% of data.

**Remote Redis Cache (L2)**: A shared Redis cluster serves as the primary cache. Multiple Docstore instances share the same Redis clusters, preventing cache duplication and ensuring consistency.

**Redis Cluster Mapping**: A single Docstore table maps to multiple Redis clusters. This is intentional — it prevents hot-shard bottlenecks where a single popular table overloads one Redis cluster, and provides fault tolerance if one cluster goes down.

### Cache Warming: Cross-Region Replication

Uber operates in an active-active multi-region configuration. When a region fails over, the new region's Redis cache is cold — all requests would go to MySQL until the cache warms up naturally.

**Solution**: Replicate write streams from primary region's Redis to secondary regions' Redis. This keeps the secondary cache warm even when not actively serving traffic.

**Critical detail**: When the secondary region's cache misses on replication (the data hasn't been written there yet), the system issues a read request to the query engine, which reads from MySQL and writes to the local cache — rather than directly replicating values. This ensures the replicated cache goes through the same validation logic.

### Consistency: Three-Pronged Model

**1. Change Data Capture via Flux (Primary Consistency)**
Uber's Flux system tails MySQL binary logs (binlogs) and publishes change events. CacheFront consumes these events and invalidates affected cache entries.
- Achieves 99.99% cache consistency within seconds of a database write
- Handles invalidation even when the write bypasses the normal Docstore path

**2. Deduplication with Lua Scripts (Write Safety)**
A cache race condition can occur: two concurrent writes may attempt to store different versions of a row. The later-arriving write might overwrite a more recent value.

Lua scripts (executing atomically in Redis) compare the timestamp of the incoming row with the timestamp of the currently cached row:
```lua
-- Only write if incoming row is newer than cached row
if redis.call("HGET", key, "version") < new_version then
    redis.call("HMSET", key, ...)
end
```
This prevents stale writes from overwriting fresher data.

**3. Explicit Invalidation APIs (Strong Consistency)**
For write operations that require read-your-own-writes consistency, Docstore provides explicit cache bypass and invalidation APIs. Services performing a write followed by a read can:
- Bypass the cache on the read immediately after the write
- Manually invalidate the cache entry for their key

### Resilience Mechanisms

**Sliding Window Circuit Breakers**: Each Redis cluster has a circuit breaker monitoring error rates within a sliding time window. If error rates exceed a threshold, the circuit opens and requests fall through to MySQL directly. Short-circuit is proportional to the error rate — partial failures partially reduce Redis utilization.

**Adaptive Timeouts**: CacheFront dynamically adjusts Redis operation timeouts to P99.99 latency. If Redis is slow (high latency), the adaptive timeout shortens to fail fast and fall back to MySQL, preventing Redis latency from becoming application latency.

**Negative Caching**: Caches the fact that a row does NOT exist. Prevents repeated database lookups for non-existent keys (common in abuse scenarios or after deletions).

**Compare Cache Mode**: A shadow mode where CacheFront serves real traffic but simultaneously verifies that cache responses match database responses. Used to validate cache consistency before fully trusting a new Redis cluster.

### Performance Results

- **P75 latency**: Reduced by 75%
- **P99.9 latency**: Reduced by 67%
- **Representative workload**: 6M reads per second served at 99% hit rate using 3,000 Redis CPU cores, compared to 60,000 MySQL CPU cores that would be required without caching — a 20x compute reduction

---

## Key Takeaways

1. **Cache-aside** is the most common pattern because it's resilient — the cache can fail without breaking the application. Use it for most read-heavy workloads.

2. **Write-through** maintains strong consistency between cache and database at the cost of higher write latency. Use when read freshness is critical.

3. **Write-behind** offers the lowest write latency but risks data loss on cache failure. Only use when eventual durability is acceptable (analytics, telemetry).

4. **LRU is the default eviction policy** for most workloads. LFU is better when a small set of items accounts for the vast majority of accesses (Zipf distribution). Always pair with TTL.

5. **Cache stampede** is a real production problem at scale. Mitigate with mutex locking (simple but blocking) or probabilistic early expiration (lock-free, preferred for high-traffic systems).

6. **Uber's CacheFront** demonstrates that integrating caching at the query engine layer (rather than the application layer) provides universal caching benefits with consistent semantics — a 20x compute reduction at 40M RPS.

7. **Change data capture** (tailing database binlogs) is the most reliable mechanism for cache invalidation — it handles all write paths including bulk imports and direct database updates.

8. **Negative caching** is an underrated optimization — caching the non-existence of a key prevents the "cache miss storm" pattern when many requests query for non-existent records.
