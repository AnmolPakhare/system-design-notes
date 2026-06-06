# Software Architectures: Hexagonal, Clean, CQRS, and Domain-Driven Design

A deep-dive reference for system design interviews covering the most influential architectural patterns used in modern software engineering. These patterns address the core challenge of building systems that are maintainable, testable, and resilient to change over time.

---

## Hexagonal Architecture (Ports & Adapters)

### Overview

Hexagonal Architecture, coined by Alistair Cockburn in 2005, organizes an application around its core domain logic, shielding it from external dependencies like databases, messaging systems, UI frameworks, and third-party APIs. The metaphor of a hexagon emphasizes that any side of the application can connect to the outside world through a well-defined interface.

The central idea: **the application should not care how it is driven or what it drives.** The domain logic should be completely unaware of whether it is being invoked by a REST API, a CLI, a test harness, or a message queue consumer.

### Ports & Adapters Explained

**Ports** are interfaces that define how the application communicates with the outside world. There are two types:
- **Inbound/Driving Ports** (left side): Interfaces that the application exposes so external actors (HTTP controllers, CLI commands, event listeners) can drive the core logic.
- **Outbound/Driven Ports** (right side): Interfaces that the application uses to communicate with external systems (database repositories, email services, external APIs).

**Adapters** are implementations of these ports. They translate between the external world's format and the internal domain's format.

```
[HTTP Controller] → [Inbound Adapter] → [Inbound Port] → [Application Core] → [Outbound Port] → [Outbound Adapter] → [Database]
[Test Harness]   → [Inbound Adapter] → [Inbound Port] → [Application Core] → [Outbound Port] → [Outbound Adapter] → [In-Memory DB]
```

### Domain Isolation

The application core (the hexagon) contains:
- **Domain Entities**: Business objects with identity and lifecycle
- **Domain Services**: Business logic that doesn't naturally fit into a single entity
- **Application Services / Use Cases**: Orchestrate domain objects to fulfill user intentions
- **Domain Events**: Signals emitted when something meaningful happens in the domain

