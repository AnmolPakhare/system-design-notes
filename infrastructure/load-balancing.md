# Load Balancing

Load balancing is the practice of distributing incoming network traffic across multiple backend servers to ensure no single server bears too much demand. It improves availability, reliability, and throughput of applications. Modern systems use a combination of hardware and software load balancers, DNS-based balancing, and client-side load balancing to achieve resilience at every layer.

---

## Consistent Hashing

### What It Is
Consistent hashing is a distributed hashing scheme that maps both keys (data or requests) and nodes (servers or cache instances) onto a circular hash ring (the interval [0,1) wrapped into a circle). The key insight is that when the cluster topology changes, only a minimal fraction of keys need to be remapped.

### The Hash Ring
- The entire key space is mapped onto a circle (ring).
- Each server is hashed to one or more positions on the ring.
- To find which server owns a key: hash the key, then walk clockwise around the ring until you find a server.
- The first server encountered clockwise is the owner of that key.

### Minimal Reshuffling
- In naive modulo hashing (`hash(key) % N`), adding or removing a node invalidates nearly all existing mappings because `N` changes.
- With consistent hashing, only approximately `K/N` keys need to move when a node is added or removed, where `K` = total keys and `N` = number of nodes.
- When a new node is added, it only takes over the keys from the next clockwise neighbor.
- When a node is removed, its keys pass to the next clockwise neighbor.
- All other keys remain undisturbed — critical for cache warmth and database routing.

### Virtual Nodes (vnodes)
- A single physical server maps to multiple positions on the ring, called virtual nodes or replicas.
- Created by hashing tuples like `(server_id, replica_number)`: e.g., `hash("server1:0")`, `hash("server1:1")`, `hash("server1:2")`.
- Benefits:
  - **Better load distribution**: With few physical nodes, pure consistent hashing can create uneven partitions. Virtual nodes smooth this out statistically.
  - **Fault tolerance spread**: When a node fails, its load is distributed across many nodes (each vnode neighbor is likely a different physical server), rather than dumping all load on one neighbor.
  - **Gradual rebalancing**: More granular redistribution when nodes join/leave.
- Typical systems use 100–200 virtual nodes per physical server.

### Weighted Nodes
- In heterogeneous clusters, servers have different capacities (RAM, CPU).
- Weighted consistent hashing assigns proportionally more virtual nodes to more powerful servers.
- A server with twice the capacity gets twice the virtual nodes, receiving roughly twice the key-space.
- This is how systems like Cassandra handle mixed-hardware rings.

### How It Works — Step by Step
1. Choose a consistent hash function (MD5, SHA-1, MurmurHash3).
2. Hash each server to `V` positions on the ring (where `V` = number of virtual nodes per server).
3. To route a request for key `k`: compute `h = hash(k)`, then find the smallest ring position >= `h` (wrap around if needed). The server owning that ring position handles the request.
4. To add server `S_new`: insert its virtual nodes into the ring. Keys that now fall between a vnode of `S_new` and the previous clockwise position migrate to `S_new`.
5. To remove server `S_old`: delete its virtual nodes. Its keys are picked up by the next clockwise neighbor for each vnode.

### Tradeoffs
| Aspect | Consistent Hashing | Modulo Hashing |
|--------|-------------------|----------------|
| Reshuffling on node add/remove | O(K/N) keys move | Nearly all keys move |
| Load distribution | Good with virtual nodes | Perfect if stable |
| Implementation complexity | Moderate | Simple |
| Hotspot handling | Requires careful vnode tuning | Even by definition |

### Takeaways
- Use consistent hashing whenever the cluster size changes dynamically (auto-scaling, node failures).
- Virtual nodes are non-negotiable in production — use at least 100 per node.
- Used in: Amazon DynamoDB, Apache Cassandra, Memcached (ketama), Redis Cluster, Riak.

---

## Netflix Zuul — Connection Churn and Adaptive Retries

