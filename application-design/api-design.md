# API Design: REST, GraphQL, gRPC, Versioning, Pagination, and Idempotency

Comprehensive reference notes on API design principles and patterns for system design interviews. Covers REST fundamentals, advanced concerns like idempotency and pagination, and tradeoffs between REST, GraphQL, and gRPC.

---

## REST Principles

### What Is REST?

REST (Representational State Transfer) is an architectural style for distributed hypermedia systems, defined by Roy Fielding in his 2000 doctoral dissertation. It is not a protocol — it's a set of constraints that, when applied to a web API, produce a system with desirable properties: scalability, simplicity, and evolvability.

### The Six REST Constraints

**1. Statelessness**
Each request from client to server must contain all information necessary to understand and process the request. Session state is kept entirely on the client. The server maintains no client session state between requests.

Implications:
- Every request must include authentication credentials (e.g., JWT in Authorization header)
- No server-side sessions
- Scales horizontally with ease — any server can handle any request
- Requests may be larger (must carry authentication context each time)

**2. Uniform Interface**
The most fundamental REST constraint. Simplifies and decouples the architecture:
- **Resource identification in requests**: Resources are identified by URIs (e.g., `/orders/123`). The representation returned (JSON, XML) is separate from the resource itself.
- **Manipulation through representations**: Clients manipulate resources by sending representations with HTTP verbs
- **Self-descriptive messages**: Each message includes enough information to describe how to process it (Content-Type header, status codes)
- **HATEOAS** (Hypermedia As The Engine Of Application State): Responses include links to related actions. Rarely fully implemented in practice.

**3. Client-Server Separation**
UI and data storage are separated, allowing each to evolve independently. The client doesn't need to know about database structure; the server doesn't need to know about UI rendering.

**4. Cacheability**
Responses must define themselves as cacheable or non-cacheable (using Cache-Control, ETag, Last-Modified headers). Caching improves scalability and reduces server load.

**5. Layered System**
The client cannot tell whether it's connected directly to the server or through an intermediary (load balancer, CDN, API gateway). Intermediaries can provide caching, security, and load balancing transparently.

**6. Code on Demand (Optional)**
Servers can extend client functionality by sending executable code (JavaScript). Rarely used in API design.

### Resource Naming Conventions

**Use nouns, not verbs** (the HTTP method provides the verb):
- Correct: `GET /orders`, `POST /orders`, `DELETE /orders/123`
- Wrong: `GET /getOrders`, `POST /createOrder`, `DELETE /deleteOrder/123`

**Hierarchical relationships**:
- `GET /customers/456/orders` — orders for a specific customer
- `GET /customers/456/orders/789` — a specific order for a specific customer
- Keep hierarchy shallow (max 2-3 levels)

**Plural nouns for collections**:
- `GET /products` (collection)
- `GET /products/123` (individual resource)

**Lowercase with hyphens**:
- Correct: `/shipping-addresses`
- Wrong: `/shippingAddresses`, `/ShippingAddresses`

### HTTP Verbs and Semantics

| Verb | Semantics | Idempotent | Safe |
|---|---|---|---|
| GET | Retrieve resource(s) | Yes | Yes |
| POST | Create a new resource | No | No |
| PUT | Replace a resource entirely | Yes | No |
| PATCH | Partially update a resource | No (by spec) | No |
| DELETE | Delete a resource | Yes | No |

**Safe** means the operation has no side effects on the server state (GET, HEAD, OPTIONS).
**Idempotent** means repeating the same request produces the same server state (GET, PUT, DELETE).

### HTTP Status Codes

**2xx Success:**
- `200 OK` — Successful GET, PUT, PATCH
- `201 Created` — Successful POST creating a resource; include `Location` header pointing to the new resource
- `202 Accepted` — Request accepted for async processing
- `204 No Content` — Successful DELETE or update with no response body

**3xx Redirection:**
- `301 Moved Permanently` — Resource has a new URL; update bookmarks
- `304 Not Modified` — Cached response is still valid (used with ETag/If-None-Match)