What the core does NOT contain:
- SQL queries or ORM annotations
- HTTP request/response handling
- JSON serialization
- Framework-specific annotations (e.g., Spring's `@Autowired` inside domain classes)

### Netflix Use Case: Cloud Migration

Netflix publicly described using Hexagonal Architecture principles when migrating from a monolithic on-premise DVD rental system to a cloud-native streaming platform. The key challenge was that their business logic was deeply entangled with infrastructure concerns — database calls, caching logic, and HTTP client code were mixed directly into their service layer.

By introducing ports (interfaces) at the boundary of their domain, Netflix teams could:
1. **Swap infrastructure adapters** without modifying domain logic — replacing Oracle with Cassandra required only a new repository adapter
2. **Test domain logic independently** using in-memory adapters, drastically reducing test execution time
3. **Introduce new delivery mechanisms** (streaming protocol adapters) without touching core business rules around licensing, content delivery, and user entitlements
4. **Enable parallel development** where platform teams owned adapters and product teams owned domain logic

The architecture proved invaluable during cloud migration because each microservice had a clear boundary — you could replace the "driven" side (the database adapter) while the domain logic remained stable.

### How It Works: Step-by-Step

1. An HTTP request arrives at the REST controller (Inbound Adapter)
2. The controller translates the HTTP request to a domain command/DTO and calls the Inbound Port interface
3. The Application Service (implementing the Inbound Port) executes domain logic
4. When persistence is needed, the Application Service calls the Outbound Repository Port
5. The JPA/SQL Adapter (implementing the Repository Port) translates the domain entity to a database record
6. Results flow back through the same chain in reverse

### Benefits

- **Testability**: Domain logic can be tested without spinning up databases or web servers
- **Technology agility**: Swap databases, messaging systems, or APIs by changing only adapters
- **Parallel team development**: Teams can work on adapters independently using mocked ports
- **Framework independence**: Domain logic does not depend on Spring, Hibernate, or any specific technology
- **Deferred infrastructure decisions**: Architecture allows starting with in-memory adapters and adding real infrastructure later

### Tradeoffs and Challenges

| Concern | Detail |
|---|---|
| Boilerplate | More interfaces and classes than a simple layered architecture |
| Learning curve | Teams unfamiliar with the pattern may create adapters that embed business logic |
| Over-engineering risk | Small applications don't benefit; adds complexity without return |
| Mapping overhead | Domain objects must be mapped to/from external DTOs at every adapter boundary |
| Indirection | Debugging requires understanding the port/adapter chain |

### Implementation Tips

- Name ports after their intent, not their technology: `UserRepository` not `JpaUserRepository`
- Keep adapters thin — no business logic, only translation
- Use dependency injection to wire adapters to ports at startup
- Separate inbound and outbound adapter packages clearly

---

## Clean Architecture

### Overview

Clean Architecture, introduced by Robert C. Martin ("Uncle Bob") in his 2012 blog post and later in the book of the same name, organizes software into concentric circles where dependencies point inward. The outermost circles contain frameworks and drivers; the innermost circles contain enterprise business rules.

The fundamental rule is called the **Dependency Rule**: source code dependencies must point only inward, toward higher-level policies. Nothing in an inner circle can know about something in an outer circle.

### The Dependency Rule

```
[Frameworks & Drivers] → [Interface Adapters] → [Application Business Rules] → [Enterprise Business Rules]
         ↑ outer                                                                       ↑ inner
```

- Inner circles define interfaces; outer circles implement them
- Data passed across boundaries must be simple data structures (DTOs), not framework objects
- Database entities are NOT domain entities — they are outer-layer concerns

### The Four Layers

**Layer 1 — Entities (Enterprise Business Rules)**
- Core business objects: `Order`, `Customer`, `Payment`
- Contain critical business rules that would exist even without software
- Must not depend on anything — no frameworks, no databases, no HTTP
- Example: An `Order` entity that enforces the rule "an order must have at least one line item"
- Changes to outer layers must never force changes to entities

**Layer 2 — Use Cases (Application Business Rules)**
- Orchestrate entities to fulfill application-specific workflows
- Example: `PlaceOrderUseCase`, `ProcessPaymentUseCase`, `GenerateInvoiceUseCase`
- Define input/output port interfaces (boundaries)
- Do NOT depend on databases or web frameworks
- Can depend on entities

**Layer 3 — Interface Adapters**
- Controllers, Presenters, Gateways
- Convert data from/to the format most convenient for use cases and entities
- REST controllers translate HTTP requests to use case input DTOs
- Repository implementations translate domain objects to database records
- This layer knows about the web framework but only at its boundary

**Layer 4 — Frameworks & Drivers**
- Spring Boot, Hibernate, React, MySQL, Redis, Kafka
- The outermost layer — where all the low-level details live
- Changes here should not ripple inward

### Testability

Clean Architecture's primary benefit beyond maintainability is testability:

- **Entities**: Pure unit tests with zero dependencies, microsecond execution
- **Use Cases**: Unit tests with mocked repository interfaces, no database needed
- **Interface Adapters**: Integration tests that may involve a real framework
- **Frameworks & Drivers**: End-to-end/acceptance tests that are few in number

Test pyramid becomes much more favorable: thousands of unit tests, hundreds of integration tests, dozens of E2E tests.

### Differences from Hexagonal Architecture

| Aspect | Hexagonal | Clean |
|---|---|---|
| Focus | Isolating domain from infrastructure | Dependency direction and policy layers |
| Structure | Ports/Adapters metaphor | Concentric circles |
| Granularity | Driven/driving sides | Four distinct layers |
| Origin | Alistair Cockburn | Robert C. Martin |

In practice, the two architectures are complementary. Most teams implement Clean Architecture using the Hexagonal pattern as the structural mechanism.

### Tradeoffs

- **More files and indirection**: Each use case typically has its own class, input DTO, output DTO, and port interface
- **Mapping fatigue**: Data must be mapped at each layer boundary (Domain → DTO → DB Record)
- **Discipline required**: Without code review enforcement, developers tend to skip layers
- **Overkill for small services**: A simple CRUD service with 5 endpoints doesn't benefit

---

## CQRS (Command Query Responsibility Segregation)

### Overview

CQRS, popularized by Greg Young and described by Martin Fowler, separates the model used to **update information** (commands) from the model used to **read information** (queries). It is an extension of the Command-Query Separation (CQS) principle by Bertrand Meyer, which states that a method should either change state or return information, never both.

Fowler's definition: "you can use a different model to update information than the model you use to read information."

### Command/Query Separation

**Commands** (write side):
- Represent intent to change state: `PlaceOrderCommand`, `CancelOrderCommand`, `UpdateShippingAddressCommand`
- Return void or an acknowledgment, never domain data
- May be processed asynchronously
- Validated before execution
- Generate domain events upon success

**Queries** (read side):
- Represent requests for data: `GetOrderByIdQuery`, `ListOrdersByCustomerQuery`
- Return data, never change state
- Can be heavily optimized — denormalized views, materialized views, read replicas
- Can be served from cache

### Separate Read/Write Models

In a full CQRS implementation, the read and write sides have entirely different data models:

**Write Model**:
- Normalized, consistency-focused
- Optimized for transactional integrity
- Often backed by a relational database (PostgreSQL, MySQL)
- Enforces business invariants
- Emits domain events on state changes

**Read Model**:
- Denormalized, query-optimized
- Tailored to specific screen/API requirements (the concept of "View Models")
- Backed by whatever technology best serves the query pattern — Elasticsearch for full-text search, Redis for low-latency lookups, a read replica for reporting
- Updated asynchronously by consuming domain events from the write side

```
Client → CommandHandler → Write DB → Domain Event → Event Bus → Read Model Projector → Read DB
Client → QueryHandler  → Read DB (fast, denormalized)
```

### Eventual Consistency

When the read and write models are in separate stores, synchronization is asynchronous. This means:
- After a write, there is a window (milliseconds to seconds) where the read model is stale
- The system is "eventually consistent" — reads will eventually reflect the latest writes
- Read-your-own-writes consistency requires special handling (e.g., client holds command ID and polls until read model reflects it)

Eventual consistency is acceptable in most scenarios:
- Social media timelines, product catalogs, reporting dashboards
- Not acceptable for: financial ledgers, inventory availability checks, real-time bidding

### When to Use CQRS

**Good fit:**
- Domain is complex with DDD-style aggregates (commands enforce invariants, reads don't need to)
- Read and write workloads scale very differently (millions of reads, thousands of writes)
- Different teams work on read optimization vs. write correctness
- Audit trail requirements (pair with Event Sourcing for full history)
- Multiple read views needed from the same write model (mobile app, web app, analytics)

**Bad fit:**
- Simple CRUD applications where commands and queries use the same model
- Small teams where the operational overhead of two data stores isn't justified
- Domains without significant complexity
- Fowler warns: "Most systems do fit a CRUD mental model, and so should be done in that style."

### CQRS + Event Sourcing

CQRS is frequently paired with Event Sourcing:
- **Write side** stores events (not current state): `OrderPlaced`, `ItemAdded`, `OrderShipped`
- **Current state** is derived by replaying events
- **Read models** are projections built by consuming the event stream
- Benefits: full audit trail, ability to rebuild read models, temporal queries

### Tradeoffs

| Tradeoff | Detail |
|---|---|
| Complexity | Two models, two data stores, event bus, projectors to maintain |
| Eventual consistency | UI must handle the lag between write and read model updates |
| Operational overhead | More infrastructure (Kafka, separate databases, projection services) |
| Debugging difficulty | Tracing a request across command handlers, event bus, and projectors |
| Overkill risk | Fowler explicitly warns this causes serious difficulties when misapplied |

---

## Domain-Driven Design (DDD)

### Overview

Domain-Driven Design (DDD), introduced by Eric Evans in his 2003 book "Domain-Driven Design: Tackling Complexity in the Heart of Software," is an approach to software development that centers the design on the business domain. DDD argues that the greatest source of complexity in software is the domain itself, not the technology.

DDD is split into **Strategic Patterns** (how to slice and organize the domain at a macro level) and **Tactical Patterns** (how to model the domain at a micro level).

### Ubiquitous Language

The foundation of DDD. A shared vocabulary between developers and domain experts that is used consistently in:
- Conversations and meetings
- Code (class names, method names, variable names)
- Tests
- Documentation

Without ubiquitous language, a developer implements a `User` when the business talks about a `Policy Holder`, creating a translation gap that accumulates bugs over time.

**Practical implication**: If your code says `user.activate()` but the business says "enroll a member," you have a language mismatch that will eventually cause confusion.

### Strategic Patterns

#### Bounded Contexts

A Bounded Context is the explicit boundary within which a particular domain model applies. The same concept can mean different things in different contexts:
- In the `Sales` context, a `Customer` has a credit rating, purchase history, and contact info
- In the `Shipping` context, a `Customer` has a delivery address and freight preferences
- In the `Support` context, a `Customer` has open tickets and SLA agreements

These are NOT the same object — they are different models of a customer within different bounded contexts.

**Bounded Context vs. Microservice**: A bounded context may map to one or more microservices, but the boundary is conceptual, not technical.

#### Context Mapping Patterns

How bounded contexts relate to each other:
- **Shared Kernel**: Two contexts share a subset of the domain model (risky — tight coupling)
- **Customer/Supplier**: Upstream context serves downstream; downstream has input into upstream priorities
- **Conformist**: Downstream conforms to upstream model without influence
- **Anti-Corruption Layer (ACL)**: Translation layer protecting one context from another's model
- **Open Host Service**: A context publishes a formal protocol for integration
- **Published Language**: A well-documented shared language for integration (e.g., an event schema)

### Tactical Patterns

#### Entities

Objects with a distinct identity that persists over time. An `Order` with ID `#12345` is the same order even if its status, items, or address change. Identity matters, not attribute values.

Contrast with Value Objects: a `Money(100, USD)` is equal to any other `Money(100, USD)` — identity doesn't matter.

#### Aggregates

A cluster of domain objects treated as a single unit for data changes. The Aggregate Root is the entry point — external objects may only hold references to the root, never to internal objects.

**Rules:**
- Transactions must not span aggregate boundaries (enforce consistency within one aggregate per transaction)
- Aggregates communicate through domain events, not direct references
- Keep aggregates small — one to five entities as a rule of thumb

Example: `Order` (root) contains `OrderLineItems` and `ShippingAddress`. External services reference the `Order` aggregate root, not the individual line items.

#### Domain Events

Something meaningful that happened in the domain: `OrderPlaced`, `PaymentFailed`, `CustomerUpgraded`. Events are:
- Named in past tense
- Immutable records of fact
- Published when the aggregate state changes
- Consumed by other aggregates, projectors, or external systems

Events decouple aggregates from each other. An `InventoryService` listens for `OrderPlaced` events rather than being called directly by the `OrderService`.

#### Repositories

Abstractions for retrieving and persisting aggregates. The repository pattern shields the domain from data access concerns:
- `OrderRepository.findById(orderId)` returns an `Order` aggregate, not a database row
- Repository implementations live in the infrastructure layer, not the domain layer
- Repositories work on aggregate roots, not individual entities within the aggregate

#### Domain Services

When business logic doesn't naturally belong to a single entity or aggregate:
- `TransferService.transfer(sourceAccount, targetAccount, amount)` — involves two `Account` aggregates
- `PricingService.calculateDiscount(order, customerSegment)` — complex rule not owned by either

#### Value Objects

Immutable objects defined by their attributes, not identity. Examples: `Money`, `EmailAddress`, `DateRange`, `Coordinates`. Value objects:
- Have no identity (no ID field)
- Are immutable — replacing an attribute creates a new value object
- Encapsulate validation: `EmailAddress("invalid")` throws during construction
- Are compared by value equality, not reference

### Strategic vs. Tactical Patterns Summary

| Pattern Type | Patterns | Purpose |
|---|---|---|
| Strategic | Bounded Context, Context Map, Ubiquitous Language | Slice and organize the problem space |
| Tactical | Entity, Value Object, Aggregate, Repository, Domain Service, Domain Event | Model the solution space |

### DDD and Microservices

Bounded contexts provide the natural boundary for microservices:
- Each microservice owns one bounded context
- Context boundaries become service boundaries
- Anti-Corruption Layers become API translation layers
- Domain Events become the integration mechanism between services (via Kafka, SNS, etc.)

This alignment prevents the "distributed monolith" anti-pattern where microservices are technically separate but logically coupled through shared databases or direct synchronous calls.

### Tradeoffs

| Tradeoff | Detail |
|---|---|
| Learning curve | Requires significant investment to understand strategic/tactical patterns |
| Domain expert access | Requires close collaboration with business stakeholders |
| Not for simple domains | CRUD apps with no real business rules gain nothing from DDD |
| Over-engineering risk | Applying all tactical patterns to every object creates ceremony without value |
| Aggregate design difficulty | Getting aggregate boundaries right is notoriously hard and requires iteration |

---

## Key Takeaways

1. **Hexagonal Architecture** protects domain logic from infrastructure by establishing port interfaces at the boundary — essential for testability and technology migration (as Netflix demonstrated).

2. **Clean Architecture** enforces a strict dependency rule: source code dependencies always point inward toward business rules, never outward toward frameworks. This makes the core logic framework-independent and highly testable.

3. **CQRS** should only be adopted when read and write workloads have fundamentally different characteristics, when the domain is complex, or when multiple optimized read views are required. Fowler explicitly warns it's harmful when applied to simple domains.

4. **Domain-Driven Design's** greatest value is strategic: using Bounded Contexts to slice a complex domain into independently evolvable parts, each with its own model and ubiquitous language. The tactical patterns (aggregates, domain events) provide the building blocks.

5. These four architectures are complementary: DDD defines the domain structure, Hexagonal Architecture defines the infrastructure boundary, Clean Architecture defines the dependency direction, and CQRS separates read/write optimization concerns.

6. In interviews, demonstrate awareness of tradeoffs — each pattern adds complexity and should only be adopted when the domain complexity justifies it.
