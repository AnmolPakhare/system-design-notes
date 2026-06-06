# Event-Driven Architecture: Patterns, Tradeoffs, and Real-World Application

Event-driven architecture (EDA) is a software design paradigm where components communicate by emitting, detecting, and reacting to events. Rather than direct service-to-service calls (RPC), services publish facts about what happened, and other services react independently. This document covers the four core EDA patterns identified by Martin Fowler, their tradeoffs, and how they combine in real systems.

Source insights: Martin Fowler's "What do you mean by 'Event-Driven'?" (martinfowler.com/articles/201701-event-driven.html)

---

## What Is an Event?

An **event** is a record of something that happened — a fact about the past. Events are:
- **Immutable**: Once emitted, an event does not change. The past cannot be altered.
- **Time-stamped**: Events carry when they occurred.
- **Named**: Events have a type that describes what happened (e.g., `OrderPlaced`, `PaymentFailed`).

Events are distinct from **commands** (imperatives that request an action, can be rejected) and **queries** (requests for data, no side effects).

### Why Event-Driven?

Benefits:
- **Decoupling**: Publishers don't know subscribers. New consumers can be added without modifying existing services.
- **Resilience**: Failure of one consumer doesn't affect others.
- **Scalability**: Each service scales independently.
- **Temporal decoupling**: Services don't need to be up simultaneously.
- **Audit trail**: Events provide a natural history of what happened.

Challenges:
- **Eventual consistency**: State may be temporarily inconsistent across services.
- **Complex debugging**: Request flow spans multiple services and events; tracing is harder.
- **Schema evolution**: Changing event schemas requires careful backward/forward compatibility management.
- **Mental model shift**: Thinking in events rather than procedures is harder for many engineers.

---

## Pattern 1: Event Notification

### How It Works

A service publishes an event when something of interest happens. Other services subscribe and react. The publisher does **not** know who is listening, does not wait for a response, and includes minimal data in the event.

```
Order Service                  Event Bus
  |---[OrderPlaced: id=123]--->|
                               |---> Inventory Service (reduces stock)
                               |---> Email Service (sends confirmation)
                               |---> Analytics Service (updates metrics)
```

### Characteristics

- **Fire and forget**: The publisher emits the event and continues. No synchronous response.
- **Minimal payload**: Event typically contains only enough information to identify what happened (e.g., the entity ID), not the full state.
- **Loose coupling**: Subscribers react autonomously. The publisher doesn't know or care what they do.
- **Downstream autonomy**: Each subscriber decides for itself what action to take.

### Example Events

```json
// Minimal event notification
{
  "eventType": "order.placed",
  "orderId": "order-123",
  "timestamp": "2024-01-15T10:30:00Z"
}
```

The email service, upon receiving this, calls back to Order Service to fetch order details — this is the notification pattern, not state transfer.

### Tradeoffs

**Pros**:
- Very low coupling between publisher and subscribers.
- Easy to add new subscribers without touching publisher.
- Natural extension points for new features.

**Cons**:
- **Invisible logic**: The business flow is scattered across many services. If you want to understand "what happens when an order is placed," you must trace through multiple services. There is no single place in the codebase to see the whole flow.
- **Temporal coupling via side effects**: Even though services are decoupled in code, they are implicitly coupled through expected side effects. If email service doesn't send an email, business people notice.
- **Debugging complexity**: Distributed tracing (Jaeger, Zipkin, AWS X-Ray) is essential.
- **Risk of "passive-aggressive commands"**: When publishers secretly expect specific reactions, notification events become implicit commands, eroding the decoupling benefit.

### When to Use

- Broadcasting state changes to many independent consumers.
- Triggering workflows without knowing who participates.
- Integration between bounded contexts where direct coupling would be harmful.
- Audit logging, analytics, monitoring.

---

## Pattern 2: Event-Carried State Transfer

### How It Works

Events carry enough state that subscribers can update their own local copy of the data without needing to call back to the source service.

```json
// Fat event — contains full entity state
{
  "eventType": "customer.updated",
  "customerId": "cust-456",
  "timestamp": "2024-01-15T10:30:00Z",
  "data": {
    "name": "Jane Smith",
    "email": "jane@example.com",
    "tier": "PREMIUM",
    "address": {
      "street": "123 Main St",
      "city": "San Francisco"
    }
  }
}
```

