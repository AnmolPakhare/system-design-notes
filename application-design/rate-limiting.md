# Rate Limiting: Algorithms, Circuit Breaker, and Production Implementations

Comprehensive reference notes on rate limiting algorithms and the circuit breaker pattern for system design interviews. Covers all major algorithms with their tradeoffs, the circuit breaker pattern from Fowler's original description, and Uber's production GCRA implementation.

---

## Why Rate Limiting?

Rate limiting controls the rate at which clients can make requests to a service. It serves multiple purposes:

**Service Protection**: Prevents a single client or buggy consumer from overwhelming the system with more requests than it can handle.

**Fair Usage**: Ensures all clients get equitable access to shared resources.

**Cost Management**: Cloud services often charge per request. Runaway clients can incur unexpected costs.

**Security**: Limits damage from credential stuffing attacks, scraping, and denial-of-service.

**SLA Enforcement**: Different client tiers get different rate limits (free tier: 100 req/hour, paid tier: 10,000 req/hour).

### Rate Limiting Dimensions

- **By API key**: Most common for public APIs
- **By user ID**: For authenticated APIs
- **By IP address**: For unauthenticated endpoints
- **By endpoint**: More restrictive limits for expensive write endpoints
- **By region**: Limit traffic from specific geographies
- **Global vs. per-instance**: Distributed rate limiting requires coordination across server instances

### Implementation Placement

- **API Gateway**: Rate limiting at the edge before requests hit application servers (recommended)
- **Application middleware**: Rate limiting within the service
- **Service mesh (Envoy)**: Rate limiting at the sidecar proxy level

---

## Token Bucket Algorithm

### Concept

The Token Bucket is the most widely used rate limiting algorithm. Imagine a bucket that holds tokens:
- The bucket has a maximum capacity `B` (burst size)
- Tokens are added at a constant rate `R` (e.g., 10 tokens per second)
- When the bucket is full, additional tokens are discarded
- Each request consumes one token (or N tokens for weight-based limiting)
- If the bucket has no tokens, the request is rejected (or queued)

### How It Works

```
Bucket capacity: B = 100 tokens
Refill rate: R = 10 tokens/second

T=0:    Bucket has 100 tokens
T=0:    10 requests arrive → consume 10 tokens → 90 remaining
T=0:    90 more requests arrive → consume 90 tokens → 0 remaining
T=0:    10 more requests → REJECTED (no tokens)
T=1:    Bucket refills 10 tokens → 10 available
T=1:    10 requests → consume 10 tokens → 0 remaining
```

### Burst vs. Smooth Traffic

The burst capacity `B` allows **bursty traffic** — a client can send a burst of up to `B` requests instantaneously as long as they have accumulated enough tokens. After the burst, they are limited to the refill rate `R`.

This is intentional and desirable: legitimate clients have bursty access patterns (a mobile app that syncs when the user opens it), and the token bucket accommodates this gracefully.

### Implementation

```python
class TokenBucket:
    def __init__(self, capacity: int, refill_rate: float):
        self.capacity = capacity
        self.tokens = capacity
        self.refill_rate = refill_rate  # tokens per second
        self.last_refill = time.time()
    
    def consume(self, tokens: int = 1) -> bool:
        self._refill()
        if self.tokens >= tokens:
            self.tokens -= tokens
            return True  # Request allowed
        return False  # Request rejected
    
    def _refill(self):
        now = time.time()
        elapsed = now - self.last_refill
        self.tokens = min(self.capacity, self.tokens + elapsed * self.refill_rate)
        self.last_refill = now
```

**Redis-based distributed implementation**: Store `(tokens, last_refill_timestamp)` in Redis. Use a Lua script for atomic read-modify-write to prevent race conditions in multi-server environments.

### Advantages

- Simple to understand and implement
- Handles burst traffic gracefully
- Smooth average rate enforcement
- Memory-efficient: O(1) per client (just tokens + timestamp)

### Disadvantages

- Requires atomic operations in distributed environments (Redis Lua scripts or CAS)
- The burst capacity `B` can allow a large instantaneous spike that downstream services may not handle

---

## Leaky Bucket Algorithm

### Concept

The Leaky Bucket models traffic as water poured into a bucket that leaks at a constant rate. No matter how fast requests arrive, they exit the bucket (are processed) at a fixed rate.

- Requests enter the bucket (queue)
- If the bucket (queue) is full, new requests overflow (are rejected)
- Requests are processed at a constant rate regardless of input rate

### How It Works

```
Bucket (queue) capacity: Q = 100 requests
Processing rate: R = 10 requests/second

Burst of 150 requests arrives at T=0:
- 100 requests enter the queue (bucket full)
- 50 requests are rejected (overflow)
- At T=1: 10 processed, queue=90, 10 more can enter
- At T=10: 100 processed, queue=0
```

