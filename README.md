# System Design Notes

Comprehensive system design reference notes deep-diving every resource from the [InterviewReady/system-design-resources](https://github.com/InterviewReady/system-design-resources) repository. Each file covers key concepts, architecture, how it works, tradeoffs, and interview takeaways — sourced from real engineering blog posts and papers at Netflix, Uber, Google, Facebook, LinkedIn, Airbnb, and more.

---

## Repository Structure

```
system-design-notes/
├── databases/
│   ├── nosql-internals.md
│   ├── nosql-algorithms.md
│   ├── database-replication.md
│   ├── time-series-databases.md
│   ├── distributed-consensus.md
│   └── distributed-transactions.md
├── infrastructure/
│   ├── load-balancing.md
│   ├── cluster-workflow-management.md
│   ├── containers-docker.md
│   ├── service-mesh.md
│   ├── single-point-of-failure.md
│   └── capacity-estimation.md
├── messaging-and-streaming/
│   ├── message-queues.md
│   ├── publisher-subscriber.md
│   ├── event-driven-architecture.md
│   ├── real-time-stream-processing.md
│   └── batch-processing.md
├── application-design/
│   ├── software-architectures.md
│   ├── microservices.md
│   ├── api-design.md
│   ├── caching.md
│   ├── rate-limiting.md
│   └── authorization.md
├── observability-and-networking/
│   ├── distributed-logging.md
│   ├── metrics-and-search.md
│   ├── alerts-anomaly-detection.md
│   ├── network-protocols.md
│   └── location-based-services.md
├── storage-and-cdn/
│   ├── distributed-file-system.md
│   ├── cdn.md
│   ├── redis-in-memory.md
│   └── video-processing.md
└── practical-design/
    ├── youtube-architecture.md
    ├── google-docs-collaboration.md
    └── testing-distributed-systems.md
```

---

## Databases

| File | Topics Covered |
|---|---|
| [nosql-internals.md](databases/nosql-internals.md) | Cassandra ring architecture, vnodes, gossip, tunable consistency, SSTables; Google BigTable tablets, GFS storage; Amazon Dynamo consistent hashing, vector clocks, sloppy quorum, Merkle trees |
| [nosql-algorithms.md](databases/nosql-algorithms.md) | HyperLogLog probabilistic cardinality; LSM Tree WAL/MemTable/SSTable/compaction; SSTable compaction strategies (STCS, LCS, TWCS); Cassandra indexing, materialized views |
| [database-replication.md](databases/database-replication.md) | MySQL binlog replication (SBR/RBR/mixed, GTID); Netflix DBLog CDC with watermark mechanism; LinkedIn Log essay — log as universal data integration abstraction |
| [time-series-databases.md](databases/time-series-databases.md) | Facebook Gorilla delta-of-delta + XOR encoding (12x compression); Pinterest Goku hot/warm/cold tiers; Uber AresDB GPU-accelerated OLAP; TimescaleDB hypertable chunks |
| [distributed-consensus.md](databases/distributed-consensus.md) | Paxos prepare/promise/accept phases, Multi-Paxos, liveness issues; Raft leader election, log replication, Log Matching Property, split-brain prevention; Paxos vs Raft comparison |
| [distributed-transactions.md](databases/distributed-transactions.md) | Transactional Outbox pattern with CDC relay; SAGAS choreography vs orchestration, compensating transactions, ACD not ACID; 2PC internals and failure modes; 2PC vs SAGAS tradeoffs |

---

## Infrastructure

| File | Topics Covered |
|---|---|
| [load-balancing.md](infrastructure/load-balancing.md) | Consistent hashing with virtual nodes; Netflix Zuul connection churn & adaptive retries; Google Subsetting / Bandaid algorithm; LB algorithms (round robin, least connections, IP hash); sticky sessions vs stateless |
| [cluster-workflow-management.md](infrastructure/cluster-workflow-management.md) | Facebook Twine scheduler/allocator/capacity; Google Autopilot VPA autoscaling with ML; Netflix Conductor DAG workflows, worker polling, retries; Conductor vs Airflow comparison |
| [containers-docker.md](infrastructure/containers-docker.md) | Docker daemon/client/registry, namespaces, cgroups, overlay networks; CloudFlare V8 isolates vs containers; Kubernetes pods/deployments/services, QoS classes, HPA |
| [service-mesh.md](infrastructure/service-mesh.md) | Data plane vs control plane; Envoy xDS APIs, filters, clusters; Istio istiod, mTLS, VirtualService/DestinationRule, canary deployments; when to use a service mesh |
| [single-point-of-failure.md](infrastructure/single-point-of-failure.md) | Netflix active-active multi-region, Chaos Monkey, Simian Army; Shopify GeoDNS + health checks; sharding strategies (range/hash/directory), hotspot mitigations; N+1, 2N, geographic redundancy patterns |
| [capacity-estimation.md](infrastructure/capacity-estimation.md) | Jeff Dean's latency numbers; back-of-envelope framework; worked estimates for Twitter, YouTube, WhatsApp; availability nines table; common sizing patterns |

---

## Messaging & Streaming

| File | Topics Covered |
|---|---|
| [message-queues.md](messaging-and-streaming/message-queues.md) | Kafka topics/partitions/consumer groups/ISR/KRaft/log compaction; RabbitMQ AMQP exchange types; Airbnb Orpheus idempotency keys; DB-as-queue antipattern + outbox alternative |
| [publisher-subscriber.md](messaging-and-streaming/publisher-subscriber.md) | Pub-sub vs message queue; AWS SNS+SQS fan-out; async request-response with correlation IDs; backpressure (reactive streams, Kafka consumer pausing, circuit breakers) |
| [event-driven-architecture.md](messaging-and-streaming/event-driven-architecture.md) | Martin Fowler's 4 EDA patterns: event notification, event-carried state transfer, event sourcing, CQRS; tradeoffs and when to combine |
| [real-time-stream-processing.md](messaging-and-streaming/real-time-stream-processing.md) | Netflix Keystone Kafka+Flink platform; LinkedIn Brooklin heterogeneous streaming; ksqlDB stream-table duality, windows, materialized views; watermarks, late data, exactly-once semantics |
| [batch-processing.md](messaging-and-streaming/batch-processing.md) | Google MapReduce map/shuffle/reduce, data locality, fault tolerance; Hadoop HDFS/YARN architecture; Spark RDDs, DAG, narrow vs wide transformations, AQE; MapReduce vs Spark comparison |

---

## Application Design

| File | Topics Covered |
|---|---|
| [software-architectures.md](application-design/software-architectures.md) | Hexagonal architecture ports/adapters (Netflix use case); Clean Architecture dependency rule, 4 layers; CQRS command/query separation; DDD bounded contexts, aggregates, domain events |
| [microservices.md](application-design/microservices.md) | Monolith vs microservices tradeoffs; Strangler Fig migration; Circuit Breaker/Bulkhead/Sidecar/API Gateway patterns; Uber DOMA 4-layer model; nanoservices antipattern; gRPC vs REST vs messaging |
| [api-design.md](application-design/api-design.md) | REST 6 constraints, resource naming, HTTP verbs/status codes; API versioning strategies; cursor/offset/keyset pagination; idempotency keys; GraphQL vs REST vs gRPC matrix; Airbnb IDL lessons |
| [caching.md](application-design/caching.md) | Cache-aside, write-through, write-behind, read-through patterns; LRU/LFU/ARC eviction; cache stampede + 3 solutions; Hazelcast near-cache; Uber CacheFront 40M RPS integrated cache |
| [rate-limiting.md](application-design/rate-limiting.md) | Token bucket, leaky bucket, fixed window, sliding window log, sliding window counter; Circuit Breaker CLOSED/OPEN/HALF-OPEN states; Uber GCRA with Redis Lua distributed implementation |
| [authorization.md](application-design/authorization.md) | RBAC, ABAC (Rego/XACML policies), ReBAC/Zanzibar tuples/userset rewrites/OpenFGA; OAuth 2.0 Authorization Code + PKCE; JWT claims/signing/security pitfalls; Cerbos policy-as-code; Zero Trust |

---

## Observability & Networking

| File | Topics Covered |
|---|---|
| [distributed-logging.md](observability-and-networking/distributed-logging.md) | Structured logging, Fluentd/Logstash pipelines, Kafka as log buffer; Uber Jaeger spans/traces/baggage, sampling strategies; Pinterest Singer checkpointing + exactly-once; ELK stack with ILM |
| [metrics-and-search.md](observability-and-networking/metrics-and-search.md) | Prometheus 4 metric types, PromQL, Thanos/Cortex; push vs pull tradeoffs; Elasticsearch inverted index, shards/segments/refresh/flush; time-based indices + ILM phases; 3 pillars of observability |
| [alerts-anomaly-detection.md](observability-and-networking/alerts-anomaly-detection.md) | Alertmanager routing tree (inhibition, silencing, grouping); Isolation Forest path-length anomaly scoring; Uber Argos root cause correlation; LinkedIn ThirdEye contribution analysis; Z-score, EMA, ARIMA, STL |
| [network-protocols.md](observability-and-networking/network-protocols.md) | HTTP/1.1 HOL blocking; HTTP/2 multiplexing, HPACK, server push; HTTP/3+QUIC UDP, connection migration, 0-RTT; WebSockets upgrade + Redis pub-sub scaling; WebRTC ICE/STUN/TURN/SDP; TCP congestion control |
| [location-based-services.md](observability-and-networking/location-based-services.md) | Geohashing base32 encoding, neighbor queries, edge problem; Google S2 Hilbert curve, cell hierarchy, region covering API; Quadtrees, R-Trees; Uber dispatch, PostGIS GIST index, Redis GEO |

---

## Storage & CDN

| File | Topics Covered |
|---|---|
| [distributed-file-system.md](storage-and-cdn/distributed-file-system.md) | GFS/HDFS master-chunk architecture, rack awareness, HDFS HA with QJM; Ceph RADOS/CRUSH/OSDs/placement groups; S3 strong consistency, multipart upload, storage classes, S3 Select; object vs block vs file storage |
| [cdn.md](storage-and-cdn/cdn.md) | CDN PoPs, anycast/BGP routing; pull vs push CDN; Cache-Control header reference; surrogate keys/cache tags; CloudFront behaviors/OAC/Lambda@Edge/signed URLs; ESI, stale-while-revalidate, DDoS mitigation |
| [redis-in-memory.md](storage-and-cdn/redis-in-memory.md) | All 9 Redis data structures with commands; RDB/AOF/hybrid persistence tradeoffs; Redis Cluster hash slots 0-16383, MOVED vs ASK; Sentinel quorum + failover; distributed locks with Lua scripts |
| [video-processing.md](storage-and-cdn/video-processing.md) | Ingest→transcode→package→deliver pipeline; I/P/B frames, GOP, H.264/H.265/AV1/VP9; HLS/DASH/CMAF ABR streaming; Netflix per-title + shot-based encoding; VMAF quality metric; film grain synthesis |

---

## Practical Design

| File | Topics Covered |
|---|---|
| [youtube-architecture.md](practical-design/youtube-architecture.md) | Chunked upload, Content ID, transcoding queue; Vitess VTGate/VTTablet connection pooling + resharding; Google GGC CDN; fan-out on write, approximate counters, stateless services |
| [google-docs-collaboration.md](practical-design/google-docs-collaboration.md) | Operational Transformation IT/ET functions, CP1/CP2 properties, Jupiter protocol; CRDTs (RGA, LSEQ, Automerge, Yjs); state-based vs op-based CRDTs; Google Docs real-time sync, cursor sharing, offline support |
| [testing-distributed-systems.md](practical-design/testing-distributed-systems.md) | TLA+ state machines, safety vs liveness, TLC model checking, Amazon's use; Jepsen generators/nemeses/checkers, Knossos linearizability, real bugs found; DST FoundationDB seed reproducibility; Chaos Engineering steady state hypothesis; QuickCheck shrinking |

---

## Recommended Books & Resources

- **[Designing Data-Intensive Applications](https://amzn.to/3SyNAOy)** — Martin Kleppmann — the definitive reference book
- **[InterviewReady Videos](https://interviewready.io)** — video courses by the repo authors
- **[System Design Online Judge](https://interviewready.io/question-list/system-design-judge)** — practice problems
- **[Engineering Whitepapers](https://interviewready.io/blog/white-papers-worth-reading-for-software-engineers)** — curated must-read papers

---

## How to Use These Notes

1. **Before an interview**: Read the Key Takeaways section at the bottom of each relevant file
2. **Deep study**: Work through each `##` section end-to-end with the linked source material
3. **Practice**: After reading a topic, sketch the architecture from memory, then verify

> Source: All notes derived from [InterviewReady/system-design-resources](https://github.com/InterviewReady/system-design-resources)
