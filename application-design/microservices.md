# Microservices Architecture: Patterns, Principles, and Pitfalls

Comprehensive reference notes on microservices architecture, from the monolith-vs-microservices decision through advanced patterns like Uber's Domain-Oriented Microservice Architecture (DOMA). These notes emphasize practical tradeoffs essential for system design interviews.

---

## Monolith vs. Microservices

### What Is a Monolith?

A monolithic application is one where all components — UI, business logic, and data access — are packaged and deployed as a single unit. There are several types:

**Modular Monolith**: Internally organized into modules with well-defined boundaries, but deployed as a single artifact. This is often the best starting point.

**Big Ball of Mud**: No internal structure — the worst-case monolith where everything depends on everything else.

**Distributed Monolith**: Worst of both worlds — multiple services that are tightly coupled (shared databases, synchronous call chains). This is the anti-pattern to avoid.

### Monolith Advantages

- **Simple to develop initially**: Single codebase, single deployment, straightforward local development
- **Easy to test end-to-end**: No distributed tracing, no network partitions between components
- **No distributed systems complexity**: ACID transactions across the entire domain, no eventual consistency
- **Simpler operations**: One service to monitor, one set of logs, one deployment pipeline
- **Low latency for inter-module calls**: In-process method calls are orders of magnitude faster than network calls
- **Easy cross-cutting concerns**: Authentication, logging, and caching are applied uniformly

### Monolith Disadvantages

- **Deployment coupling**: Changing one module requires deploying the entire application
- **Scaling inflexibility**: Must scale the entire application even if only one module needs more resources
- **Technology lock-in**: Difficult to introduce new languages or frameworks for specific modules
- **Growing blast radius**: A bug in one module can crash the entire application
- **Slow build and test cycles**: As the codebase grows, CI/CD pipelines become slow
- **Organizational friction**: Large teams stepping on each other's code

### Microservices Advantages

