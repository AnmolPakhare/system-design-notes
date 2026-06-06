# Metrics and Search Systems

Metrics and search are two foundational pillars of observability. Metrics give you quantitative signals about system health over time; search engines like Elasticsearch let you query those signals and your log data efficiently. This document covers metrics collection patterns, Prometheus, Elasticsearch internals, time-series indexing strategies, aggregations, and the three pillars of observability.

---

## Metrics Collection

### What Are Metrics?

Metrics are numeric measurements collected at regular intervals over time — a time series. Unlike logs (discrete events) or traces (request flows), metrics provide a continuous quantitative view of system behavior.

**Examples:**
- `http_requests_total{method="GET", status="200"}` — counter
- `cpu_usage_percent{host="web-01"}` — gauge
- `request_latency_ms{service="checkout", percentile="p99"}` — histogram/summary

### Metric Types

**Counter:**
- Monotonically increasing value (only goes up, or resets on restart)
- Examples: total requests served, total errors, bytes sent
- Usage: compute rate of change — `rate(http_requests_total[5m])`
- Never use for values that can decrease

**Gauge:**
- Current value that can go up or down
- Examples: current active connections, memory usage, queue depth, temperature
- Usage: read directly or compute delta

**Histogram:**
- Samples observations and counts them in configurable buckets
- Examples: request latency bucketed as `[10ms, 50ms, 100ms, 500ms, 1s, 5s, +Inf]`
- Stores: bucket counts (cumulative), sum of all observations, total count
- Enables percentile approximation: `histogram_quantile(0.99, rate(http_request_duration_bucket[5m]))`
- Bucket boundaries must be defined at instrumentation time

**Summary:**
- Similar to histogram but calculates quantiles client-side
- Stores: pre-computed quantiles (p50, p90, p99), sum, count
- Advantage: accurate quantiles without approximation
- Disadvantage: cannot aggregate quantiles across instances (p99 of aggregated summaries ≠ p99 of the whole)
- Use histograms when aggregating across multiple instances; summaries for single-instance accuracy

### Push vs Pull Model

**Pull (Scrape) Model — Prometheus approach:**
- The metrics server periodically fetches metrics from each service endpoint
- Services expose `/metrics` endpoint (HTTP) with current metric values
- Prometheus scrapes on a configurable interval (default: 15s)

Advantages:
- Service discovery: Prometheus queries Kubernetes API / Consul to find targets
- Health checking: if scrape fails, Prometheus knows the service is down
- No need to configure each service with the metrics server address
- Easy to see exactly what data is collected and when

