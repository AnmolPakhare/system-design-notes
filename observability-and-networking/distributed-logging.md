# Distributed Logging

Distributed systems generate enormous volumes of log data across many services, hosts, and data centers. Without a unified logging strategy, debugging production incidents becomes nearly impossible. This document covers structured logging fundamentals, log aggregation pipelines, distributed tracing (with focus on Uber's Jaeger), Pinterest's Singer log agent, and the ELK Stack architecture — all critical interview topics for senior engineering roles.

---

## Structured Logging

### What Is Structured Logging?

Traditional unstructured logs are plain text strings:
```
2024-01-15 10:23:45 ERROR Failed to process payment for user 12345
```

Structured logging emits machine-readable records, typically JSON:
```json
{
  "timestamp": "2024-01-15T10:23:45.123Z",
  "level": "ERROR",
  "service": "payment-service",
  "message": "Failed to process payment",
  "user_id": "12345",
  "order_id": "ord-789",
  "trace_id": "abc123def456",
  "span_id": "789xyz",
  "error_code": "CARD_DECLINED",
  "latency_ms": 230
}
```

### Log Levels

| Level     | Usage |
|-----------|-------|
| TRACE     | Finest-grained diagnostic; typically disabled in production |
| DEBUG     | Detailed flow tracing; disabled in production, enabled on demand |
| INFO      | Normal operational messages (service started, request received) |
| WARN      | Recoverable issues; potential problems that didn't cause failure |
| ERROR     | Failures that affected a request but service continues running |
| FATAL     | Unrecoverable errors; service will shut down |

**Best Practice:** Use INFO for happy-path milestones. Use ERROR only when a user-visible failure occurs. Avoid log spam — it increases storage costs and drowns out real errors.

### Correlation IDs

A correlation ID (also called a request ID or trace ID) is a unique identifier generated at the entry point of a request and propagated through every downstream service call.

**Why it matters:** In a microservices architecture, a single user request may touch 10+ services. Without a correlation ID, finding all log lines for a single request requires querying each service independently and manually correlating timestamps.

**Implementation:**
- Generate a UUID at the API gateway or first service entry point
- Pass via HTTP header: `X-Correlation-ID: <uuid>` or `X-Request-ID: <uuid>`
- Every service reads this header and includes it in all log lines
- Every outbound call to another service forwards this header
- If the header is absent, generate a new ID and log a warning

**Example propagation:**
```
Client → API Gateway (generates: req-abc123)
  → Auth Service (logs req-abc123)
  → User Service (logs req-abc123)
  → Payment Service (logs req-abc123)
    → Bank API (external, no propagation)
```

### Trace IDs vs Correlation IDs

| Concept        | Scope | Tool |
|----------------|-------|------|
| Correlation ID | One request across services | Custom header, MDC |
| Trace ID       | Full distributed trace (spans, timing) | OpenTelemetry, Jaeger, Zipkin |

Trace IDs are part of a full distributed tracing system (W3C Trace Context standard: `traceparent` header). Correlation IDs are a simpler pattern used when full tracing infrastructure is unavailable.

### Contextual Fields to Always Include

- `timestamp` (ISO 8601 with milliseconds)
- `level`
- `service` / `app_name`
- `host` / `pod_name` / `instance_id`
- `trace_id`, `span_id`
- `user_id` (where applicable and compliant)
- `request_id`
- `environment` (production, staging)
- `version` / `build`

### Log Sampling

High-throughput services can generate millions of log lines per second. Logging everything at DEBUG level is impractical. Strategies:

1. **Rate-based sampling:** Log at most N events per second per log line/type
2. **Head-based sampling:** Decide at request start whether to log verbosely (random %)
3. **Tail-based sampling:** Buffer logs, decide after seeing the result (log errors 100%, log fast successes at 1%)
4. **Adaptive sampling:** Increase verbosity automatically when error rate spikes

---

## Log Aggregation

### The Problem

Each service instance writes logs locally (stdout, file). In a cluster of 500 pods, logs are scattered across 500 machines. You need a centralized system to:
1. Collect logs from all sources
2. Buffer and ship reliably
3. Parse and enrich
4. Index for fast search
5. Retain for compliance

### Fluentd / Fluent Bit

**Fluentd** is an open-source data collector written in Ruby/C. It is the CNCF-graduated log aggregation standard.

**Architecture:**
```
[App Pods] → [Fluentd DaemonSet] → [Buffer] → [Output: Elasticsearch/Kafka/S3]
```

**Key Components:**
- **Input plugins:** tail (file), forward (TCP), syslog, HTTP
- **Filter plugins:** grep (filter by field), record_transformer (add/modify fields), parser (regex/JSON)
- **Buffer:** chunks stored in memory or file; retries on failure
- **Output plugins:** Elasticsearch, Kafka, S3, BigQuery, Splunk

**Fluent Bit** is a lightweight C implementation of Fluentd, optimized for Kubernetes sidecar/daemonset deployments with low memory footprint (~450KB).

**Kubernetes deployment pattern:**
- DaemonSet: one Fluentd/Fluent Bit pod per node, reads `/var/log/containers/*.log`
- Sidecar: dedicated log container per app pod for fine-grained control

### Logstash

Part of the ELK stack. A JVM-based pipeline tool:
```
Input → Filter → Output
```

**Input sources:** Beats (Filebeat, Metricbeat), Kafka, TCP/UDP syslog, stdin
**Filters:** grok (regex parsing), mutate (rename/remove fields), date (parse timestamps), geoip (IP to location), ruby (custom logic)
**Outputs:** Elasticsearch, Kafka, S3, stdout

**Grok pattern example:**
```
%{COMBINEDAPACHELOG}
→ parses: 192.168.1.1 - frank [10/Oct/2000:13:55:36 -0700] "GET /index.html HTTP/1.0" 200 2326
```

**Logstash vs Fluentd:**
| Aspect | Logstash | Fluentd |
|--------|----------|---------|
| Language | JVM (Java/Ruby DSL) | Ruby/C |
| Memory | Higher (~512MB heap) | Lower |
| Plugin ecosystem | Large (200+) | Very large (500+) |
| Performance | Good | Better for high throughput |
| Config | Pipeline DSL | YAML with plugins |

### Kafka as Log Buffer

In high-scale deployments, log agents write to **Kafka topics** rather than directly to Elasticsearch. This decouples producers from consumers and provides:
- **Backpressure management:** Kafka absorbs log bursts without dropping
- **Multiple consumers:** Elasticsearch + S3 archival + real-time alerting consumers all read the same topic
- **Replay:** Reprocess logs if Elasticsearch was down or index was corrupted
- **Throughput:** Kafka handles millions of log events/second

```
App → Fluentd → Kafka → Logstash/Flink → Elasticsearch
                      → S3 (long-term archival)
                      → Alert Engine (real-time)
```

---

## Uber Distributed Tracing (Jaeger)

### Background

Uber's engineering blog (2017) described how they built distributed tracing to debug latency and correctness issues in their microservices architecture of 1000+ services. They open-sourced **Jaeger** — a distributed tracing platform inspired by Google Dapper and Twitter Zipkin.

### Core Concepts

**Span:** The fundamental unit of work. Represents a single operation with:
- Operation name
- Start time
- Duration
- Tags (key-value metadata): `http.status_code=200`, `db.type=redis`
- Logs (structured events within the span): `{event: "cache_miss", key: "user:123"}`
- References to parent spans

**Trace:** A directed acyclic graph (DAG) of spans representing the full lifecycle of a request across all services. Identified by a unique **trace ID**.

**Context Propagation:** The trace context (trace ID + span ID) is carried in:
- HTTP headers: `uber-trace-id` or W3C `traceparent`
- gRPC metadata
- Message queue headers (Kafka, RabbitMQ)

**Baggage:** Key-value pairs that travel with the trace context end-to-end. Used to pass information without modifying function signatures. Example: `tenantId=enterprise-acme` propagated from API gateway to all downstream calls.

### Jaeger Architecture

```
[Instrumented Service]
       ↓ (UDP/HTTP)
[Jaeger Agent] (sidecar, local)
       ↓ (gRPC)
[Jaeger Collector]
       ↓
[Kafka] (optional buffer)
       ↓
[Jaeger Ingester / Storage Backend]
  - Cassandra (production recommendation)
  - Elasticsearch
  - BadgerDB (all-in-one mode)
       ↑
[Jaeger Query + UI]
```

**Jaeger Agent:** Runs as a sidecar or DaemonSet. Accepts spans from the application via UDP (low overhead, fire-and-forget). Batches and forwards to collectors. The UDP approach means spans are never blocking the application thread.

**Jaeger Collector:** Validates, transforms, and writes spans to the storage backend. Stateless, horizontally scalable. Can be fronted by a Kafka topic for buffering.

**Storage:** Cassandra is recommended for high-throughput production. Data model: spans stored by trace ID. Elasticsearch is also supported for richer query capabilities.

### Sampling Strategies

Tracing every single request at 100% is prohibitively expensive for high-traffic systems. Sampling reduces overhead while retaining diagnostic value.

1. **Const sampler:** Always (100%) or never (0%) sample. Used in development.

2. **Probabilistic sampler:** Sample X% of traces randomly. E.g., 0.1% for a service handling 100K RPS means 100 traces/second — manageable.

3. **Rate limiting sampler:** Sample at most N traces per second. Provides predictable load regardless of traffic spikes.

4. **Remote/Adaptive sampler:** Jaeger backend adjusts sampling rates per-service based on current traffic and storage budget. Ensures rare operations are sampled at higher rates than common ones. This is Uber's approach — the collector computes desired rates and pushes them to agents.

5. **Tail-based sampling:** Buffer spans in memory, make sampling decision after seeing the full trace (e.g., always sample errors, slow traces > P99). More powerful but requires more memory. OpenTelemetry Collector supports this.

**Interview point:** For a service at 50K RPS, probabilistic sampling at 0.01% = 5 traces/second stored. Tail-based sampling can ensure all error traces are retained even at this rate.

### OpenTelemetry

OpenTelemetry (OTel) is the CNCF standard for observability instrumentation, merging OpenCensus and OpenTracing.

**Components:**
- **API:** Language-specific interfaces for creating spans, metrics, logs
- **SDK:** Implementation of the API with samplers, exporters, processors
- **Collector:** Vendor-agnostic pipeline: receive → process → export
- **Protocol (OTLP):** gRPC/HTTP protocol for sending telemetry data

**Why it matters:** Write instrumentation once, export to any backend (Jaeger, Zipkin, Datadog, New Relic, Grafana Tempo).

**Auto-instrumentation:** OTel agents can automatically instrument HTTP clients, databases, message queues without code changes (via bytecode manipulation in Java, monkey-patching in Python).

---

## Pinterest Singer

### Background

Pinterest open-sourced **Singer** — their high-throughput log agent designed to reliably ship logs to Kafka at massive scale (billions of events per day across thousands of hosts).

### Design Goals

1. **High throughput:** Handle hundreds of MB/s per host
2. **Exactly-once delivery semantics:** No log line duplicated or dropped
3. **Low latency:** Logs available in Kafka within seconds
4. **Resource efficient:** Low CPU and memory overhead
5. **Operationally simple:** Easy to deploy, configure, monitor

### Architecture

Singer runs as a single Java process per host. It:
1. Tails log files using `inotify` (Linux file system events) — no polling overhead
2. Parses log records (newline-delimited, Thrift, or custom formats)
3. Batches records into Kafka messages
4. Checkpoints progress to disk

### Checkpointing

Singer tracks the **byte offset** within each log file in a checkpoint file (stored on local disk). On restart:
1. Singer reads the checkpoint to know where it left off
2. Resumes reading from that exact byte offset
3. No log lines are re-read (prevents duplication)
4. No log lines are skipped (prevents loss)

**Failure scenario:** If Singer crashes mid-batch before the Kafka produce call completes:
- Checkpoint was not yet advanced
- On restart, Singer re-reads those records
- Kafka deduplication (idempotent producer with `enable.idempotence=true`) prevents duplicates in the topic

### Kafka Integration

Singer uses the Kafka Java producer with:
- **Idempotent producer:** `enable.idempotence=true` — Kafka broker deduplicates retries using sequence numbers
- **Acks=all:** Wait for all in-sync replicas to acknowledge before considering the write successful
- **Compression:** snappy or lz4 compression reduces network bandwidth
- **Partitioning:** Singer can route logs by host, service, or log file name to specific Kafka partitions, enabling ordered consumption per source

### Exactly-Once Delivery

True exactly-once requires coordination between producer and storage:

1. **At-least-once:** Singer checkpoints after Kafka ACK → possible duplicates if crash between produce and checkpoint write
2. **At-most-once:** Checkpoint before produce → possible loss if produce fails
3. **Exactly-once:** Use Kafka transactions — Singer opens a transaction, produces records, commits transaction, advances checkpoint atomically

Pinterest achieves near-exactly-once by relying on Kafka idempotent producer (deduplication within a session) and consumers being idempotent (handling duplicates gracefully).

### Log Rotation Handling

Applications rotate log files (e.g., hourly). Singer handles this by:
1. Detecting file rotation via inotify `IN_MOVED_FROM` and `IN_CREATE` events
2. Finishing reading the rotated-away file to its end
3. Opening the new file from offset 0
4. Updating checkpoint to point to the new file + offset

---

## ELK Stack Architecture

### Components

**E** = Elasticsearch (storage + search + analytics)
**L** = Logstash (collection + transformation pipeline)
**K** = Kibana (visualization + dashboards + alerting)

Modern deployments add **Beats** (lightweight shippers) → **BELK** or **Elastic Stack**.

### Full Pipeline

```
[App Servers]
     ↓
[Filebeat / Metricbeat] (lightweight, on every node)
     ↓ (Beats protocol)
[Logstash] (parse, enrich, filter)
     ↓
[Elasticsearch Cluster]
     ↑
[Kibana] (search UI, dashboards, alerts)
```

**Alternative high-scale pipeline:**
```
Filebeat → Kafka → Logstash → Elasticsearch
```

### Elasticsearch Internals (Logging Context)

**Index per time period:** Log indices are typically named `logs-2024.01.15`. This enables:
- Efficient deletion of old data (delete entire index vs. individual documents)
- Query optimization (only search indices in the relevant time range)

**Index templates:** Pre-define mappings for log fields. Example: `level` mapped as `keyword` (exact match), `message` as `text` (full-text search), `timestamp` as `date`.

**ILM (Index Lifecycle Management):**
- Hot phase: Active indexing, SSD-backed nodes
- Warm phase: Read-only, HDD-backed nodes, force merge to 1 segment
- Cold phase: Searchable snapshots, object storage
- Delete phase: Remove after retention period (e.g., 90 days)

### Kibana Features for Logging

- **Discover:** Ad-hoc log search with KQL (Kibana Query Language) or Lucene syntax
- **Dashboards:** Panels with time-series charts, top-N tables, pie charts
- **Alerting:** Threshold-based or ML-based alerting rules, notify via email/Slack/PagerDuty
- **APM:** Application Performance Monitoring integrated with Elastic APM agents (similar to Jaeger)

### Scaling ELK for High Volume

| Challenge | Solution |
|-----------|----------|
| Indexing throughput | Multiple Logstash workers + Kafka buffer |
| Storage cost | ILM with tiered storage (hot/warm/cold) |
| Query performance | Index aliases + time-range filtering |
| Availability | 3+ master nodes, replica shards |
| Ingest spike | Kafka absorbs bursts, Logstash processes at own pace |

### Splunk vs ELK

| Aspect | Splunk | ELK |
|--------|--------|-----|
| Cost | Expensive (per GB ingested) | Open source (infra cost only) |
| Setup | Easy, managed | Complex, self-managed |
| Query language | SPL (powerful) | KQL/Lucene |
| ML features | Built-in MLTK | X-Pack ML (paid) |
| Scale | Enterprise-grade managed | Can match with proper ops |
| Compliance | SOC2, HIPAA certified | Requires self-certification |

---

## Key Takeaways

1. **Structured logging with JSON is the foundation** — machine-parseable logs enable aggregation, search, and alerting at scale. Always include trace_id, span_id, service name, and timestamp.

2. **Correlation IDs are essential in microservices** — propagate them through every HTTP header and message queue record to enable end-to-end request tracing without full distributed tracing infrastructure.

3. **Jaeger uses UDP for span reporting** — this is intentional. UDP is fire-and-forget, meaning the tracing system never adds latency to the critical path. The trade-off is potential span loss under extreme load.

4. **Adaptive sampling is the production-ready approach** — hard-coded probabilistic sampling misses rare errors and over-samples routine operations. Adaptive sampling in Jaeger adjusts rates based on service traffic and storage budget.

5. **Pinterest Singer's checkpointing enables exactly-once semantics** — combining byte-offset checkpointing with Kafka's idempotent producer eliminates both duplicates and data loss in the log shipping pipeline.

6. **Kafka as a buffer between collectors and Elasticsearch is critical for scale** — it decouples ingestion rate from indexing rate, enables multiple consumers, and provides replay capability for reprocessing.

7. **ELK Index Lifecycle Management (ILM) is mandatory for production** — without it, your hot nodes fill up with old logs. ILM automates the hot→warm→cold→delete progression.

8. **OpenTelemetry is the future** — vendor-neutral instrumentation means you can switch backends without re-instrumenting. Invest in OTel over vendor-specific SDKs.

9. **Log levels discipline matters operationally** — too many ERRORs cause alert fatigue; too few mean real problems are missed. Audit your log levels quarterly.

10. **Tail-based sampling captures what matters most** — for systems where errors are rare, tail-based sampling ensures 100% of error traces are retained while aggressively sampling successful fast requests.