**4xx Client Errors:**
- `400 Bad Request` — Malformed request or validation failure; include error details in body
- `401 Unauthorized` — Missing or invalid authentication credentials
- `403 Forbidden` — Authenticated but not authorized for this resource
- `404 Not Found` — Resource does not exist
- `409 Conflict` — State conflict (e.g., duplicate creation, optimistic lock failure)
- `422 Unprocessable Entity` — Request is well-formed but semantically invalid
- `429 Too Many Requests` — Rate limit exceeded; include `Retry-After` header

**5xx Server Errors:**
- `500 Internal Server Error` — Unexpected server-side failure
- `502 Bad Gateway` — Upstream service failure
- `503 Service Unavailable` — Server temporarily unable to handle requests
- `504 Gateway Timeout` — Upstream service timed out

### Error Response Format

Consistent, machine-readable error bodies enable clients to handle errors programmatically:

```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "Request validation failed",
    "details": [
      {
        "field": "email",
        "message": "Email address is not valid"
      },
      {
        "field": "age",
        "message": "Age must be a positive integer"
      }
    ],
    "request_id": "req_8f4c2e1d",
    "timestamp": "2024-01-15T10:30:00Z"
  }
}
```

---

## API Versioning

### Why Versioning Is Necessary

APIs are contracts. Clients depend on specific request/response shapes, HTTP status codes, and behavior. Breaking changes cause client failures. Versioning allows the API to evolve while maintaining backward compatibility for existing clients.

**Breaking changes that require versioning:**
- Removing a field from a response
- Renaming a field
- Changing a field's type (string to integer)
- Changing the semantics of an existing endpoint
- Removing an endpoint

**Non-breaking changes (backward compatible, no version bump required):**
- Adding a new optional field to a response
- Adding a new optional request parameter
- Adding a new endpoint

### Strategy 1: URL Path Versioning

```
GET /v1/orders/123
GET /v2/orders/123
```

**Advantages:**
- Immediately visible and obvious to developers
- Easy to test in browsers and curl
- Can be cached by CDN without custom configuration
- Simple routing at the API gateway level

**Disadvantages:**
- Violates REST purity (the version is not a property of the resource)
- Clients must update all URLs when migrating versions
- Multiple URL namespaces to maintain in documentation

**Best for**: Public APIs, APIs consumed by web clients, APIs with infrequent major version bumps. Used by: Stripe, Twilio, GitHub.

### Strategy 2: Header Versioning

```
GET /orders/123
Accept: application/vnd.myapp.v2+json
```

or with a custom header:
```
GET /orders/123
API-Version: 2024-01-01
```