Disadvantages:
- Requires network access from Prometheus to every service
- Short-lived jobs (batch jobs) may finish before being scraped → use Pushgateway
- Pull interval limits time resolution (can't detect spikes between scrapes)

**Push Model — StatsD, Graphite, InfluxDB approach:**
- Services push metrics to a central aggregator as events occur
- Examples: StatsD (UDP), InfluxDB line protocol, AWS CloudWatch agent

Advantages:
- Works for short-lived jobs (batch, lambdas)
- Can emit metrics at high resolution (per-request)
- Services don't need to be network-accessible to the metrics server

Disadvantages:
- Services must know the address of the metrics collector
- Harder to detect that a service has stopped (no data vs. service down)
- Risk of metrics server being overwhelmed by push storms
- Firewall rules must allow service → collector direction

**Interview answer:** Prometheus pull is better for long-running services in Kubernetes. Push (via Pushgateway or StatsD) is better for batch jobs, functions, and environments where services are behind NAT.

### Prometheus Architecture

```
[Kubernetes Pods]             [Service Discovery]
  /metrics endpoint  ←scrape── Prometheus Server ──→ TSDB (local)
                                     ↓
                              [Alertmanager]
                                     ↓
                         [PagerDuty/Slack/Email]
                                     ↑
                              [Grafana] ─→ PromQL queries
```

**TSDB (Time Series Database):** Prometheus stores data locally on disk in its custom TSDB format. Data is compressed (delta-of-delta + XOR encoding, similar to Facebook Gorilla paper). Default retention: 15 days.

**PromQL Examples:**
```promql
# Request rate per second over last 5 minutes
rate(http_requests_total[5m])

# 99th percentile latency
histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, service))

# Error rate percentage
100 * rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m])

# Memory usage above 80%
(node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes) / node_memory_MemTotal_bytes > 0.8
```

**Federation & Thanos/Cortex for scale:**
Single Prometheus is limited to one machine's disk. For multi-cluster, long-term retention:
- **Thanos:** Sidecar uploads TSDB blocks to object storage (S3/GCS). Query layer fans out across stores. Supports unlimited retention.
- **Cortex/Mimir:** Horizontally scalable, multi-tenant Prometheus-compatible backend. Splits ingestion, storage, and query into independent services.

### Graphite

Older push-based metrics system (pre-Prometheus). Still widely used.

**Components:**
- **Carbon:** Listens for metrics (plaintext protocol: `<metric> <value> <timestamp>`)
- **Whisper:** Round-robin database files (fixed-size, like RRDtool) stored per metric
- **Graphite-web:** Query API and rendering

**Limitations vs Prometheus:**
- No label/dimension support (metric names encode dimensions: `servers.web01.cpu.user`)
- Whisper files: fixed retention with aggregation (data gets "rolled up" and precision is lost)
- No alerting built in

---

## Elasticsearch Architecture

### What Is Elasticsearch?

Elasticsearch is a distributed search and analytics engine built on Apache Lucene. It stores documents as JSON and provides near-real-time full-text search, structured queries, and aggregations.

### Index, Shards, and Replicas

**Index:** A collection of documents with similar characteristics (like a database table). Example: `logs-2024.01.15`.

**Shard:** An index is divided into N primary shards. Each shard is a self-contained Lucene index. Sharding enables:
- Parallelism: queries run on all shards simultaneously
- Scale: shards distributed across data nodes

**Replica shard:** A copy of a primary shard. Replicas provide:
- High availability: if a node holding a primary fails, a replica is promoted
- Read scalability: queries can be served by replicas, increasing throughput

**Choosing shard count:**
- Rule of thumb: 10-50 GB per shard
- Too many small shards: overhead per shard (heap usage, file handles)
- Too few large shards: slow rebalancing, poor parallelism
- Cannot change primary shard count after index creation (must reindex)

**Example:** 1TB of log data, 20GB per shard target → 50 primary shards. With 1 replica → 100 total shards.

### Inverted Index

The core data structure for full-text search. For each term in the corpus, the inverted index stores the list of documents containing that term.

**Example documents:**
```
doc1: "The quick brown fox"
doc2: "The quick brown dog"
doc3: "The lazy brown fox"
```

**Inverted index:**
```
"brown" → [doc1, doc2, doc3]
"dog"   → [doc2]
"fox"   → [doc1, doc3]
"lazy"  → [doc3]
"quick" → [doc1, doc2]
"the"   → [doc1, doc2, doc3]
```

Searching for "quick fox" becomes: `intersect([doc1, doc2], [doc1, doc3])` → `doc1`.

**Term frequencies and TF-IDF/BM25:** The index also stores term frequency (how many times a term appears in a doc) and document frequency (how many docs contain the term). Elasticsearch uses BM25 (Best Match 25) for relevance scoring.

**Field data types:**
- `text`: tokenized, analyzed, stored in inverted index
- `keyword`: not tokenized, stored as-is, used for exact match, aggregations, sorting
- `date`: stored as epoch milliseconds, enables range queries and date math
- `integer`/`long`/`float`: numeric range queries
- `geo_point`: latitude/longitude, enables geo distance and bounding box queries

### Segments

A Lucene index (= one Elasticsearch shard) consists of **segments** — immutable files on disk. Each segment is itself a mini inverted index.

**Write path:**
1. Documents are written to an in-memory buffer
2. A **refresh** (default every 1 second) converts the in-memory buffer to a new segment → documents become searchable
3. A **flush** writes segments and translog to disk, clears translog
4. **Merge:** Background process merges small segments into larger ones (reduces segment count, reclaims deleted document space)

**Translog:** Write-ahead log that records every indexing operation before it's flushed to Lucene. Ensures durability — on crash, translog is replayed.

**Refresh interval:** Setting `index.refresh_interval` to `30s` or `-1` (disable) during bulk indexing dramatically increases throughput at the cost of search latency.

**Segment merge:**
- Merging is I/O and CPU intensive
- Force merge (`POST /index/_forcemerge?max_num_segments=1`) on read-only indices reduces segment count to 1 → faster queries
- Do not force merge actively written indices

### Document Routing

Each document is routed to a primary shard using:
```
shard = hash(_routing) % number_of_primary_shards
```
Default `_routing` = document `_id`. Custom routing enables co-locating related documents on the same shard (e.g., route all user-X documents to the same shard for efficient user-centric queries).

### Replication and Consistency

**Write:** Client writes to primary shard → primary forwards to replicas → responds to client after all in-sync replicas acknowledge (default `wait_for_active_shards=1` = only primary)

**Read:** Client can read from primary or any replica (round-robin). This provides read scalability but risks reading stale data if replication lag exists.

---

## Time-Based Querying in Elasticsearch

### Time-Based Indices

For log and metrics data, create one index per time period:
- Daily: `logs-2024.01.15`, `logs-2024.01.16`
- Weekly or monthly for lower volume data

**Benefits:**
- Delete old data by deleting the entire index (O(1)) vs. deleting documents (slow, leaves tombstones)
- Query optimization: skip indices outside the time range entirely
- Different settings per age: hot indices on fast SSDs, warm indices on HDDs

**Index aliases:** Use an alias like `logs` pointing to the current write index. Applications write to `logs` alias, query against `logs-*` pattern or date-range filtered alias.

### Index Lifecycle Management (ILM)

ILM automates index management:

```
HOT phase:
  - rollover when: max_age=1d OR max_size=50GB OR max_docs=100M
  - priority: 100 (fastest hardware)

WARM phase (after 7 days):
  - replicas: 1 → 0 (read only, no need for HA on old data)
  - shrink: reduce shard count
  - forcemerge: 1 segment per shard
  - priority: 50

COLD phase (after 30 days):
  - freeze index (minimize heap usage)
  - searchable snapshots (data on object storage, read on demand)

DELETE phase (after 90 days):
  - delete index
```

**Rollover API:** Creates a new index when the current one exceeds thresholds, updates the write alias to point to the new index.

### Date Math in Queries

```json
{
  "query": {
    "range": {
      "@timestamp": {
        "gte": "now-24h/h",
        "lt": "now/h",
        "format": "epoch_millis"
      }
    }
  }
}
```

`now-24h/h` = 24 hours ago, rounded down to the hour. Rounding enables query caching.

---

## Elasticsearch Aggregations

### Types of Aggregations

**Bucket Aggregations:** Group documents into buckets based on field values.

- `terms`: Group by field value (top N values). E.g., top 10 error types.
- `date_histogram`: Group by time intervals. E.g., count per hour.
- `range`: Group by numeric ranges.
- `filter`/`filters`: Apply a query to create a bucket.
- `nested`: Aggregate on nested objects.
- `geo_distance`: Group by distance from a geo point.

**Metric Aggregations:** Compute numeric statistics within a bucket.

- `avg`, `sum`, `min`, `max`
- `stats`: Computes count, min, max, avg, sum in one pass
- `extended_stats`: Adds std deviation, variance, sum of squares
- `percentiles`: Computes approximate percentiles using TDigest
- `cardinality`: Approximate unique count using HyperLogLog

**Pipeline Aggregations:** Compute metrics from the results of other aggregations.

- `derivative`: Rate of change between buckets
- `moving_avg`: Smoothed trend line
- `bucket_script`: Arbitrary math across bucket values
- `cumulative_sum`: Running total
- `max_bucket`: Find the bucket with the highest metric value

### Nested Aggregation Example

Count requests per status code per service per hour:

```json
{
  "aggs": {
    "per_hour": {
      "date_histogram": {
        "field": "@timestamp",
        "calendar_interval": "1h"
      },
      "aggs": {
        "per_service": {
          "terms": { "field": "service.keyword", "size": 20 },
          "aggs": {
            "per_status": {
              "terms": { "field": "status_code", "size": 10 }
            },
            "p99_latency": {
              "percentiles": {
                "field": "latency_ms",
                "percents": [50, 95, 99]
              }
            }
          }
        }
      }
    }
  }
}
```

**Performance considerations:**
- `terms` aggregation loads field data into the JVM heap (`fielddata` for text, doc values for keyword)
- Use `keyword` fields for aggregations, not `text`
- Limit `size` in terms aggregations — requesting top 10000 is expensive
- Doc values (column-oriented on-disk storage) enable efficient aggregations without heap loading

---

## The Three Pillars of Observability

### Logs vs Metrics vs Traces

| Dimension | Logs | Metrics | Traces |
|-----------|------|---------|--------|
| **What** | Discrete events with context | Numeric measurements over time | Request flows across services |
| **Cardinality** | Unlimited (per request) | Low-medium (per label combination) | One per sampled request |
| **Granularity** | Per-event | Per-scrape interval (15s) | Per request |
| **Storage** | High (GB-TB/day) | Low (MB-GB/day) | Medium (depends on sampling) |
| **Query** | Full-text search | Time-series math | Graph traversal |
| **Use case** | Debug specific failures | Monitor system health trends | Understand distributed latency |
| **Tools** | ELK, Splunk, Loki | Prometheus, Graphite, Datadog | Jaeger, Zipkin, Tempo |

### When to Use Which

**Logs:** "What exactly happened during this failed request at 10:23:45?"
- Best for: debugging specific incidents, compliance audit trails, error messages with context

**Metrics:** "Is my service healthy right now? What's the P99 latency trend over the last week?"
- Best for: alerting, dashboards, capacity planning, SLA monitoring

**Traces:** "Which service call is causing the 3-second latency spike? What's the dependency chain?"
- Best for: latency analysis, finding bottlenecks across microservices, understanding request fan-out

### Correlating the Three Pillars

Modern observability platforms connect all three:
- Logs include `trace_id` → jump from a log line to the full trace
- Traces include service name + time → jump from a slow span to service metrics at that time
- Metrics anomaly → drill into traces for that service during the anomaly window → find the specific log error

**Exemplars:** Prometheus supports exemplars — attaching a trace ID to a histogram observation. When viewing a P99 spike in Grafana, you can click through to the specific trace that was P99.

### The Cardinality Problem

High-cardinality labels destroy metrics systems:
- Bad: `http_requests_total{user_id="123456"}` — millions of unique label values → millions of time series
- Bad: `http_requests_total{url="/api/users/123456"}` — unique URLs per request

**Rule:** Only use labels with bounded cardinality (status code, method, service name, region). Use logs for high-cardinality data (user IDs, request IDs, specific URLs).

---

## Key Takeaways

1. **Use histograms for latency metrics, not summaries**, when you have multiple service instances — histograms are aggregatable across instances; summaries are not.

2. **Pull (Prometheus) beats push for long-running services in Kubernetes** — scrape failures double as health checks. Use Pushgateway only for short-lived batch jobs.

3. **Elasticsearch's inverted index makes full-text search fast** but aggregations require doc values (column-oriented storage). Always use `keyword` type for fields used in aggregations or sorting.

4. **The refresh interval is the latency/throughput tradeoff knob in Elasticsearch** — default 1s for near-real-time search. Set to 30s or disable during bulk indexing for maximum ingest throughput.

5. **Segments are immutable; merging is the maintenance cost** — force merge to 1 segment on read-only (time-rotated) indices to maximize query performance.

6. **ILM is not optional for log indices** — without automated hot→warm→cold→delete transitions, your cluster will fill up and your shard count will balloon.

7. **Cardinality kills metrics systems** — label values must be bounded. User IDs, request IDs, and full URLs must never be label values. Put high-cardinality data in logs.

8. **Exemplars bridge metrics and traces** — a P99 spike in Prometheus with exemplars lets you immediately find the specific trace that was slow, without guessing.

9. **Prometheus + Thanos is the standard pattern for multi-cluster, long-term metrics** — Prometheus handles real-time scraping; Thanos handles unlimited retention and cross-cluster queries.

10. **The three pillars are complements, not substitutes** — production systems need all three. Logs give context, metrics give trends, traces give distributed causality.