### Traffic Smoothing

Leaky bucket enforces a **constant output rate** regardless of input burstiness. This is valuable when downstream services cannot handle variable load — it acts as a shock absorber.

Example: A payment processor that can handle exactly 100 transactions/second benefits from a leaky bucket that smooths the input stream to exactly 100 TPS, even if requests arrive in bursts.

### Comparison: Token Bucket vs. Leaky Bucket

| Aspect | Token Bucket | Leaky Bucket |
|---|---|---|
| Output rate | Variable (up to burst) | Constant (always R/s) |
| Burst handling | Allows instantaneous bursts | Queues bursts, no instant processing |
| Queue | No queue (immediate reject on empty) | Queue with bounded capacity |
| Use case | Public APIs with bursty clients | Output rate control to downstream |
| Memory | O(1) per client | O(queue_size) |

### Advantages

- Constant output rate protects downstream services
- Intuitive queue metaphor

### Disadvantages

- No burst accommodation — even legitimate short bursts are queued, adding latency
- Queue itself can build up latency
- If the input rate is consistently above the leak rate, the queue fills and requests are lost (not just delayed)

---

## Fixed Window Counter

### How It Works

Divide time into fixed windows (e.g., 1-minute windows). Count requests per client within each window. Reject requests when the count exceeds the limit.

```
Window 1: [00:00:00 - 00:01:00] → client A: 45 requests ✓
Window 2: [00:01:00 - 00:02:00] → client A: 100 requests (limit reached at 60s mark)
```

**Redis implementation:**
```python
def is_allowed(client_id: str, limit: int, window_seconds: int) -> bool:
    window_key = f"rl:{client_id}:{int(time.time() / window_seconds)}"
    count = redis.incr(window_key)
    if count == 1:
        redis.expire(window_key, window_seconds)
    return count <= limit
```

### Advantages

- Simple to implement and understand
- Memory-efficient: one counter per client per window
- Predictable reset times (clients know when their window resets)

### Disadvantages: The Boundary Burst Problem

A critical flaw — a client can effectively double the limit by sending requests at the window boundary:

```
Window 1 limit: 100 requests/minute
Window 2 limit: 100 requests/minute

T=00:59: 100 requests sent (uses Window 1's entire budget)
T=01:00: 100 requests sent (uses Window 2's entire budget)
Result: 200 requests in a 2-second span → 6000 req/minute effective rate!
```

This can overwhelm downstream services despite appearing to comply with the rate limit.

---

## Sliding Window Log

### How It Works

Maintain a log of timestamps for every request from each client. When a new request arrives:
1. Remove all timestamps older than the window duration
2. Count remaining timestamps
3. If count < limit, allow the request and add the timestamp
4. Otherwise, reject

```python
def is_allowed(client_id: str, limit: int, window_ms: int) -> bool:
    now = time.time() * 1000  # milliseconds
    window_start = now - window_ms
    
    key = f"rl:{client_id}"
    
    with redis.pipeline() as pipe:
        pipe.zremrangebyscore(key, 0, window_start)  # Remove old timestamps
        pipe.zcard(key)                               # Count remaining
        pipe.zadd(key, {str(uuid.uuid4()): now})     # Add current request
        pipe.expire(key, window_ms // 1000 + 1)
        _, count, _, _ = pipe.execute()
    
    return count < limit
```

### Advantages

- **Accurate**: No boundary burst problem — the window truly slides with time
- Precise rate enforcement

### Disadvantages

- **Memory intensive**: Stores every request timestamp per client. For 1000 requests/hour per 1M clients = 1 billion entries in memory
- **Computation per request**: Must scan and remove old entries on every request
- Impractical for high-cardinality clients at scale

---

## Sliding Window Counter

### How It Works

A hybrid approach combining the memory efficiency of fixed window counters with the accuracy of sliding window logs. Uses two fixed windows and estimates the count in the sliding window through linear interpolation.

```
Current window count: 40 requests (started 30 seconds ago, so 50% into the window)
Previous window count: 80 requests
Window size: 60 seconds

Estimated count in last 60 seconds:
= current_count + previous_count × (window_size - elapsed) / window_size
= 40 + 80 × (60 - 30) / 60
= 40 + 80 × 0.5
= 40 + 40
= 80 requests in last 60 seconds
```

### Advantages

- Memory efficient: only two counters per client (current + previous window)
- More accurate than fixed window (handles boundary burst problem)
- Good approximation — typically within 0.1% of perfect sliding window accuracy

### Disadvantages

- Approximate, not exact — slight over/under-counting at window boundaries
- More complex than fixed window

### When to Use Each Algorithm