### Characteristics

- **Fat events**: Events contain the full or partial state of the entity, not just an ID.
- **Local replicas**: Each interested service maintains a local copy of the data it needs.
- **Reduced chattiness**: Consumers don't need to query the source service to react. This eliminates synchronous dependency at runtime.
- **Self-contained events**: The event has everything needed to process it.

### Example: Reducing Chattiness

Without ECST (event notification only):
```
Order ships →
  Shipping Service emits: { eventType: "order.shipped", orderId: "123" }
  Email Service receives event
  Email Service calls: GET /customers/{customerId} → Customer Service  ← extra call!
  Email Service calls: GET /orders/{orderId} → Order Service           ← extra call!
  Email Service composes and sends email
```

With ECST:
```
Order ships →
  Shipping Service emits: { eventType: "order.shipped", orderId: "123",
                             customerEmail: "jane@example.com",
                             customerName: "Jane Smith",
                             items: [...], shippingAddress: {...} }
  Email Service receives event — has everything it needs, no extra calls
```

### Data Replication and Local Caching

Consumers maintain local datastores (e.g., replicated customer table) populated via events:
- Order Service has its own denormalized copy of customer data it cares about.
- When Customer Service emits a `CustomerUpdated` event, Order Service updates its local copy.
- At query time, Order Service reads from its own database — no cross-service synchronous call.

This is common in microservices: each service is the authoritative source for its own data and maintains a denormalized replica of data owned by other services.

### Tradeoffs

**Pros**:
- **Resilience**: Consuming service works even if the source service is down, because it has a local copy.
- **Lower latency**: No synchronous lookup required.
- **Reduced coupling at runtime**: No dependency on source service availability during request processing.
- **Scalability**: Each service handles its own data volume.

**Cons**:
- **Data duplication**: Multiple services store copies of the same data.
- **Eventual consistency**: Local replicas lag behind the source. A consumer may read stale data.
- **Schema coupling**: Event schema is shared contract. Changes to what state is included require coordination.
- **Storage cost**: Each service stores more data than strictly necessary.
- **Synchronization complexity**: Must ensure all consumers correctly apply all updates in order.

### When to Use

- Consumer needs to look up related entity data frequently during request processing.
- Source service has availability or latency issues.
- Reducing cross-service API calls is a scalability goal.
- Data doesn't change frequently (low event volume).

---

## Pattern 3: Event Sourcing

### How It Works

Instead of storing the **current state** of an entity (a row in a database), event sourcing stores the **sequence of events** that led to that state. The current state is derived by replaying the events from the beginning (or from a snapshot).

```
Traditional: customers table = { id: 123, name: "Jane", tier: "GOLD" }

Event Sourced:
  CustomerRegistered { id: 123, name: "Jane", email: "jane@example.com" }
  CustomerTierUpgraded { id: 123, oldTier: "SILVER", newTier: "GOLD" }
  CustomerEmailChanged { id: 123, newEmail: "jane.smith@example.com" }
  ... (current state is replayed from these events)
```

### Core Concepts

**Event Store (Append-Only Log)**: The primary persistence mechanism. New events are appended; nothing is ever updated or deleted. This is the **single source of truth**.

**Replay**: Reconstruct the state of any entity by replaying its events from the beginning. Enables:
- Reconstructing state at any point in time (time travel).
- Rebuilding read models after bugs are fixed.
- Auditing — full history is always available.

**Projections (Read Models)**: Derived views computed by processing events. Projections are disposable — they can be deleted and rebuilt by replaying events. Different projections can present the same event stream in different ways.

```
Event Stream: [OrderPlaced, ItemAdded, PaymentProcessed, OrderShipped]
                    ↓
Projection A: Current Order Status Table (for order status queries)
Projection B: Revenue Dashboard (for analytics)
Projection C: Customer Purchase History (for recommendations)
```

**Snapshots**: Periodically capture the state at a point in time to avoid replaying from the beginning for long-lived entities.
- Store snapshot at event offset N.
- To get current state: load snapshot + replay events after N.
- Tradeoff: Storage overhead vs replay performance.