**Advantages:**
- URLs remain clean and stable
- Version is a metadata concern, not a resource identifier
- Supports date-based versioning (used by Stripe's newest API)

**Disadvantages:**
- Not visible in browser address bar
- CDN caching requires Vary header configuration
- Less discoverable for API newcomers
- Custom headers are not standard

**Date-based versioning** (Stripe's approach): Clients specify the API date they were built against. The API guarantees behavior as of that date. New features are added without breaking old clients. This is more sophisticated but requires careful implementation.

### Strategy 3: Query Parameter Versioning

```
GET /orders/123?version=2
GET /orders/123?api-version=2024-01
```

**Advantages:**
- Visible in URL without path pollution
- Easy to test

**Disadvantages:**
- Can conflict with resource query parameters
- Often overlooked in API gateway routing rules
- Less clean than path versioning

**Least preferred** of the three strategies in practice.

### Versioning Best Practices

- **Never break backward compatibility within a version**: Adding fields is fine; removing or renaming requires a new version
- **Sunset old versions with advance notice**: 6-12 months deprecation notice minimum for public APIs
- **Use Sunset and Deprecation headers**: Inform clients programmatically that their version is being retired
- **Support at most 2-3 major versions simultaneously**: Maintaining more creates unsustainable operational burden
- **Design for evolvability from the start**: Avoid tight coupling between API shapes and internal domain models

---

## Pagination

### Why Pagination Matters

Returning all records in a single response is unworkable for large datasets:
- Response size can be gigabytes for millions of records
- Server memory exhaustion
- Client timeout
- Poor user experience

### Offset-Based Pagination

```
GET /products?offset=100&limit=25
```

The server skips the first `offset` records and returns the next `limit` records.

**Response:**
```json
{
  "data": [...],
  "pagination": {
    "offset": 100,
    "limit": 25,
    "total": 4500
  }
}
```

**Advantages:**
- Simple to implement with SQL `LIMIT`/`OFFSET`
- Allows random access to any page
- Easy to display total page count in UI

**Disadvantages:**
- **Page drift**: If records are inserted or deleted while paginating, pages shift. Record at offset 100 today may not be the same record tomorrow.
- **Performance degrades with large offsets**: `OFFSET 1000000` in SQL requires the database to scan and discard the first million rows
- Not suitable for real-time feeds where new content is constantly inserted

### Cursor-Based Pagination

```
GET /posts?cursor=eyJpZCI6MTIzfQ&limit=25
```

The cursor is an opaque, encoded pointer to a position in the result set (often a base64-encoded record ID or timestamp).

**Response:**
```json
{
  "data": [...],
  "pagination": {
    "next_cursor": "eyJpZCI6MTQ4fQ",
    "has_more": true
  }
}
```

**How it works internally:**
```sql
-- Cursor decodes to: last_seen_id = 123
SELECT * FROM posts WHERE id > 123 ORDER BY id ASC LIMIT 25
```

**Advantages:**
- **Stable pagination**: New inserts/deletes don't shift pages; the cursor holds a stable position
- **Constant performance**: Uses an index seek, not a full scan
- Scales to arbitrarily large datasets

**Disadvantages:**
- Cannot jump to an arbitrary page number (no "go to page 50")
- Total count not easily available
- Cursors are opaque — clients cannot construct them manually
- More complex implementation

**Best for**: Infinite scrolling feeds (Twitter, Instagram), paginating large tables, real-time data.

### Keyset Pagination

A specific type of cursor pagination where the cursor is the value of an indexed column (or composite of columns) rather than an encoded blob.

```
GET /orders?after_id=789&limit=25
```

```sql
SELECT * FROM orders WHERE id > 789 ORDER BY id ASC LIMIT 25
```

**Advantages over generic cursors:**
- Simple to understand and implement
- Index-friendly
- Clients can sometimes construct the key from known values

**Limitation**: Requires a stable, unique, monotonically ordered key. Works best with auto-increment IDs or UUIDs with timestamp prefix (ULID, UUIDv7).

### Choosing a Pagination Strategy

| Scenario | Recommended Strategy |
|---|---|
| Admin UI with page numbers | Offset-based (small datasets) |
| Infinite scroll feed | Cursor-based |
| Large dataset export | Keyset pagination |
| Search results | Offset (limited depth) or keyset |
| Real-time timeline | Cursor-based |

---

## Idempotency

### Definition

An operation is idempotent if performing it multiple times produces the same result as performing it once. The first call changes state; subsequent identical calls do not.

**HTTP Idempotency by verb:**
- GET, DELETE, PUT: Idempotent
- POST: Not idempotent (creates a new resource each call)
- PATCH: Depends on implementation

### Why Idempotency Matters

In distributed systems, network calls can fail after the server has processed the request but before the client receives the response. Without idempotency, a retry creates duplicate effects:
- Charging a customer twice
- Creating duplicate orders
- Sending duplicate emails

### Idempotency Keys

The standard pattern for making non-idempotent operations (POST) safe to retry.

**How it works:**
1. Client generates a unique idempotency key (UUID) for the operation
2. Client sends the key in a header: `Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000`
3. Server checks if a request with this key was already processed
4. If already processed, return the original response (without re-executing)
5. If new, execute the operation and store the result keyed by the idempotency key
6. The result is stored for a retention period (e.g., 24 hours)

**Storage approach:**
- Store `(idempotency_key, response_status, response_body, timestamp)` in Redis or a database table
- Use the idempotency key as the cache key

**Stripe's implementation** is the gold standard: all POST requests accept an `Idempotency-Key` header, and the platform guarantees that retrying with the same key is safe.

**Edge cases:**
- Same key, different request body: return 422 Unprocessable Entity (the key was already used with different params)
- Concurrent requests with same key: use distributed locking to serialize

### Safe Retry Behavior

With idempotency keys, clients can implement exponential backoff with retries safely:

```
Attempt 1: Request sent, timeout after 3s
Attempt 2 (after 2s): Retry with same Idempotency-Key
Attempt 3 (after 4s): Retry with same Idempotency-Key
```

The server processes the operation at most once and returns the same response to all retry attempts.

---

## Rate Limiting in APIs

### Why Rate Limiting

- **Abuse prevention**: Prevents a single client from overwhelming the service
- **Fair usage**: Ensures resources are shared equitably among clients
- **Cost management**: Prevents accidental or malicious cost spikes
- **DoS mitigation**: Limits damage from denial-of-service attacks

### 429 Too Many Requests

When a client exceeds its rate limit, the server responds with:
```
HTTP/1.1 429 Too Many Requests
Retry-After: 30
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1700000030
```

**Headers explained:**
- `Retry-After`: Seconds until the client can retry (or an HTTP-date)
- `X-RateLimit-Limit`: Total allowed requests in the window
- `X-RateLimit-Remaining`: Remaining requests in the current window
- `X-RateLimit-Reset`: Unix timestamp when the window resets

### Rate Limiting Granularity

- **Per API key**: Different clients get different limits based on their plan
- **Per user**: Limits by authenticated user ID
- **Per IP**: For unauthenticated endpoints
- **Per endpoint**: Write endpoints may have stricter limits than read endpoints
- **Per tier**: Free tier (100/hour), Pro tier (10,000/hour), Enterprise (unlimited)

---

## GraphQL vs REST vs gRPC

### REST

**Strengths:**
- Universal — every HTTP client can use it
- Human-readable
- Excellent caching with HTTP semantics
- Well-understood by all developers
- Easy to document (OpenAPI/Swagger)

**Weaknesses:**
- Over-fetching: responses include fields the client doesn't need
- Under-fetching: multiple round-trips needed for related data (N+1 problem)
- API versioning required for breaking changes
- No built-in schema validation on the wire

**Best for**: Public APIs, simple CRUD services, when simplicity and broad compatibility matter.

### GraphQL

**Strengths:**
- **No over-fetching**: Client specifies exactly which fields it needs
- **No under-fetching**: Client can fetch deeply nested data in a single request
- **Strongly typed schema**: GraphQL's SDL (Schema Definition Language) is the contract
- **Introspection**: Clients can query the schema itself to discover available operations
- **Excellent for frontend teams**: Frontend developers control exactly what data they fetch
- **Single endpoint**: All operations go through `/graphql`

**Weaknesses:**
- **Caching is harder**: POST requests to a single endpoint are not HTTP-cacheable by default (requires persisted queries or specialized CDN rules)
- **N+1 queries on the server**: Without DataLoader pattern, resolvers execute one query per field per entity
- **Complexity for simple cases**: Overkill for a simple CRUD API
- **Learning curve**: SDL, resolvers, mutations, subscriptions, DataLoader patterns
- **Rate limiting**: Harder to rate limit by operation cost; clients can craft expensive queries
- **Error handling**: All responses return 200 OK, even on error — error detection requires inspecting the response body

**Best for**: Client-driven APIs where multiple clients (mobile, web, third-party) have diverse data needs; BFF layers; APIs where network efficiency matters.

### gRPC

**Strengths:**
- **High performance**: Binary Protocol Buffers over HTTP/2 — 5-10x smaller payloads, faster serialization
- **Streaming**: Four communication patterns: unary, server-streaming, client-streaming, bidirectional
- **Strongly typed**: Proto definitions generate type-safe clients in multiple languages
- **Code generation**: Clients generated automatically — no manual HTTP client writing
- **Multiplexing**: Multiple RPCs over a single connection with HTTP/2

**Weaknesses:**
- **Not browser-native**: Requires gRPC-Web or a transcoding proxy for browser clients
- **Binary protocol**: Difficult to debug without specialized tooling (Postman, grpcurl)
- **Proto schema evolution**: Requires discipline (field numbering, backward compatibility rules)
- **Limited human readability**: Binary payloads not visible in plain-text logs

**Best for**: Internal service-to-service communication in microservices; high-throughput, low-latency requirements; streaming use cases; polyglot environments.

### Comparison Matrix

| Feature | REST | GraphQL | gRPC |
|---|---|---|---|
| Protocol | HTTP | HTTP | HTTP/2 |
| Payload Format | JSON | JSON | Protocol Buffers |
| Type Safety | OpenAPI (optional) | SDL (schema) | Proto (required) |
| Client Generation | Optional | Optional | Built-in |
| Caching | HTTP native | Requires workarounds | Application-level |
| Streaming | HTTP long-poll/SSE | Subscriptions (WebSocket) | Native streaming |
| Browser Support | Native | Native | Requires gRPC-Web |
| Performance | Moderate | Moderate | High |
| Learning Curve | Low | Medium | Medium |
| Best Use Case | Public APIs | Client-driven APIs | Internal services |

---

## Airbnb API Design Lessons

### Key Insights from Airbnb's Service Architecture

Airbnb's engineering blog describes hard-won lessons from scaling their service architecture:

**Strong Typing Prevents Production Incidents**: Early Airbnb services lacked clearly defined, strongly typed interfaces. Teams would represent a date as a string, bypassing automated type-checking. When contract-breaking changes were made, production incidents followed. The solution: extend IDL (Interface Definition Language) with strong custom types like `Date` and `DateTime` to prevent type coercion at the boundary.

**Service IDL as Contract**: Airbnb moved to Thrift-over-HTTP (keeping existing Dropwizard infrastructure) rather than rewriting everything with gRPC. The IDL file became the authoritative contract — API changes required updating the IDL, which was reviewed by both client and server teams before deployment.

**Code Generation Eliminates Toil**: Auto-generating RPC clients with built-in mTLS, retries, request context propagation, metrics, and circuit breakers meant teams didn't reinvent these for every new service. New Java services went from concept to production traffic in three weeks.

**Backward Compatibility as First-Class Concern**: Thoughtful schema design and code generation with API changes and backward compatibility in mind reduces the need for client coordination and big-bang version upgrades.

**API Design Lesson**: Invest in a schema-first approach early. The cost of retrofitting strong typing and contract validation onto an existing large API surface is enormous compared to doing it from the start.

---

## Key Takeaways

1. **REST's statelessness** is not just a design principle — it's what enables horizontal scaling. Servers can handle any request without shared session state.

2. **Resource naming**: Use nouns and plural collection names (`/orders`, not `/getOrders`). HTTP verbs provide the action semantics.

3. **URL path versioning** (e.g., `/v1/`) is the pragmatic choice for most APIs. Header versioning is technically purer but harder to discover and cache.

4. **Cursor-based pagination** is the correct choice for any large dataset or real-time feed. Offset pagination degrades with large offsets and suffers from page drift.

5. **Idempotency keys** are mandatory for any write operation that might be retried (payments, order creation). Implement them with a distributed cache keyed by the idempotency key.

6. **Always return `Retry-After` with 429 responses** — without it, clients will immediately retry, making the overload problem worse.

7. **GraphQL's main advantage** is eliminating over-fetching and under-fetching for client-driven data requirements. Its main liability is HTTP caching complexity.

8. **gRPC should be the default for internal service communication** in high-throughput systems — binary Protocol Buffers over HTTP/2 provide significant performance advantages.

9. **Airbnb's lesson**: Schema-first API design with strong typing and code generation dramatically reduces production incidents and developer toil.