| Algorithm | Memory | Accuracy | Burst | Best Use Case |
|---|---|---|---|---|
| Token Bucket | O(1) | Good | Allows | Public APIs, general purpose |
| Leaky Bucket | O(queue) | Good | Queues | Output rate smoothing |
| Fixed Window | O(1) | Poor (boundary) | Allows at boundary | Simple, non-critical limiting |
| Sliding Window Log | O(requests) | Perfect | None | Low-volume, high-accuracy |
| Sliding Window Counter | O(1) | Near-perfect | Partial | High-volume, accurate limiting |

---

## Circuit Breaker Pattern

### Problem

In a microservices system, Service A calls Service B. If Service B becomes slow or unavailable:
- Service A's threads block waiting for timeout
- Thread pool exhausts
- Service A becomes slow
- Services calling A are now also blocked
- The failure cascades through the entire system

Without a circuit breaker, a failure in one downstream service can take down an entire call chain.

### States (Fowler's Original Description)

The circuit breaker is a stateful proxy wrapping a protected function call. It transitions through three states:

**CLOSED State (Normal Operation)**

All requests pass through to the downstream service. The breaker monitors outcomes:
- On success: reset failure counter
- On failure or timeout: increment failure counter
- If failure counter exceeds threshold: transition to OPEN

Threshold example: 5 failures within 10 seconds.

```
Client → [Circuit: CLOSED] → Downstream Service
            ↓ if failures > threshold
          [OPEN]
```

**OPEN State (Failure Mode)**

All requests immediately fail without attempting the downstream call. The circuit "trips" and short-circuits:
- Callers get an error immediately, not after a timeout
- Prevents resource exhaustion (no blocked threads)
- Gives the downstream service time to recover
- After `reset_timeout` elapses, transition to HALF-OPEN

Fowler's exact description: "all further calls to the circuit breaker return with an error, without the protected call being made at all."

```
Client → [Circuit: OPEN] → Immediate Error (no downstream call)
            ↓ after reset_timeout
          [HALF-OPEN]
```

**HALF-OPEN State (Testing Recovery)**

A limited number of trial requests are allowed through to the downstream service:
- If the trial request **succeeds**: Transition back to CLOSED. The downstream has recovered.
- If the trial request **fails**: Transition back to OPEN. Not recovered yet. Reset the timeout and wait again.

This provides automatic recovery without manual intervention.

```
Client → [Circuit: HALF-OPEN] → Test request to downstream
  Success → [CLOSED]
  Failure → [OPEN] (reset timeout)
```

### Configuration Parameters

| Parameter | Typical Value | Purpose |
|---|---|---|
| Failure threshold | 5 failures | Number of failures before opening |
| Failure window | 10 seconds | Time window for counting failures |
| Reset timeout | 30-60 seconds | Time in OPEN before trying HALF-OPEN |
| Success threshold | 2 consecutive | Successes needed to close from HALF-OPEN |
| Invocation timeout | Downstream SLA | Treat slow responses as failures |

### What Counts as a Failure?

- Explicit exceptions thrown by the downstream call
- Timeout exceeded (important — slow calls should trip the breaker too)
- Thread pool exhaustion
- Optional: HTTP 5xx responses (configurable)
- Typically NOT: HTTP 4xx responses (client errors, not service failures)

### Fallback Strategies

When the circuit is OPEN, options for handling the request:
- **Return cached data**: Serve stale data from cache while the primary service is down
- **Return a default response**: Return a safe empty/default response
- **Queue for retry**: Store the request for later processing
- **Fail fast**: Return an error immediately with a clear error message

### Monitoring and Alerting

Circuit state transitions are critical production signals:
- **CLOSED → OPEN**: Downstream service is failing; alert on-call engineer
- **OPEN → HALF-OPEN**: Recovery attempt starting
- **HALF-OPEN → OPEN**: Recovery attempt failed; escalate
- **HALF-OPEN → CLOSED**: Service recovered; incident potentially over

Dashboards should show circuit breaker states in real time across all service-to-service connections.

### Implementation Libraries

**Java:**
- Resilience4j: Modern, lightweight, functional style
  ```java
  CircuitBreaker cb = CircuitBreaker.of("paymentService", config);
  Supplier<Response> decorated = CircuitBreaker.decorateSupplier(cb, () -> paymentClient.charge(request));
  Try<Response> result = Try.ofSupplier(decorated)
      .recover(CallNotPermittedException.class, ex -> fallbackResponse());
  ```
- Netflix Hystrix (deprecated in favor of Resilience4j)

**Go**: sony/gobreaker, afex/hystrix-go

**Python**: circuitbreaker library, pybreaker

### Circuit Breaker vs. Retry

Retries and circuit breakers solve different problems and should be used together:
- **Retry**: For transient failures (network hiccup) — retry the same request
- **Circuit Breaker**: For sustained failures — stop trying until the service recovers