**Commands vs Events in ES**:
- A **command** is a request to do something (`PlaceOrder`). It can be rejected.
- An **event** is a fact that something happened (`OrderPlaced`). It cannot be rejected (it already happened).
- Commands are validated, executed, and if successful, produce one or more events.

### CQRS Pairing with Event Sourcing

Event sourcing naturally pairs with CQRS (see next section). The event store serves as the **command model**, and projections serve as the **query model**.

### Tradeoffs

**Pros**:
- **Full audit trail**: Every state change is recorded. Perfect for financial systems, compliance, debugging.
- **Time travel**: Query the state of any entity at any point in time.
- **Rebuild projections**: Fix bugs in projections by replaying events.
- **Decoupled read models**: Multiple different views of the same data, independently optimized.
- **Integration**: Events can feed other systems (via Kafka) for free.

**Cons**:
- **Complexity**: Significantly more complex than CRUD. Event schema evolution is hard.
- **Replay time**: For entities with thousands of events, replay is slow without snapshots.
- **External system side effects**: Replaying events must not re-trigger side effects (e.g., sending emails). Projections must be idempotent.
- **Schema evolution**: Renaming or changing event types requires migration strategies (upcasting).
- **Eventual consistency by default**: Projections lag behind the event store.
- **Querying is indirect**: You cannot query "all customers in California" directly from the event store; you need a projection for that.
- **Learning curve**: Significant mental model shift for teams used to CRUD.

### When to Use Event Sourcing

Use it when:
- Full audit trail is a business requirement (finance, healthcare, legal).
- You need to rebuild or create new read models from historical data.
- Complex domain with many state transitions (domain-driven design aggregate roots).
- Debugging requires knowing exactly what happened and when.

Avoid it when:
- Simple CRUD applications (overkill).
- Team is not familiar with the pattern (high risk of incorrect implementation).
- Regulatory requirements prevent storing certain data forever.

### Frameworks for Event Sourcing

- **Axon Framework** (Java): Full event sourcing + CQRS framework.
- **EventStoreDB**: Purpose-built database for event sourcing.
- **Kafka** (with compact topics): Can serve as an event store with log compaction.
- **Apache Kafka + Kafka Streams**: Build projections as stream processing jobs.

---

## Pattern 4: CQRS (Command Query Responsibility Segregation)

### What Is CQRS?

CQRS separates the **write model** (commands) from the **read model** (queries) into distinct code paths, often distinct datastores.

Traditional CRUD:
```
API → Service → Single Database (read and write)
```

CQRS:
```
Write path: API → Command Handler → Write Store (normalized, consistent)
                                          ↓
                                    Events published
                                          ↓
Read path: API → Query Handler  ← Read Store (denormalized, optimized for queries)
```

### Command Model

The command model (write side):
- Handles business logic, validation, invariant enforcement.
- Strongly consistent — reads its own writes.
- Often normalized (RDBMS, aggregate-per-table).
- Optimized for write throughput and consistency.
- Typically owned by domain aggregates (in DDD).

### Query Model

The query model (read side):
- Handles data retrieval, reporting, search.
- Can be **eventually consistent** (lags behind write side by milliseconds to seconds).
- Heavily denormalized — data is pre-joined and structured for common query patterns.
- Can be different technology: write = PostgreSQL, read = Elasticsearch, Redis, Cassandra.
- Multiple read models for different access patterns (e.g., one for mobile, one for web, one for reporting).

### Eventual Consistency

After a command is processed:
1. Write store is updated.
2. An event is published.
3. A read model projector consumes the event and updates the read store.

There is a window (typically milliseconds) where the write store is ahead of the read store. This is **eventual consistency**. The system will converge.