- **Independent deployment**: Each service can be deployed without affecting others
- **Independent scaling**: Scale only the services under load
- **Technology heterogeneity**: Different services can use the best technology for their domain
- **Fault isolation**: A failure in one service doesn't necessarily cascade
- **Organizational alignment**: Small autonomous teams own end-to-end service responsibility (Conway's Law)
- **Focused codebase**: Each service is small enough to understand fully

### Microservices Disadvantages

- **Distributed systems complexity**: Network partitions, latency, partial failures
- **Data consistency challenges**: No ACID transactions across services; eventual consistency required
- **Operational overhead**: Service discovery, load balancing, distributed tracing, multiple deployment pipelines
- **Latency**: Network calls between services add latency that in-process calls don't have
- **Testing complexity**: Integration testing across services is harder
- **Debugging difficulty**: A single request may traverse 10 services; correlating logs requires distributed tracing

### When to Choose Each

**Start with a monolith when:**
- Team is small (fewer than 10 engineers)
- Domain is not yet fully understood
- MVP / early-stage product
- Time-to-market is critical
- You're unsure where the natural service boundaries are

**Migrate to microservices when:**
- Deployment bottlenecks: one team's releases are blocked by another's
- Scaling needs diverge: checkout needs 10x compute during Black Friday, catalog does not
- Different reliability requirements: payment service needs 99.99% SLA; recommendations can tolerate 99%
- Technology choices diverge: ML team needs Python, core team uses Java
- Team size warrants it: "Two-pizza teams" owning independent services

### Strangler Fig Pattern

The Strangler Fig is the standard approach for migrating from a monolith to microservices without a risky "big bang" rewrite.

**Named after** the strangler fig tree, which grows around an existing tree and gradually replaces it.

**Process:**
1. Identify a bounded context within the monolith to extract first (ideally the one with the most independent scaling needs)
2. Stand up the new microservice alongside the monolith
3. Route traffic for that bounded context to the new service (using an API gateway or feature flags)
4. Once traffic is fully migrated and stable, remove the corresponding code from the monolith
5. Repeat for the next bounded context

**Why it works:**
- Zero-downtime migration
- Rollback is possible at each step
- Incremental risk management
- Old and new code run in parallel for validation

**Challenges:**
- Data migration: the new service needs its own database, but during migration the data may still live in the monolith's DB
- Dual writes: updates must go to both the monolith DB and the new service's DB during transition
- Requires an anti-corruption layer to translate between monolith domain model and new service's model

---

## Microservice Patterns

### Service Registry and Service Discovery

**Problem**: In a dynamic cloud environment, service instances start and stop frequently. Clients cannot hardcode IP addresses.

**Solution: Service Registry** (e.g., Consul, Eureka, etcd)
- Services register themselves on startup with their host, port, and health check endpoint
- Services deregister on shutdown
- Registry maintains a live list of healthy instances

**Client-Side Discovery**: The client queries the registry and selects an instance using a load-balancing algorithm (round-robin, least connections).

**Server-Side Discovery**: The client sends requests to a load balancer (e.g., AWS ALB), which queries the registry and forwards to a healthy instance.

### API Gateway

The API Gateway is the single entry point for all client requests. It handles:
- **Routing**: Directing requests to the appropriate downstream service
- **Authentication and Authorization**: Validating JWT tokens before forwarding
- **Rate Limiting**: Enforcing per-client or per-endpoint quotas
- **SSL Termination**: Handling TLS at the edge
- **Request Aggregation**: Combining responses from multiple services into a single response (Backend for Frontend pattern)
- **Protocol Translation**: Translating REST to gRPC for internal services
- **Caching**: Serving cached responses for idempotent queries

Popular implementations: Kong, AWS API Gateway, NGINX, Envoy, Traefik.

**BFF Pattern (Backend for Frontend)**: A specialized API gateway variant where each client type (mobile, web, third-party) gets its own gateway that returns data optimized for that client's needs.

### Circuit Breaker Pattern

**Problem**: When a downstream service is slow or unavailable, callers pile up blocked threads, eventually exhausting thread pools and cascading the failure.

**Circuit Breaker States** (from Martin Fowler's seminal description):

**Closed State (Normal)**:
- Requests pass through to the downstream service
- The breaker counts failures within a time window
- If failures exceed a threshold, transition to Open

**Open State (Failure)**:
- All requests immediately fail without attempting the downstream call
- Fails fast — callers get an error immediately, not after a timeout
- Prevents resource exhaustion in the caller
- After a configured timeout (reset timeout), transition to Half-Open

**Half-Open State (Recovery Testing)**:
- A limited number of trial requests are sent to the downstream service
- If the trial requests succeed, transition back to Closed
- If they fail, transition back to Open and reset the timeout

**Key Configuration Parameters:**
- Failure threshold (e.g., 5 failures in 10 seconds)
- Reset timeout (e.g., 30 seconds before trying Half-Open)
- Success threshold in Half-Open before closing (e.g., 2 consecutive successes)
- Invocation timeout (treat slow responses as failures)

**Implementation in Java** (Netflix Hystrix, Resilience4j):
```java
CircuitBreaker cb = CircuitBreaker.ofDefaults("paymentService");
Supplier<PaymentResponse> decorated = CircuitBreaker.decorateSupplier(cb, paymentClient::charge);
// If circuit is open, this throws CallNotPermittedException
```

**Monitoring**: Circuit breaker state transitions must generate alerts — an Open circuit is a production incident indicator.

### Bulkhead Pattern

**Named after** ship compartments (bulkheads) that prevent flooding in one section from sinking the ship.

**Problem**: A slow or misbehaving downstream service consumes all available thread pool resources, starving other operations.

**Solution**: Allocate separate thread pools (bulkheads) for different downstream services.
- Payment service calls use pool of 20 threads
- Inventory service calls use pool of 10 threads
- Recommendation service calls use pool of 5 threads

Even if recommendations are slow and exhaust their 5 threads, payments still have their own 20 threads available.

**Semaphore Bulkhead**: Limit concurrent calls by count rather than thread pools (lower overhead, but doesn't isolate CPU usage).

### Sidecar Pattern

The Sidecar pattern deploys a helper container alongside each service container in the same pod/host, providing cross-cutting functionality without modifying the service.

**Common Sidecar responsibilities:**
- **Service mesh proxy** (Envoy, Linkerd): handles mTLS, circuit breaking, retries, distributed tracing
- **Log shipping**: aggregates logs and forwards to Elasticsearch or Splunk
- **Secret rotation**: handles refreshing credentials from Vault
- **Health monitoring**: exposes metrics to Prometheus

**Why not a library?** Libraries couple the service to a specific implementation. A sidecar is language-agnostic — a Python service and a Go service can both use the same Envoy sidecar.

Service meshes (Istio, Linkerd) are built on the sidecar pattern — every service gets a proxy sidecar that handles all network communication.

---

## Uber's Domain-Oriented Microservice Architecture (DOMA)

### Background

Uber grew to thousands of microservices, creating a situation where:
- Teams didn't know which services they depended on
- Dependencies were tangled, with low-level services calling high-level services
- No clear ownership or organizational alignment
- Deployment and debugging became extremely difficult

DOMA was Uber's response — a structured approach to organizing microservices around domains with clear ownership and dependency rules.

### Core Principle: Domain Orientation

Group microservices not by technical function but by **business domain**. A domain is a bounded area of business functionality with clear ownership by a single team.

### The Four Layers of DOMA

**Layer 1 — Infrastructure Layer**
- Foundational services: storage, compute, networking, observability
- Examples: database-as-a-service, message broker, distributed tracing
- Dependencies: can only depend on external services and infrastructure
- Cannot depend on any business services

**Layer 2 — Domain Layer (Business Entities)**
- Owns the core business entities and their lifecycle
- Examples: Driver Domain (driver profile, status, earnings), Trip Domain (trip lifecycle, fare calculation)
- Each domain has a well-defined API (the "domain gateway")
- Other services must go through the domain gateway, never directly to internal services
- Dependencies: can depend on Infrastructure Layer only

**Layer 3 — Product Layer**
- Composes multiple domain APIs to create product features
- Examples: Surge Pricing Product (composes Supply Domain + Demand Domain + Pricing Rules)
- No business logic — purely orchestration of domain APIs
- Dependencies: can depend on Domain Layer and Infrastructure Layer

**Layer 4 — Presentation Layer**
- Client-facing services: mobile API, web API, third-party API
- Thin layer — translates product-layer responses to client-specific formats
- Implements BFF (Backend for Frontend) patterns
- Dependencies: can depend on Product Layer, Domain Layer, and Infrastructure Layer

### Dependency Inversion in DOMA

DOMA enforces strict **no upward dependencies**:
- Domain services cannot call Product or Presentation services
- Infrastructure cannot call business services
- This prevents tangled call graphs and cyclic dependencies

When a domain service needs to notify an upper-layer service, it publishes a domain event. The upper-layer service subscribes to the event — the domain service never directly calls up the stack.

**This is the key insight**: events flow upward; direct calls flow downward.

### Domain Gateway Pattern

Each domain exposes a single, stable API gateway:
- External services call the domain gateway, never individual internal services
- The gateway routes to appropriate internal services
- Internal refactoring doesn't break external callers
- Enables domain teams to evolve internal architecture independently

### DOMA Benefits

- **Reduced cognitive overhead**: Engineers know which layer their service belongs to and what it can depend on
- **Clear ownership**: Domains are owned by specific teams with full stack responsibility
- **Blast radius reduction**: A failure in a domain's internal services doesn't directly expose chaos to the wider system
- **Faster onboarding**: New engineers understand the dependency rules quickly
- **Better platform evolution**: Infrastructure can be upgraded without cascading changes through business services

---

## Nanoservices Antipattern

### Definition

Nanoservices are services that are too fine-grained — each service does so little that the overhead of deploying, operating, and communicating with it exceeds its value.

### Why It Happens

- Misapplication of single-responsibility principle at too granular a level
- "One function = one service" thinking
- Cargo-culting microservices best practices without understanding the tradeoffs

### Problems with Nanoservices

**Network Overhead**: What was an in-process function call (nanoseconds) becomes a network round-trip (1-10ms). A request that chains 20 nanoservices adds 20-200ms of pure latency.

**Operational Complexity**: Each nanoservice needs:
- Its own deployment pipeline
- Its own Kubernetes deployment/service
- Its own monitoring and alerting
- Its own log aggregation
- Health check endpoints
- Service discovery registration

**Transaction Management**: ACID transactions across dozens of nanoservices require distributed sagas — enormous complexity for no business benefit.

**Deployment Coupling Paradox**: If two nanoservices always deploy together, they should be one service. The independence microservices promise is lost.

### Right-Sizing Services

A service is right-sized when:
- A single small team (2-8 engineers) can own it completely
- It has a coherent business purpose (aligns with a bounded context)
- It has an independent deployment and scaling lifecycle
- It has a stable API surface

Rule of thumb: If you can't explain the service's purpose in one sentence without mentioning another service, it's probably too small.

---

## Service Communication

### Synchronous Communication: REST

**When to use:**
- Client needs an immediate response to continue
- Simple request-response workflows
- Public APIs where simplicity matters

**REST Characteristics:**
- HTTP/1.1 or HTTP/2
- JSON or XML payloads
- Stateless — every request contains all necessary context
- Easy to debug (human-readable JSON, standard HTTP status codes)

**REST Disadvantages:**
- Blocking: thread is held while waiting for response
- Tight availability coupling: if downstream is down, caller fails
- JSON parsing overhead
- No built-in schema validation (unless OpenAPI spec is enforced)

### Synchronous Communication: gRPC

**When to use:**
- High-throughput internal service-to-service communication
- Streaming requirements (server-streaming, client-streaming, bidirectional)
- Polyglot environments where consistent client generation matters

**gRPC Characteristics:**
- HTTP/2 — multiplexing, header compression, persistent connections
- Protocol Buffers — binary serialization (5-10x smaller than JSON, faster encoding/decoding)
- Strongly typed contracts via `.proto` files
- Auto-generated clients in multiple languages

**gRPC Disadvantages:**
- Binary protocol — harder to debug without tooling
- Proto schema evolution requires care (backward compatibility rules)
- Not directly browser-compatible (requires gRPC-Web or transcoding)

### Asynchronous Communication: Message Queues and Event Streaming

**When to use:**
- Caller doesn't need an immediate response
- Work can be processed later (batch jobs, notifications, analytics)
- Need to decouple service availability
- Fan-out: one event triggers multiple downstream processes

**Message Queues** (RabbitMQ, Amazon SQS):
- Point-to-point or publish-subscribe
- Messages are delivered once and consumed
- Good for task distribution (order processing, email sending)

**Event Streaming** (Apache Kafka):
- Append-only log of events
- Multiple consumers can read the same events independently
- Events are retained for a configurable period (hours to forever)
- Enables event sourcing, CQRS read model projection, audit trails
- Replay capability: rebuild read models from scratch

**Async Disadvantages:**
- Eventual consistency — caller can't immediately verify the outcome
- Dead letter queues needed for failed messages
- Message ordering guarantees require careful partitioning
- Debugging distributed workflows requires correlation IDs

### Choosing Communication Style

| Scenario | Recommendation |
|---|---|
| User-facing API call | REST or gRPC |
| Inter-service, time-sensitive | gRPC |
| Inter-service, fire-and-forget | Async message queue |
| Domain events propagation | Kafka/event streaming |
| Batch processing | Async queue |
| Real-time streaming data | Kafka |

---

## Key Takeaways

1. **Start with a monolith** unless you have a clear reason not to. Most successful microservice architectures evolved from monoliths once team size and domain complexity warranted the operational overhead.

2. **Strangler Fig** is the safest migration path from monolith to microservices — incremental, reversible, and allows parallel validation.

3. **Circuit Breaker** is non-negotiable in microservices — without it, a slow downstream service will cascade failures through your entire system via thread pool exhaustion.

4. **DOMA's key insight** is that dependency direction must be strictly enforced: domain services publish events upward rather than calling up the stack. This prevents the tangled dependency graphs that plagued Uber at thousands of services.

5. **Nanoservices** are as harmful as a monolith — optimize service size around team ownership boundaries (bounded contexts) and independent deployment lifecycles.

6. **Service mesh** (Istio, Linkerd) externalizes cross-cutting concerns (circuit breaking, retries, mTLS, tracing) to sidecar proxies, keeping services focused on business logic.

7. **Async communication** should be the default for inter-service communication when immediate response is not required — it decouples service availability and enables resilience.
