# Eliminating Single Points of Failure

A Single Point of Failure (SPOF) is any component in a system whose failure causes the entire system to stop functioning. Eliminating SPOFs is foundational to building highly available, resilient distributed systems. This document covers multi-region active-active architectures (Netflix), DNS-based traffic management (Shopify), sharding strategies, and redundancy patterns.

---

## Netflix Multi-Region Active-Active

### Overview
Netflix operates an active-active multi-region architecture across multiple AWS regions (primarily us-east-1, us-west-2, eu-west-1 and others). "Active-active" means all regions simultaneously handle production traffic — no region is a passive standby. This stands in contrast to "active-passive" (hot standby) where one region handles all traffic and the other is idle until failover.

### Why Active-Active Over Active-Passive
- **Active-passive**: Failover takes time (DNS TTL expiry, connection draining). During a region failure, you lose all traffic handled by that region until failover completes. The passive region may be cold (cache cold, JIT unwarmed, connection pools empty), causing a performance degradation immediately after failover.
- **Active-active**: Every region is warm and handling real traffic. When one region fails, other regions absorb its share of traffic. No cold start. No single-region outage causes a complete service outage.
- **Cost**: Active-active has higher cost (running full capacity in N regions simultaneously) but provides better RTO/RPO.

### Chaos Monkey and the Simian Army
Netflix's path to resilience was paved by deliberately injecting failures in production.

#### Chaos Monkey
- A tool that randomly terminates EC2 instances in production during business hours.
- The goal: ensure engineers design services to handle instance failures gracefully. If Chaos Monkey occasionally kills your instance, you're forced to build auto-recovery, health checks, and stateless services — or suffer repeated outages.
- Chaos Monkey is opt-out (teams must opt out, not opt in), ensuring broad adoption across Netflix's microservices.

#### The Simian Army (Extended Chaos Engineering)
Netflix extended chaos engineering beyond instance kills:
- **Chaos Gorilla**: Simulates an entire AWS availability zone failure. All services in one AZ go dark. Tests AZ-level redundancy.
- **Chaos Kong**: Simulates an entire AWS region failure. The most extreme test — validates the full active-active multi-region architecture.
- **Latency Monkey**: Introduces artificial latency in service calls. Tests timeout and retry behavior.
- **Doctor Monkey**: Performs health checks and removes unhealthy instances from service registries.
- **Janitor Monkey**: Finds and removes unused AWS resources (forgotten instances, old auto-scaling groups). Cost optimization + reduces attack surface.
- **Security Monkey**: Finds security policy violations (open S3 buckets, overly permissive IAM policies).
- **Conformity Monkey**: Checks that all services conform to Netflix's best practices (proper auto-scaling configuration, health endpoints, etc.).

### Regional Isolation
- Each AWS region runs a **complete, independent copy** of the Netflix stack.
- Services within a region communicate with each other within the region. Cross-region calls are minimized.
- **Regional isolation principle**: if region A is having problems, those problems must not propagate to region B.
- To enforce this: Netflix uses regional service discovery (Eureka instances in each region only know about other services in that region). Cross-region calls are treated as external calls, not trusted internal calls.
- Database replication is asynchronous across regions (eventual consistency). This means in rare cross-region conflict scenarios, last-write-wins or application-level conflict resolution applies.