**Anti-pattern**: Retrying into an open circuit multiplies the load on a struggling service. Circuit breakers prevent this by failing fast before the retry logic even runs.

```
Request → Retry Logic → Circuit Breaker → Downstream Service
                           (OPEN: fail fast, no retry)
```

---

## Uber Rate Limiter: GCRA Algorithm

### What Is GCRA?

GCRA (Generic Cell Rate Algorithm) is a rate limiting algorithm originally designed for ATM network traffic shaping in the 1990s. Uber adopted GCRA for their distributed rate limiter because it provides smooth rate limiting without the boundary burst problem of fixed windows.

GCRA is equivalent to a leaky bucket with a virtual scheduling mechanism — it determines whether a new request arrives "in time" based on when the last request was processed.

### GCRA Mechanics

GCRA tracks a "theoretical arrival time" (TAT) — the time at which a new request would be "on schedule" given the desired rate.

Key parameters:
- `T`: The emission interval (time between allowed requests) = 1 / rate
- `τ` (tau): The burst tolerance = burst_size × T

For each incoming request:
1. Calculate the new TAT: `new_TAT = max(current_time, TAT) + T`
2. Check if `new_TAT - τ > current_time` → if yes, reject (too early)
3. If allowed: update TAT to `new_TAT`

**The burst tolerance `τ`** allows a client to send `τ/T` requests in a burst before being rate-limited. Without burst tolerance (τ=0), exactly one request is allowed per interval T — pure smooth rate.

### Why GCRA Over Other Algorithms?

**vs. Token Bucket**: GCRA is mathematically equivalent to token bucket but more naturally expressed as a timing constraint. Both produce identical rate limiting behavior.

**vs. Fixed Window**: GCRA has no boundary burst vulnerability — rate limits are enforced continuously, not per-window.

**vs. Sliding Window Log**: GCRA is O(1) memory per client — only TAT needs to be stored.

**For distributed systems**: GCRA state (a single timestamp per client) is easy to store in Redis and update atomically with a Lua script — making it highly suitable for distributed rate limiting.

### Uber's Implementation

Uber implements GCRA as a distributed rate limiter using Redis for shared state:

1. Each rate limit key maps to one Redis entry (the TAT timestamp)
2. A Lua script atomically reads the current TAT, computes the new TAT, and decides allow/reject
3. The Lua script is atomic — no race conditions in a multi-server environment
4. Rate limit configurations (rate, burst) are centralized and dynamically updatable

**Key design decisions:**
- **Lua atomicity**: Avoids the read-increment-write race condition that plagues naive Redis-based rate limiters
- **Centralized config**: Rate limits can be tuned per-client or per-endpoint without code deploys
- **Metrics integration**: Every allow/reject is counted and reported to monitoring for capacity planning

### Distributed Rate Limiting Challenges

When the rate limiter runs on multiple servers, you need to share rate limit state:

**Approach 1: Centralized Redis** (Uber's approach)
- All rate limit state in Redis
- Lua scripts for atomicity
- Single source of truth
- Risk: Redis availability affects rate limiting availability

**Approach 2: Sticky routing**
- Route each client to the same rate limiter instance
- No Redis needed for coordination
- Risk: Uneven load distribution, session affinity requirements

**Approach 3: Local rate limiting with gossip**
- Each server enforces a fraction (1/N) of the total limit
- Approximate but low latency
- Trade accuracy for performance

---

## Key Takeaways

1. **Token Bucket** is the standard recommendation for most API rate limiting — it handles bursts gracefully, is memory-efficient, and is straightforward to implement in Redis with a Lua script.

2. **Fixed Window Counter** is tempting due to simplicity but has the boundary burst problem — a client can double their effective rate limit at window boundaries. Prefer Sliding Window Counter for equivalent memory cost with far better accuracy.

3. **Sliding Window Log** is theoretically perfect but memory-prohibitive at scale — storing every request timestamp for millions of clients is impractical.

4. **Circuit Breaker** is essential in microservices for preventing cascade failures. The three-state model (CLOSED/OPEN/HALF-OPEN) provides both protection and automatic recovery.

5. **Fowler's key insight on circuit breakers**: In OPEN state, requests fail immediately without touching the downstream service — this protects the caller from thread exhaustion, not just the downstream service.

6. **GCRA** is mathematically equivalent to Token Bucket but is particularly well-suited for distributed rate limiting in Redis because the entire state per client is a single timestamp, and decisions can be made atomically with a Lua script.

7. **Always include `Retry-After` header** in 429 responses. Without it, clients retry immediately, compounding the overload problem. With it, clients back off appropriately.

8. **Rate limiting should be at the API gateway layer** (not in individual services) for a consistent, centrally manageable policy.