### What Is Zuul
Netflix Zuul is an L7 (application-layer) gateway / edge proxy. All inbound traffic to Netflix's microservices passes through a fleet of Zuul instances. At Netflix's scale, Zuul handles tens of billions of requests per day. Zuul is built on Netty (non-blocking NIO) and runs in a cloud-native environment with Eureka for service discovery.

### Connection Churn Problem
- Zuul maintains a connection pool to each origin (upstream microservice).
- When deployments happen, origin servers restart frequently. Each restart breaks existing connections.
- At Netflix's deployment frequency (hundreds of deploys per day), this causes massive **connection churn** — connections being torn down and re-established constantly.
- Each new TCP connection has overhead: TCP handshake (1 RTT), TLS handshake (1-2 RTT), connection pool warm-up.
- During peak traffic, churn can cascade: connection failures trigger retries, which create more load, which trigger more failures.

### EurekaClient Integration
- Zuul uses EurekaClient (Netflix's service registry client) to discover origin instances.
- Eureka maintains a list of healthy instances for each service. Zuul subscribes to these updates.
- When an instance is deregistered (during a deploy), Zuul must drain existing connections to that instance gracefully.
- **Problem**: Eureka propagation has inherent latency (eventual consistency). Zuul may continue sending requests to a deregistering instance for several seconds.
- **Solution**: Zuul implements a "STOPS_TRAFFIC" state where it stops sending new requests to an instance while allowing in-flight requests to complete (graceful connection draining).

### Origin Concurrency Limits
- Each origin service in Zuul has a configured concurrency limit — maximum number of simultaneous in-flight requests.
- This acts as a **bulkhead**: if origin A is slow/overloaded, Zuul rejects new requests to A quickly rather than letting its own thread pool exhaust.
- Concurrency limits are tracked with atomic counters. When the limit is reached, Zuul returns a 503 immediately.
- This protects Zuul itself from being overwhelmed while also signaling upstream load balancers to reroute.

### Adaptive Retries
- Simple retry-on-failure is dangerous: it amplifies load on an already struggling origin (retry storm).
- Zuul implements adaptive retries with the following logic:
  - Retries are only attempted for **idempotent** requests (GET, HEAD, safe POSTs marked as idempotent).
  - A retry budget is maintained per origin: the system tracks the retry rate and caps it (e.g., max 10% of requests can be retries).
  - If retry rate exceeds budget, additional retries are suppressed.
  - Retries use **exponential backoff with jitter** to avoid synchronized retry storms.
  - Retries are routed to a **different** origin instance (not the same one that just failed).

### Key Architecture Patterns
- **Connection pooling per origin**: Zuul keeps warm connection pools to each origin. Pool size is bounded by concurrency limits.
- **Ribbon client**: Before Zuul 2 (Netty-based), Netflix used Ribbon for client-side load balancing within Zuul. Ribbon implements round-robin, weighted, and availability-filtered load balancing.
- **Passive health checks**: Zuul tracks error rates and latency per origin instance. Instances with high error rates are temporarily removed from rotation (circuit-breaker style).
- **Request passport**: Each request carries metadata (origin, retry count, latency at each hop) for observability and adaptive decisions.

### Tradeoffs
- Adaptive retries add complexity but are critical at scale — simple retries cause thundering herd.
- Concurrency limits require careful tuning: too low causes unnecessary 503s, too high allows overload propagation.
- Eureka eventual consistency means there's always a window where Zuul routes to unhealthy instances — must be handled at connection level.

---

## Google Subsetting Algorithm

### The Fan-out Problem
In a large microservice architecture, every client potentially maintains connections to every server in a backend pool. With 1000 client instances and 1000 server instances, the total connection count is 1,000,000. This is the **connection fan-out** problem:
- Memory overhead: each TCP/TLS connection consumes kernel memory on both sides.
- File descriptor limits: servers have OS-level limits on open file descriptors.
- Health check overhead: each client pings each server periodically.

### Google's Subsetting Approach
Rather than connecting to all backends, each client maintains connections to a **subset** of backends (e.g., 20-100 out of thousands).
- The subset is chosen to be **deterministic** given a client identity and backend list, so that subsets are stable across restarts and can be reasoned about.
- Each backend is included in roughly the same number of client subsets (balanced coverage).
- Total connections: `num_clients * subset_size` instead of `num_clients * num_backends`.

### Deterministic Subsetting Algorithm
1. Sort the backend list consistently (alphabetically by hostname).
2. For each client, use a hash of the client ID to determine a starting offset in the backend list.
3. Select `subset_size` consecutive backends starting from that offset (wrapping around).
4. This ensures every backend is covered by approximately `(num_clients * subset_size) / num_backends` clients.

### The Bandaid Algorithm
Google identified a problem with pure deterministic subsetting: when backends are added/removed, the deterministic assignment can cause large-scale connection reshuffling. The Bandaid algorithm (described in Google's SRE book) mitigates this:
- Subsets are reassigned lazily (only when a client restarts or its subset becomes unhealthy).
- A hysteresis mechanism prevents rapid cycling of subset membership.
- Result: stable subsets under normal operation, graceful adaptation during scaling events.

### Load Imbalance Risk
- With subsets, a slow backend only affects the clients in its subset (bounded blast radius).
- But if a subset has a disproportionately loaded client or a hot-key client, some backends may see higher load.
- Mitigation: use least-connections (or EWMA-weighted) load balancing within each client's subset.

### Takeaways
- Subsetting is critical at Google/hyperscaler scale — reduces connection count by orders of magnitude.
- Subsetting is implemented in gRPC's channel management and in Google's internal Stubby RPC framework.
- For most systems (< 10,000 backends), full-mesh connections are manageable; subsetting becomes important at hyperscale.

---

## Load Balancing Algorithms

### Round Robin
- **How it works**: Requests are distributed evenly across servers in a circular sequence. Server 1, Server 2, Server 3, Server 1, ...
- **Best for**: Homogeneous servers with similar processing times (stateless services, simple HTTP).
- **Problem**: Does not account for varying request cost. A heavy request and a lightweight request both count as "one turn."
- **Weighted Round Robin**: Assign weights to servers proportional to their capacity. A server with weight 3 gets 3 requests for every 1 request to a weight-1 server.

### Least Connections
- **How it works**: The load balancer tracks the number of active connections to each server. New requests go to the server with the fewest active connections.
- **Best for**: Long-lived connections (WebSockets, gRPC streams, database connections) where request duration varies significantly.
- **Implementation**: Requires the load balancer to maintain connection count state — adds overhead.
- **Variant — Least Response Time**: Routes to the server with fewest connections AND lowest average response time. Better for latency-sensitive workloads.
- **Variant — EWMA (Exponentially Weighted Moving Average)**: Used by Finagle (Twitter) and Envoy. Tracks a moving average of request latency per backend. Routes to the backend with the lowest EWMA score. Adapts dynamically to slow backends.

### IP Hash (Source IP Affinity)
- **How it works**: `hash(client_IP) % num_servers` determines which server handles the request. The same client IP always goes to the same server.
- **Best for**: Applications that require session affinity but don't use cookies (gaming, some streaming protocols).
- **Problems**:
  - NAT: Many clients share a single external IP, concentrating load on one server.
  - Dynamic IPs: Mobile clients change IPs frequently, breaking affinity.
  - Uneven distribution with small numbers of clients.

### Weighted Load Balancing
- Extends any base algorithm (round robin, least connections) with server weights.
- Weights can be static (manually configured) or dynamic (adjusted based on real-time health metrics, response time, error rate).
- Netflix's Ribbon and Envoy both support dynamic weight adjustment based on backend health.

### Random with Two Choices (Power of Two)
- Pick 2 random servers, route to whichever has fewer active connections.
- Surprisingly effective: achieves near-optimal load distribution with O(1) overhead.
- Used in HAProxy, Nginx, and many modern LB implementations.

### Algorithm Comparison Table
| Algorithm | State Required | Handles Varying Load | Sticky | Complexity |
|-----------|---------------|---------------------|--------|------------|
| Round Robin | None | No | No | O(1) |
| Weighted Round Robin | Weights only | Partial | No | O(1) |
| Least Connections | Per-server count | Yes | No | O(1) amortized |
| EWMA | Per-server avg | Yes | No | O(1) |
| IP Hash | None | No | Yes | O(1) |
| Power of Two | Per-server count | Yes | No | O(1) |

---

## Sticky Sessions (Session Affinity)

### What It Is
Sticky sessions ensure that requests from the same client (or session) are consistently routed to the same backend server. This is needed when server-side state (like an HTTP session, in-memory cache of user data, or WebSocket connection state) cannot be easily shared across servers.

### Cookie-Based Stickiness
- The load balancer inserts a cookie (e.g., `SERVERID=server2`) into the response.
- On subsequent requests, the client sends this cookie, and the LB routes to the designated server.
- Can be implemented at the LB level (LB sets/reads the cookie) or application level (app generates an affinity token).
- **AWS ALB**: Uses `AWSALB` cookie. **Nginx**: Uses `sticky cookie` directive. **HAProxy**: Uses `cookie` directive.
- **Problem**: If the target server goes down, the sticky cookie becomes invalid. Need fallback logic (pick a new server, invalidate cookie).

### IP-Based Stickiness
- Uses client IP (or IP+port tuple) to determine server affinity.
- No cookie overhead, works for non-HTTP protocols.
- **Problems**: Same as IP hash — NAT concentration, mobile IP changes.

### Session Duration and Timeouts
- Sticky sessions should have a TTL matching the user session length.
- If the TTL is too long: servers accumulate state from long-dead sessions, creating memory pressure.
- If the TTL is too short: sessions re-bind mid-session, breaking application state.

### When Sticky Sessions Break
- **Server failure**: All sessions on that server are lost. Application must handle graceful re-authentication.
- **Scaling events**: When new servers are added, existing sessions remain on old servers (stickiness prevents rebalancing). New sessions go to new servers. Load can remain uneven until sessions age out.
- **Rolling deployments**: During a deploy, requests to the new version of a server that had state on the old version will find no state.

### Stateless Architecture as the Alternative
The industry consensus is to avoid sticky sessions by making application servers stateless:
- **Externalize session state**: Store sessions in Redis, Memcached, or a database. Any server can serve any request.
- **JWT tokens**: Encode session data in signed tokens that the client carries. Servers validate the token without needing shared state.
- **Benefits of statelessness**: Any server can handle any request → perfect load distribution, easier horizontal scaling, simpler deployments, no stickiness-related failure modes.
- **Cost**: Session store becomes a bottleneck and point of failure. Must be highly available (Redis Cluster, Redis Sentinel).

### Hybrid Approach
- Use stateless architecture for most data (auth via JWT, preferences via CDN).
- Use sticky sessions only for inherently stateful connections (WebSocket, long-polling, multiplayer game state).
- Even then, prefer a pub/sub or shared memory layer (Redis pub/sub, Kafka) to allow connection migration.

---

## Key Takeaways

1. **Consistent hashing** is the go-to solution for distributing data across a dynamically sized cluster. Always use virtual nodes (100+ per server) in production.
2. **Netflix Zuul** illustrates how at scale, connection management, retry budgets, and concurrency limits are as important as routing logic itself.
3. **Google subsetting** reduces connection overhead from O(clients × backends) to O(clients × subset_size) — critical at hyperscale.
4. **Algorithm selection**: Use round robin for homogeneous stateless services; use least connections or EWMA for heterogeneous or long-lived connections.
5. **Avoid sticky sessions** in new designs — externalize state to Redis/Memcached and make services stateless. Sticky sessions create uneven load distribution and complicate deployments.
6. **Defense in depth**: Layer load balancing at DNS (GeoDNS), L4 (TCP/UDP), and L7 (HTTP). Each layer provides different capabilities and failure isolation.
7. **Retry logic must be budget-aware** — unbounded retries under load cause thundering herd and amplify failures rather than masking them.