Implications:
- A user who just submitted a form may not immediately see their change reflected (they read from the read model which hasn't caught up).
- Mitigation: Return the updated state from the command handler directly (write-through), or use a "read your own writes" mechanism.

### Read Replicas as Simple CQRS

Even without full CQRS, database read replicas are a form of the pattern:
- Writes go to primary.
- Reads go to replicas.
- Replicas lag behind primary (replication lag).
- Different read replicas can have different indexes for different query patterns.

### Tradeoffs

**Pros**:
- **Independent scaling**: Read and write sides scale separately. If read traffic is 10x write traffic, scale only the read side.
- **Optimized per use case**: Write model focuses on consistency; read model focuses on query performance.
- **Technology flexibility**: Best tool for each job (e.g., Elasticsearch for full-text search as a read model).
- **Simplified complex domains**: Separates the concern of "what is valid" (write) from "what do users see" (read).

**Cons**:
- **Complexity**: Two models to maintain, synchronization logic, potential for bugs in projection code.
- **Eventual consistency challenges**: Users expect to see their changes immediately; eventual consistency can feel like a bug.
- **Overhead**: Many systems don't need it. Fowler notes CQRS is frequently misapplied to systems that don't benefit from it.
- **Data duplication**: Read model stores are additional storage costs.

### When to Use CQRS

Use it when:
- Read and write loads are dramatically different (e.g., social media: millions of reads, few writes).
- Different consumers need radically different views of the same data.
- Paired with event sourcing (natural fit).
- Complex domain where read and write concerns would otherwise clutter each other.

Avoid it when:
- CRUD domain with similar read/write characteristics.
- Small team that will struggle with the additional complexity.
- Simple applications — adds overhead without benefit.

---

## Martin Fowler's Warnings

Fowler emphasizes that these four patterns are often conflated. Systems labeled "event-driven" may use one, some, or all of these patterns. Key warnings:

1. **Event notification makes logical flows invisible**: The flow "order placed → confirm email → reduce inventory → charge payment" is now split across four services. No single place in code shows this flow. This is a significant maintenance burden.

2. **Event-driven is not always better**: Some teams adopt EDA for the wrong reasons (hype, cargo cult). For simple domains, synchronous REST is easier to reason about.

3. **CQRS is often misapplied**: Fowler explicitly notes colleagues see it applied to systems that don't need it, adding complexity for no benefit.

4. **Don't conflate the patterns**: Each pattern solves different problems. Mixing them without understanding which you're applying leads to confusion.

5. **Distributed tracing is mandatory**: In production EDA systems, you must have request tracing (correlation IDs, distributed trace IDs) to follow a logical flow across events and services.

---

## Combining the Patterns: A Real-World Example

Consider an e-commerce system:

**Order Placement Flow**:
1. `PlaceOrder` command received by Order Service.
2. Order Service validates, creates order in its RDBMS (write model) — **CQRS write side**.
3. Order Service publishes `OrderPlaced` event with full order details — **Event-Carried State Transfer** (fat event with customer name, items, prices).
4. `OrderPlaced` event is appended to the order's event stream in EventStoreDB — **Event Sourcing**.
5. Event fans out via Kafka:
   - Email Service subscribes — **Event Notification** (sends confirmation email).
   - Inventory Service subscribes — uses state from fat event to reduce stock — **ECST**.
   - Order Query Projector subscribes — updates order-status read model — **CQRS read side**.
   - Analytics Service subscribes — updates revenue dashboard projection.

This single flow uses all four patterns. The key is intentionality: knowing which pattern is being applied and why.

---

## Key Takeaways

1. **Event notification provides maximum decoupling but minimal context** — subscribers must call back to get state, but are completely free from publisher changes.

2. **Event-carried state transfer trades data duplication for resilience** — consumers work independently and don't need the source service to be available.

3. **Event sourcing provides the ultimate audit trail** — but significantly increases complexity. Use only when audit history or replay are genuine requirements.

4. **CQRS enables independent optimization of reads and writes** — valuable for systems with very different read/write profiles or complex query requirements.

5. **These four patterns are not mutually exclusive** — mature systems often use all four in combination, applied deliberately at different points.

6. **Eventual consistency is the default in EDA** — design systems to tolerate and expose eventual consistency gracefully.

7. **Invisible flow is EDA's biggest maintenance risk** — invest in distributed tracing, documentation, and event catalog tooling (e.g., AsyncAPI, Confluent Schema Registry).

8. **Martin Fowler's caution: don't apply patterns without understanding the problem** — CQRS and event sourcing are advanced patterns that add real complexity. Simple systems should use simple approaches.

9. **Projections are disposable and rebuilable** — in event sourcing, a buggy projection can be fixed and rebuilt from the event log. This is a powerful operational advantage.

10. **Schema evolution is EDA's most underestimated challenge** — invest in schema registries, versioning strategies, and backward/forward compatibility from day one.
