# Publisher-Subscriber Pattern: Decoupled Messaging at Scale

The publisher-subscriber (pub-sub) pattern is one of the most important communication patterns in distributed systems. It enables producers of data to be completely decoupled from consumers, allowing independent scaling, evolution, and fault isolation. This document covers the core pub-sub model, how it differs from traditional message queues, the AWS SNS+SQS fan-out pattern, async request-response, and the critical concept of backpressure.

---

## Pub-Sub vs Message Queue

### Traditional Message Queue

In a point-to-point message queue:
- Each message is consumed by **exactly one consumer**.
- Competing consumers share the workload (load balancing).
- Once consumed and acknowledged, the message is gone.
- The producer and consumer are decoupled in time but logically aware of a shared queue.

```
Producer → [Queue] → Consumer A (processes message)
                   → Consumer B (waiting — message already taken by A)
```

Use cases: Task distribution, work queues, job processing.

### Pub-Sub Model

In the pub-sub model:
- The **publisher** sends a message to a **topic** (logical channel), not to specific consumers.
- Multiple **subscribers** each receive their own copy of every message.
- Adding a new subscriber does not change the publisher at all (true decoupling).
- The broker handles fan-out — delivering to all interested subscribers.

```
Publisher → [Topic] → Subscriber A (gets copy)
                    → Subscriber B (gets copy)
                    → Subscriber C (gets copy)
```

Use cases: Event broadcasting, notifications, change propagation, audit logging.

### Key Differences

| Dimension | Message Queue | Pub-Sub |
|---|---|---|
| Message delivery | One consumer per message | All subscribers get the message |
| Coupling | Producer knows queue name | Producer knows topic name only |
| Fan-out | Manual (multiple queues) | Built-in |
| Use case | Work distribution | Event broadcasting |
| Consumer model | Competing consumers | Independent subscribers |
| Message retention | Until consumed | Configurable per subscriber |

### Push vs Pull

**Push model**: The broker proactively sends messages to the consumer as they arrive.
- Lower latency (no polling delay)
- Consumer must be able to handle the incoming rate
- Risk of overwhelming slow consumers (requires flow control)
- Examples: AWS SNS HTTP subscriptions, WebSockets, server-sent events

**Pull model**: The consumer polls the broker to retrieve messages on its own schedule.
- Consumer controls its own processing rate
- Naturally handles backpressure (consumer only asks for what it can handle)
- Higher latency (polling interval)
- Examples: AWS SQS, Kafka, most traditional queues

**Hybrid**: AWS SNS pushes to SQS, and consumers pull from SQS — combining fan-out with rate control.

### Fan-Out

Fan-out is the ability to deliver one message to many consumers. This is the core value of pub-sub.

**Single-level fan-out**: One topic, many subscribers. Each subscriber gets every message.

**Multi-level fan-out**: A subscriber of topic A publishes to topic B, which fans out further. Used for routing, filtering, and transformation pipelines.

**Selective fan-out** (filtering): Subscribers declare filters, and only matching messages are delivered. AWS SNS supports attribute-based filtering; Kafka can be emulated with streams.

### Decoupling Dimensions

Pub-sub decouples systems along three dimensions:

1. **Time decoupling**: Publisher and subscriber do not need to be active simultaneously. The broker buffers messages.

2. **Space decoupling**: Publisher does not know subscriber identities, locations, or count.

3. **Synchronization decoupling**: Publisher does not block waiting for subscriber to process. Fire-and-forget semantics.

---

## AWS SNS + SQS Fan-Out Pattern

AWS provides a powerful duo for scalable pub-sub: SNS (Simple Notification Service) as the pub-sub fan-out layer and SQS (Simple Queue Service) as the durable, pull-based delivery layer.

### SNS (Simple Notification Service)

SNS is a fully managed pub-sub service.
- Publishers send to an **SNS topic**.
- SNS fans out to all **subscribers** of the topic.
- Subscription types: SQS, Lambda, HTTP/HTTPS, email, SMS, mobile push.
- Messages are pushed by SNS to each subscriber endpoint.
- Messages are NOT stored for replay — SNS is not a durable store.
- Default message size: 256 KB.