### Global Traffic Routing
- Netflix uses **anycast DNS** and **GeoDNS** to route users to the nearest/healthiest region.
- A global load balancer (Route 53 with health checks, or Netflix's own DNS management) continuously monitors regional health endpoints.
- If a region becomes unhealthy (high error rate, latency spike), DNS is updated to stop routing new connections to that region.
- DNS TTLs for Netflix endpoints are kept low (60 seconds or less) to allow fast rerouting. Lower TTL = faster failover, but more DNS query load.
- **Tragedy of the commons risk**: if one region fails and all traffic shifts to the remaining regions, those regions must have enough capacity to absorb the additional load. Netflix designs for N+1 capacity: each region can handle the full load plus some headroom.

### EVCache — Cross-Region Cache
- EVCache is Netflix's distributed in-memory cache built on top of Memcached (with a replication layer).
- In multi-region active-active, cache data must be available in all active regions. Otherwise, a region failover causes a massive cache miss storm.
- EVCache replicates cache writes asynchronously across regions. A write in us-east-1 is propagated to eu-west-1 with low but non-zero latency.
- During a region failover, the receiving region has a warm EVCache populated with recent data — minimizing cold-cache performance degradation.
- **Trade-off**: cross-region replication adds bandwidth cost and introduces eventual consistency in the cache layer. In practice, the consistency window is very short (sub-second) and acceptable for Netflix's use cases (video metadata, user preferences).

### Zuul in Multi-Region
- Zuul (Netflix's edge gateway) runs in every region.
- During normal operation, Zuul instances in region A only route to backend services in region A.
- When a backend service in region A is degraded but the region itself isn't completely failed, Zuul can be configured to **cross-region route**: send a percentage of traffic to the same service in region B.
- This provides fine-grained traffic shifting at the service level, not just at the DNS level.

### Failover Decision Process
1. Monitoring detects regional degradation (error rate, latency, health check failures).
2. Automated alerting triggers. On-call engineer evaluates severity.
3. For full region failure: DNS is updated to stop routing new connections to failed region. In-flight connections are drained.
4. Other regions absorb additional traffic. Auto-scaling groups in healthy regions scale out to handle increased load.
5. Engineers investigate root cause in the failed region.
6. Recovery: region is brought back up, tested with synthetic traffic (canary), then gradually reintroduced to production traffic via DNS weight adjustment.

---

## Shopify DNS Traffic Management

### Overview
Shopify serves hundreds of thousands of merchant storefronts and handles massive traffic spikes (Black Friday, Cyber Monday). DNS-based traffic management is a key tool for directing users to healthy infrastructure and distributing load geographically.

### GeoDNS
- **What it is**: A DNS server that returns different IP addresses based on the geographic location of the DNS resolver making the query.
- **How it works**:
  1. A user in Europe queries `shopify.com`.
  2. The GeoDNS server identifies that the resolver is in Europe (via IP geolocation database).
  3. Returns the IP of Shopify's European infrastructure.
  4. User traffic goes to the nearby region — lower latency.
- **Accuracy limitation**: GeoDNS resolves based on the **resolver's** IP, not the end user's IP. Public DNS resolvers (8.8.8.8, 1.1.1.1) may be geographically distant from the user. EDNS Client Subnet (ECS) mitigates this by including a partial client IP in the DNS query.

### Health Checks in DNS Routing
- Shopify (and AWS Route 53, Cloudflare, etc.) continuously runs health checks against endpoints.
- If a health check fails (HTTP endpoint returns 5xx, TCP connection refused, response time > threshold), the DNS records for that endpoint are automatically removed from responses.
- New users are routed away from the unhealthy endpoint. Existing connections to the unhealthy endpoint continue until they close or time out.
- **Health check interval and TTL interact**: if TTL is 60s and health check runs every 30s, it can take up to 90s for a failure to stop routing new traffic (30s for health check to detect + 60s TTL to expire). Minimize both for faster failover.

### Weighted Routing (Route 53 Weighted Records)
- Multiple DNS records for the same hostname with different weights.
- Each record has a weight (e.g., 100, 10). Traffic is split proportionally: a weight-100 record gets 100/(100+10) ≈ 91% of DNS responses.
- Use cases:
  - **Canary deployments**: route 5% of traffic to new infrastructure, monitor, then increase.
  - **Gradual region migration**: slowly shift traffic from old data center to new.
  - **Load testing in production**: route a small percentage to the candidate infrastructure under real load.
- Weight 0 = never returned (equivalent to removing the record without deleting it — easy to re-enable).

### Anycast
- **What it is**: Multiple geographically distributed servers advertise the same IP address via BGP (Border Gateway Protocol). The internet's routing protocol directs users to the geographically nearest server with that IP.
- **Benefits**: No DNS resolution step for routing — routing happens at the BGP layer (network layer). Very fast failover when a PoP goes down (BGP reconverges in seconds to minutes). Naturally DDoS-resistant (attack traffic is spread across all PoPs).
- **Used by**: CloudFlare (1.1.1.1), Google (8.8.8.8), Fastly CDN, Akamai.
- **Limitation**: Anycast is ideal for stateless, short-lived connections (DNS queries, HTTP requests). For stateful connections (TCP sessions that span multiple packets), BGP route changes mid-session can cause packets to route to different PoPs, breaking the session. This is why anycast is great for UDP (DNS) but requires careful handling for TCP.

---

## Sharding Strategies

### What Is Sharding (Horizontal Partitioning)
Sharding splits a single logical dataset across multiple database nodes (shards). Each shard holds a subset of the data. All shards together hold the complete dataset. This allows the system to scale beyond the capacity of a single database server.

Sharding is distinct from:
- **Replication**: copying the same data to multiple nodes (for availability/read scaling).
- **Vertical partitioning**: splitting a table's columns across multiple tables.

### Range-Based Sharding

#### How It Works
- Define ranges of the shard key and assign each range to a shard.
- Example: user IDs 1–1,000,000 → Shard 1; 1,000,001–2,000,000 → Shard 2; etc.
- A shard map (routing table) maps key ranges to shards.

#### Advantages
- **Range queries are efficient**: to find all users with IDs 500,000–600,000, query only Shard 1.
- **Intuitive**: easy to understand which shard holds which data.

#### Disadvantages
- **Hotspots**: if data is inserted in key order (e.g., auto-incrementing IDs, timestamps), all writes go to the latest shard. That shard becomes a hotspot while all others are idle.
- **Uneven distribution**: if some ranges have many more records (e.g., user activity is concentrated in recently created accounts), some shards fill up while others remain sparse.
- **Resharding complexity**: when a shard fills up, you must split it — this requires migrating half its data to a new shard and updating the routing table. Non-trivial operation.

#### When to Use
- When range queries are a primary access pattern (time-series data, ordered event logs).
- When writes are not sequential (e.g., user IDs are randomly assigned, not auto-incrementing).

### Hash-Based Sharding

#### How It Works
- Apply a hash function to the shard key and use modulo or consistent hashing to determine the target shard.
- `shard = hash(user_id) % num_shards`

#### Advantages
- **Even distribution**: hash functions distribute keys uniformly across shards. No hotspots from sequential inserts.
- **Simple routing**: no routing table needed; the client computes the shard directly from the key.

#### Disadvantages
- **Range queries are impossible**: users with IDs 1–100 are spread randomly across all shards. A range query requires querying all shards (scatter-gather) and merging results.
- **Resharding is expensive with naive modulo**: adding one shard changes `num_shards`, invalidating nearly all `hash(key) % num_shards` mappings. Almost all data must be moved. **Solution**: consistent hashing minimizes reshuffling.
- **Hotspot if shard key has low cardinality**: if many users share a shard key value (e.g., sharding by country, and 50% of users are in one country), you get a hotspot.

#### When to Use
- When point lookups (by key) are the primary access pattern.
- When even load distribution is critical and range queries are not needed.
- Combined with consistent hashing for dynamic clusters.

### Directory-Based (Dynamic) Sharding

#### How It Works
- An external **lookup service** (shard directory) maintains a mapping: shard key → shard ID.
- Clients query the directory service before making a database request.
- Directory can map individual keys, key prefixes, or key ranges.

#### Advantages
- **Maximum flexibility**: can remap individual keys or small ranges without touching other data.
- **Easy resharding**: update the directory entry without moving data (or move data to a new shard and update the entry atomically).
- **Handles hotspots**: a single hot key can be remapped to a dedicated shard.

#### Disadvantages
- **Directory is a potential SPOF**: if the directory service is down, no database requests can be made. Must be highly available (replicated, with local caching in clients).
- **Added latency**: every request requires a directory lookup (mitigated by client-side caching of the directory).
- **Consistency challenges**: the directory must be consistent. A stale directory entry routes requests to the wrong shard.

#### When to Use
- When maximum operational flexibility is needed.
- For very large datasets where automated resharding based on load is required (directory is updated by an automated resharding process).
- Used by: Instagram (early architecture), Pinterest.

### Hot Spots and How to Handle Them

#### Celebrity Problem
- A specific user/entity generates disproportionate activity (e.g., a celebrity with millions of followers posts content).
- All reads for that entity go to a single shard → hot shard.

#### Mitigation Strategies
1. **Add random salt to shard key**: Append a random suffix (e.g., `celebrity_id + random(0, 100)`) to distribute a celebrity's data across 100 shards. Reads must query all 100 and aggregate. Writes are distributed.
2. **Dedicated shard for hot entities**: Identify hot keys and move them to a dedicated shard (or dedicated database). Directory-based sharding enables this.
3. **Read replicas for hot shards**: Add read replicas specifically for the hot shard to spread read load.
4. **Caching**: Cache the hot entity's data in a distributed cache (Redis). Reads hit the cache, not the database.

### Resharding Strategies
When shards become too large or unevenly loaded:
1. **Double the shards**: Split each shard into two (consistent hashing makes this less disruptive). Requires migrating half each shard's data.
2. **Online resharding**: Use dual-write (write to both old and new shard placement) during migration, then cut over. Zero downtime.
3. **Logical shards**: Use more logical shards than physical shards. A physical database hosts many logical shards. When resharding, move logical shards between physical databases — faster than moving individual rows.

---

## Redundancy Patterns

### N+1 Redundancy
- Deploy N servers needed for normal load, plus 1 extra for redundancy.
- If one server fails, the remaining N servers (at full capacity) absorb the load.
- The +1 acts as a hot spare: it's already running and handling some traffic, so no warm-up needed.
- **Cost-effective**: only 1 extra server. **Risk**: if the failed server's load is high, the remaining N servers may be at or near capacity, leaving no headroom for traffic spikes.
- Common in: web server fleets, database read replica pools.

### 2N Redundancy
- Deploy twice as many servers as needed for the load.
- Each server runs at 50% capacity during normal operation.
- If half the servers fail, the remaining half absorb all load (each now at 100% capacity).
- **More expensive but safer**: can tolerate loss of 50% of capacity without degradation.
- Common in: power systems (two redundant power supplies), critical financial transaction systems, payment processors.

### Geographic Redundancy
- Deploy infrastructure in multiple geographic locations (data centers, cloud regions, availability zones).
- Protects against: data center fire/flood/power failure, regional network outages, cloud provider regional failures, natural disasters.

#### Availability Zone (AZ) Redundancy
- Within a cloud region (e.g., us-east-1), there are multiple AZs (us-east-1a, us-east-1b, us-east-1c).
- Each AZ is a separate data center with independent power, cooling, and networking.
- Deploy across 3 AZs minimum for intra-region redundancy.
- A single AZ failure (which happens occasionally — us-east-1a has had notable failures) doesn't impact service.

#### Multi-Region Redundancy
- Active-active across 2+ regions (Netflix model above).
- Active-passive across regions: one region is primary, another is warm standby.
- **RTO (Recovery Time Objective)**: how quickly can you recover after a failure? Active-active: near-zero. Active-passive: minutes to tens of minutes.
- **RPO (Recovery Point Objective)**: how much data can you lose? Synchronous replication: zero. Asynchronous replication: seconds to minutes of data.

### Database Redundancy Patterns
- **Primary-Replica replication**: One writable primary, N read-only replicas. Replicas can serve read traffic. On primary failure: promote a replica to primary (automated with tools like Orchestrator, Patroni for PostgreSQL, MHA for MySQL).
- **Multi-primary**: Multiple writable nodes. Writes can go to any node. Conflict resolution required. Used in: CockroachDB, Cassandra, DynamoDB (global tables).
- **Quorum writes/reads**: A write is acknowledged only after W nodes confirm it; a read requires R nodes to respond. For strong consistency: W + R > N (where N = total replicas). Cassandra, DynamoDB, and etcd use quorum-based consistency.

---

## Key Takeaways

1. **Active-active multi-region is the gold standard** for eliminating geographic SPOFs. It requires stateless services, distributed caches (EVCache), and DNS-level global traffic management.
2. **Chaos Engineering (Netflix Simian Army)** is not optional at scale — you must prove your redundancy actually works by deliberately inducing failures in production. "Resilience by disaster drill."
3. **GeoDNS + health checks** enable automatic traffic rerouting at the DNS level. Keep DNS TTLs low (60s) for fast failover, and run health checks frequently (every 10-30 seconds).
4. **Hash sharding prevents hotspots for sequential inserts** but kills range query efficiency. Range sharding enables range queries but creates write hotspots. Choose based on your access patterns.
5. **Directory-based sharding** provides maximum operational flexibility at the cost of an additional lookup hop. Use when you need to remap hot keys to dedicated shards.
6. **N+1 redundancy is minimum viable**; use 2N for systems where even brief degradation is unacceptable (payments, auth).
7. **The resharding problem is why you should shard generously upfront**: start with more shards than you need (using logical/virtual shards), so you can add physical capacity by moving logical shards rather than splitting live shards.
8. **EVCache cross-region replication** shows that even cache layers must be geo-redundant to avoid cold-cache thundering herd during regional failovers.