### SQS (Simple Queue Service)

SQS is a fully managed message queue.
- Messages are stored durably until consumed and deleted.
- Consumers poll SQS for messages (pull model).
- Supports **short polling** (returns immediately) and **long polling** (waits up to 20 seconds for a message — reduces empty responses and cost).
- **Visibility timeout**: When a consumer receives a message, it becomes invisible to other consumers for a configurable duration. If not deleted within that window, it becomes visible again (for retry).
- Default retention: 4 days (configurable up to 14 days).
- Message size: Up to 256 KB (larger payloads use S3 + message pointer).

### The Fan-Out Pattern

Combine SNS + SQS to achieve durable fan-out:

```
[Order Service]
      |
   Publishes to
      |
   [SNS Topic: order-events]
      |           |           |
   [SQS Queue] [SQS Queue] [Lambda]
   billing-q   shipping-q  analytics
      |               |
  Billing Svc    Shipping Svc
```

**Why not subscribe services directly to SNS?**
- HTTP subscribers can be overwhelmed (no backpressure).
- If the subscriber service is down, SNS delivery fails (limited retry).
- SQS acts as a durable buffer: even if billing service is down for an hour, messages accumulate in the SQS queue and are processed when it comes back up.
- Pull model lets each service process at its own rate.

**Benefits of SNS+SQS fan-out:**
- **Decoupling**: Order service doesn't know about billing or shipping.
- **Resilience**: SQS absorbs bursts and survives downstream outages.
- **Independent scaling**: Each subscriber scales its consumer fleet independently.
- **Easy addition**: Add a new subscriber by creating a new SQS queue and SNS subscription — zero changes to publisher.

### SNS Message Filtering

SNS supports **subscription filter policies** — JSON-based attribute filters. Each SQS subscriber can declare which messages it wants.

```json
// Billing queue only gets "payment_failed" and "payment_succeeded" events
{
  "event_type": ["payment_failed", "payment_succeeded"]
}

// Shipping queue only gets "order_placed"
{
  "event_type": ["order_placed"]
}
```

This reduces unnecessary message delivery and SQS costs. Publishers attach message attributes; SNS filters based on those attributes.

### Dead Letter Queues in SQS

When a message fails to be processed after N attempts (configurable `maxReceiveCount`), SQS can route it to a **Dead Letter Queue (DLQ)**.

Configuration:
- Set the DLQ ARN on the source queue as a redrive policy.
- Set `maxReceiveCount` (e.g., 5 — after 5 failed attempts, move to DLQ).

DLQ allows:
- Alerting on failed messages (CloudWatch alarm on DLQ depth).
- Manual inspection of failed messages.
- Redriving: SQS DLQ redrive capability allows moving messages back to the source queue for reprocessing.

### FIFO Queues and Topics

Standard SQS/SNS: Best-effort ordering, at-least-once delivery.

**SQS FIFO Queue**: 
- Exactly-once processing (deduplication within 5-minute window using deduplication ID).
- Strict ordering within a **message group ID** (like Kafka partition key).
- Throughput: Up to 300 msg/s without batching, 3000/s with batching (per message group).
- Use when order matters: financial transactions, inventory updates.

**SNS FIFO Topic**:
- Ordered fan-out.
- Only supports SQS FIFO queues as subscribers.
- Strict ordering per message group.
- Deduplication IDs prevent double delivery.

---

## Async Request-Response Pattern

Traditional RPC (remote procedure call) is synchronous: the caller blocks waiting for a response. This creates tight temporal coupling and means caller latency = callee latency.

### Asynchronous Request-Response

Using message queues to decouple request from response:

**Step 1**: Client sends a request message to a **request queue**, includes:
- Unique **correlation ID** (e.g., UUID)
- **Reply-to address** (name of the response queue the client listens on)

**Step 2**: The server reads from the request queue, processes the request.

**Step 3**: Server sends response to the **reply-to queue** with the same correlation ID.

**Step 4**: Client reads from its reply queue, matches response to outstanding request via correlation ID.

```
Client                   Request Queue        Server           Reply Queue
  |---[msg: correlationId=abc, replyTo=q1]--->|                    |
  |                                           |--[process]->       |
  |<--[msg: correlationId=abc, result=OK]-----|<---[reply]---------|
  |
```

### Correlation ID

The correlation ID is how clients match responses to their original requests. Implementation:
- Client generates a UUID per request.
- Client stores pending requests in a map: `correlationId → promise/callback`.
- When response arrives, client looks up and resolves the corresponding promise.
- Timeout: If no response within SLA (e.g., 30s), fail the request and clean up the map entry.

### Reply-To Queue

The client either:
1. Has a **dedicated private reply queue** (one per client instance) — simple but requires cleanup.
2. Uses a **shared reply queue** with correlation ID filtering — more complex, messages can leak between clients.
3. In AWS: Client subscribes a **temporary SNS subscription** or uses a **SQS queue per session**.

### Callbacks vs Polling

**Callback / Webhook**: Server calls back the client at a provided URL when processing is complete.
- Client registers a callback URL in the request.
- Server makes HTTP POST to callback URL with result.
- Pros: Low latency, no polling overhead.
- Cons: Client must be publicly accessible, must handle retries on callback failures, stateful (server must remember callback URL).

**Polling**: Client periodically queries a status endpoint.
- Client gets a job/request ID in response to initial submission.
- Client polls `GET /jobs/{id}` until status = COMPLETE.
- Pros: Simple, client controls check frequency, works even if client is behind NAT/firewall.
- Cons: Polling overhead, latency = polling interval.

**Long Polling**: Client holds a connection open until there is an update or timeout.
- Server blocks response until result is available (up to a max wait time).
- Pros: Near real-time, no wasted polling requests.
- Cons: Requires server to manage long-lived connections.

**Server-Sent Events / WebSockets**: Full duplex or server-push channel for real-time updates.
- Most appropriate for user-facing UIs needing real-time feedback.

### When to Use Async Request-Response

- Processing time is long (seconds to minutes) — avoid HTTP timeout.
- The calling service should not be blocked during processing.
- Work needs to be queued during traffic spikes.
- The processor needs horizontal scaling independent of the caller.
- Examples: Video transcoding job, report generation, ML inference, payment processing with external calls.

---

## Backpressure

Backpressure is the mechanism by which a slow consumer signals to upstream producers to slow down. Without backpressure, fast producers overwhelm slow consumers, causing memory exhaustion, message loss, or cascading failures.

### The Problem

Imagine a pub-sub system where a producer emits 10,000 messages/second and a consumer can only process 1,000 messages/second:
- Messages pile up in queues or in-memory buffers.
- Memory pressure increases on the consumer or broker.
- Eventually: OOM crashes, dropped messages, or cascading failures upstream.

### Backpressure Strategies

**1. Pull-Based Consumers (Inherent Backpressure)**
The simplest form of backpressure: the consumer fetches only as many messages as it can handle.
- Kafka consumers pull batches of configurable size (`max.poll.records`).
- SQS consumers poll with a configurable batch size.
- The consumer naturally throttles itself by controlling poll rate.

**2. Bounded Buffers / Queue Capacity Limits**
Set a maximum size on queues. When the queue is full, producers receive backpressure.
- Reactive Streams (Java): Buffers have bounded capacity; publishers pause when buffer is full.
- Kafka: No inherent queue cap, but disk space limits act as a backstop.
- RabbitMQ: `x-max-length` limits queue depth; messages overflow to DLQ or get dropped.

When the buffer is full, options:
- **Block the producer**: Producer waits until space is available (synchronous backpressure).
- **Drop the message**: Lose the message (appropriate for lossy metrics).
- **Redirect to overflow**: Route to DLQ or slower storage tier.
- **Apply rate limiting upstream**: Signal the source system to slow down.

**3. Rate Limiting / Throttling**
Impose explicit limits on how many messages are consumed per unit of time.
- Token bucket / leaky bucket algorithms.
- Consumer reads at most N messages per second.
- Combined with circuit breakers to fail fast when downstream is unhealthy.

**4. Reactive Streams / Flow Control (Programmatic Backpressure)**
The Reactive Streams specification (Project Reactor, RxJava, Akka Streams) formalizes backpressure in asynchronous pipelines:
- Subscriber signals how many items it can handle via `request(n)`.
- Publisher only sends `n` items.
- When subscriber is ready for more, it calls `request(n)` again.
- This explicit demand protocol prevents overload at the application level.

```java
// Reactor example
Flux.range(1, 1_000_000)
    .onBackpressureBuffer(1000) // buffer up to 1000 items
    .publishOn(Schedulers.boundedElastic())
    .subscribe(item -> processSlowly(item));
```

**5. Circuit Breaker Pattern**
When a downstream service is unhealthy (high error rate, high latency), the circuit breaker "opens" and stops sending requests.
- States: CLOSED (normal), OPEN (failing fast), HALF-OPEN (testing recovery).
- Prevents the caller from accumulating a backlog of timed-out requests.
- Resilience4j, Hystrix (deprecated), AWS Application Load Balancer (built-in health checks).

When combined with a message queue: if the consumer detects downstream unavailability, it stops consuming from the queue (pauses polling) until the circuit resets. Messages accumulate in the queue safely, and consumption resumes when downstream recovers.

**6. Consumer Pausing / Flow Control in Kafka**

Kafka consumers can explicitly pause and resume partition consumption:
```java
consumer.pause(partitions); // stop fetching from these partitions
// ... downstream recovering ...
consumer.resume(partitions); // resume fetching
```

This is useful when the consumer's downstream dependency (e.g., a database) is slow. The consumer stops pulling, Kafka retains messages, and everything resumes cleanly.

### Backpressure in Streaming Pipelines

In multi-stage pipelines (e.g., Kafka → Flink → Sink):
- Each stage has a bounded internal buffer.
- If the sink is slow, its buffer fills up.
- Backpressure propagates upstream: the preceding stage's buffer fills, then the stage before that, and so on.
- Eventually, Kafka consumer rate drops.
- This is **end-to-end backpressure** — the whole pipeline slows to the rate of the slowest stage.

Apache Flink implements backpressure natively via network buffers. If you see high backpressure in the Flink UI, it means a downstream operator or sink is the bottleneck.

### Flow Control at the Network Level

**TCP flow control**: TCP's receive window mechanism is a form of backpressure at the transport layer. gRPC exposes flow control primitives for service-to-service communication.

**HTTP/2 flow control**: Stream-level and connection-level flow control windows.

### Recognizing Backpressure in Interviews

When asked about designing a system with a high-throughput pipeline, always mention:
- How will slow consumers be protected?
- What happens when a downstream dependency is slow or down?
- How do you prevent unbounded queue growth?
- Do you need to drop messages, or must every message be processed?

---

## Key Takeaways

1. **Pub-sub decouples publishers from subscribers across time, space, and synchronization** — the publisher does not need to know who or how many are listening.

2. **Fan-out is the core value of pub-sub**: one event can trigger many independent workflows without modifying the publisher.

3. **SNS + SQS is the idiomatic AWS fan-out pattern**: SNS fans out, SQS provides durability and rate control. Each subscriber scales independently.

4. **Message filtering at the broker level reduces unnecessary delivery**: SNS filter policies save cost and processing by only delivering relevant messages to each subscriber.

5. **Async request-response with correlation IDs decouples latency**: Callers are freed from blocking on long-running operations; correlation IDs link requests to responses.

6. **Polling is simple but wasteful; callbacks are efficient but require client accessibility**: Choose based on network topology and latency requirements.

7. **Backpressure is essential for stable pipelines**: Without it, fast producers will eventually overwhelm slow consumers. Pull-based consumers (Kafka, SQS) have inherent backpressure.

8. **Bounded buffers propagate backpressure upstream**: In a healthy streaming pipeline, backpressure flows backward through the chain, naturally throttling the source.

9. **Circuit breakers and consumer pausing are operational backpressure tools**: They prevent cascading failures when downstream systems are unhealthy.

10. **FIFO queues trade throughput for ordering guarantees**: Use them only when ordering truly matters; they have significantly lower throughput limits than standard queues.
