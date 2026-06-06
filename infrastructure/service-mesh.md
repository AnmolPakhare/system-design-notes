# Service Mesh

A service mesh is a dedicated infrastructure layer for handling service-to-service communication within a microservices architecture. It provides traffic management, observability, and security capabilities transparently, without requiring application code changes. As microservice counts grow from tens to hundreds, managing inter-service communication in application code becomes untenable — the service mesh offloads this complexity to the infrastructure layer.

---

## Service Mesh Concepts

### The Problem Service Meshes Solve
In a monolith, function calls are direct in-process calls with no network overhead. In microservices, every inter-service call is a network call with:
- **Reliability concerns**: network partitions, timeouts, retries, circuit breaking.
- **Observability gaps**: distributed traces, request logs, and latency metrics must be collected consistently across dozens of services written in different languages by different teams.
- **Security requirements**: mTLS between services, service identity, authorization policies.
- **Traffic management**: canary deployments, A/B testing, load balancing, fault injection for testing.

Without a service mesh, each development team must implement retry logic, timeout handling, circuit breakers, and mutual TLS independently in their service code — in Python, Go, Java, Node.js. Code duplication, inconsistency, and divergence are inevitable.

### Data Plane vs. Control Plane
This is the fundamental architectural division of a service mesh.

#### Data Plane
- The data plane consists of lightweight **proxy processes** (sidecars) that intercept and handle all network traffic going into and out of each service instance.
- The data plane does the actual work: routing packets, enforcing policies, collecting telemetry, terminating TLS.
- At any given moment, the data plane is handling millions of requests per second.
- Must be **extremely high-performance and low-latency** — typically implemented in C++ (Envoy).
- Examples: Envoy, NGINX, HAProxy used as sidecars.

#### Control Plane
- The control plane is the management layer. It does NOT handle actual traffic.
- Responsibilities:
  - Distributing configuration to all data plane proxies (routing rules, load balancing policies, TLS certificates).
  - Service discovery: maintaining a current registry of all service instances and their health status.
  - Policy enforcement: defining and distributing access control policies.
  - Certificate authority: issuing and rotating TLS certificates for service identity.
- Must be **eventually consistent and highly available** but latency is less critical.
- Examples: Istio Pilot, Consul, Linkerd's control plane.

### Sidecar Proxy Pattern
- Every service instance (pod in Kubernetes) runs alongside a proxy container — the sidecar.
- All inbound and outbound traffic is intercepted by the sidecar. The application process never communicates directly with the network.
- In Kubernetes: achieved via an init container that modifies iptables rules to redirect all traffic through the sidecar port. The application container is unaware of this interception.
- The sidecar and application container share the same pod network namespace (same IP), which is what makes transparent interception possible.

#### Sidecar Injection
- In Istio, sidecars are injected automatically via a Kubernetes **MutatingAdmissionWebhook**.
- When a pod is created in a namespace labeled `istio-injection: enabled`, Kubernetes calls Istio's webhook before creating the pod.
- The webhook modifies the pod spec to add:
  - The Envoy sidecar container.
  - The `istio-init` init container (sets up iptables redirect rules).
- The developer never writes Envoy configuration — it's injected automatically.

---

## Envoy Proxy

### Overview
Envoy is a high-performance open-source L7 proxy originally built by Lyft, now a graduated CNCF project. It is written in C++ and designed for cloud-native microservice environments. Envoy is the de facto data plane for Istio, and is also used standalone (at Lyft, Airbnb, Netflix, etc.).

### Architecture

#### Listeners
- A **listener** is a named network location (IP + port) that Envoy accepts connections on.
- Each listener has a chain of **filters** that process the connection.
- Example: a listener on port 15001 accepts all outbound traffic from the application container.

#### Filter Chains
- Filters are the processing pipeline for network traffic.
- **Network filters** (L4): operate on raw bytes. Examples: `tcp_proxy` (TCP proxying), `http_connection_manager` (HTTP/1.1 and HTTP/2 parsing).
- **HTTP filters** (L7): operate on parsed HTTP requests/responses. Applied after the HTTP connection manager decodes the HTTP stream. Examples:
  - `router`: applies routing rules to forward requests to upstream clusters.
  - `jwt_authn`: validates JWT tokens.
  - `ext_authz`: calls an external authorization service.
  - `fault`: injects delays/errors for chaos testing.
  - `ratelimit`: enforces rate limits via an external rate limit service.
  - `lua`: runs inline Lua scripts for custom logic.

#### Clusters
- A **cluster** represents an upstream service — a group of backends that Envoy can route traffic to.
- Each cluster has: discovery type (static list, DNS, EDS), load balancing policy, health check configuration, circuit breaker thresholds.
- **Service discovery types**:
  - `STATIC`: hardcoded IP list.
  - `STRICT_DNS`: resolves DNS periodically.
  - `EDS` (Endpoint Discovery Service): dynamic — the control plane pushes endpoint updates via xDS API.

#### Routes
- Route configuration maps incoming requests to upstream clusters.
- Matching can be on: virtual host (HTTP `Host` header), URL path (prefix, exact, regex), HTTP headers, query parameters.
- Route actions: forward to a cluster, redirect, return direct response.
- Route modifiers: request/response header manipulation, retry policy, timeout, traffic splitting (send X% to cluster A, Y% to cluster B).

### xDS APIs
- Envoy's control plane integration uses the **xDS protocol** — a family of discovery service APIs over gRPC.
- `LDS` (Listener Discovery Service): pushes listener configuration.
- `RDS` (Route Discovery Service): pushes route configuration.
- `CDS` (Cluster Discovery Service): pushes cluster (upstream service) configuration.
- `EDS` (Endpoint Discovery Service): pushes endpoint (individual backend IP/port) updates.
- `SDS` (Secret Discovery Service): pushes TLS certificates and private keys securely.
- Collectively abbreviated as **xDS**. Any control plane that implements xDS can configure any Envoy instance.
- **Delta xDS**: Instead of sending full state on every update, delta xDS sends only changed resources. Critical for large clusters with thousands of Envoy instances where full state pushes would generate enormous traffic.

### Upstream vs. Downstream
- **Downstream**: the client connection — traffic coming into Envoy from callers.
- **Upstream**: the server connection — traffic Envoy forwards to backend services.
- Envoy manages both sides: it terminates the downstream connection, applies filters, makes load balancing decisions, and opens/reuses an upstream connection to the selected backend.

### Health Checking
- **Active health checks**: Envoy periodically sends health check requests (HTTP, TCP, gRPC) to upstream endpoints. Unhealthy endpoints are removed from the load balancing pool.
- **Passive health checking (outlier detection)**: Envoy tracks response codes and latencies from upstream responses. Endpoints that frequently return 5xx errors or have high latency are automatically ejected from the pool for a configurable period (exponential backoff). This is passive circuit breaking without explicit health check requests.

### Circuit Breaking in Envoy
- Envoy implements circuit breaking at the cluster level via configurable thresholds:
  - `max_connections`: maximum TCP connections to all endpoints in the cluster.
  - `max_pending_requests`: maximum queued HTTP requests waiting for a connection.
  - `max_requests`: maximum concurrent HTTP/2 requests.
  - `max_retries`: maximum concurrent retries.
- When any threshold is exceeded, Envoy immediately returns a 503 to the caller (fail fast) rather than allowing requests to pile up.

---

## Istio

### Overview
Istio is the most widely deployed open-source service mesh. It uses Envoy as its data plane and provides a comprehensive control plane with traffic management, security, and observability capabilities for Kubernetes workloads.

### Control Plane Components

#### Pilot (now called istiod)
- The core control plane component in modern Istio (Istiod consolidates all control plane components since Istio 1.5).
- Responsibilities:
  - **Service discovery**: watches the Kubernetes API for Service and Endpoint changes.
  - **Configuration translation**: converts Istio custom resources (VirtualService, DestinationRule, etc.) into Envoy xDS configuration.
  - **xDS serving**: pushes updated configuration to all Envoy sidecars via gRPC streams.
- Pilot ensures all Envoy proxies have a consistent, up-to-date view of the service topology and routing rules.

#### Citadel (now part of istiod)
- **Certificate Authority** for the service mesh.
- Issues X.509 certificates to each service identity (in Kubernetes: tied to the pod's ServiceAccount).
- Service identity is based on SPIFFE (Secure Production Identity Framework For Everyone) standard: `spiffe://<trust-domain>/ns/<namespace>/sa/<serviceaccount>`.
- **Certificate rotation**: Citadel automatically rotates certificates before expiry, pushing new certs to sidecars via SDS (Secret Discovery Service). Zero-downtime cert rotation.
- Enables **Workload Identity**: instead of relying on network identity (IP address), services prove identity via cryptographic certificates.

#### Galley (now part of istiod)
- Configuration validation and distribution.
- Validates Istio custom resources before they take effect, providing early feedback to operators.
- In modern Istiod, Galley's functionality is integrated into the main istiod binary.

### mTLS (Mutual TLS)
- In standard TLS, only the server authenticates to the client.
- In **mTLS**, both sides authenticate: the server presents its certificate and the client presents its certificate.
- Istio automates mTLS between all services:
  - Each sidecar terminates incoming mTLS connections.
  - Each sidecar initiates mTLS connections to upstream services.
  - The application containers communicate in plaintext with their sidecars (localhost connection, trusted).
- **PERMISSIVE mode**: accepts both mTLS and plaintext traffic. Used during migration.
- **STRICT mode**: only mTLS accepted. Full zero-trust enforcement.
- Benefits: encrypted service-to-service traffic, service identity verification, enables authorization policies based on service identity.

### Traffic Management — Istio Custom Resources

#### VirtualService
- Defines routing rules for traffic destined for a service.
- Example capabilities:
  - Route 90% of traffic to `v1` of a service and 10% to `v2` (canary deployment).
  - Route requests with header `x-user-type: premium` to a premium backend.
  - Inject a 2-second delay on 10% of requests (chaos testing).
  - Rewrite URL paths.
  - Set timeouts and retry policies.

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts:
  - reviews
  http:
  - match:
    - headers:
        x-user: {exact: "test-user"}
    route:
    - destination:
        host: reviews
        subset: v3
  - route:
    - destination:
        host: reviews
        subset: v1
      weight: 90
    - destination:
        host: reviews
        subset: v2
      weight: 10
```

#### DestinationRule
- Defines policies applied to traffic **after** routing decisions have been made.
- Configures: load balancing policy (round robin, random, consistent hash), circuit breaker thresholds, TLS settings for upstream connections, subsets (pod label selectors for versioned routing).

#### Gateway
- Configures the ingress/egress gateway (a dedicated Envoy instance at the mesh boundary, not a sidecar).
- Controls what external traffic enters the mesh and what internal traffic exits.

### Circuit Breaking in Istio
Configured via `DestinationRule`:
```yaml
trafficPolicy:
  connectionPool:
    tcp:
      maxConnections: 100
    http:
      http1MaxPendingRequests: 100
      http2MaxRequests: 1000
  outlierDetection:
    consecutive5xxErrors: 5
    interval: 10s
    baseEjectionTime: 30s
    maxEjectionPercent: 50
```
- `outlierDetection`: if a backend returns 5 consecutive 5xx errors within a 10s window, eject it from the load balancing pool for 30s. The ejection time doubles on subsequent ejections (exponential backoff).

### Traffic Shifting for Canary Deployments
1. Deploy `v2` of the service alongside `v1`. Both exposed under the same Kubernetes Service.
2. Create a `DestinationRule` with subsets for `v1` (pods with label `version: v1`) and `v2`.
3. Create a `VirtualService` routing 95% to `v1`, 5% to `v2`.
4. Monitor error rates and latency for `v2` traffic.
5. Gradually shift weight: 90/10, 80/20, ... 0/100.
6. Remove `v1` deployment when satisfied.

### Observability
Istio automatically generates telemetry for all mesh traffic without application code changes:
- **Metrics**: Prometheus metrics for request count, error rate, latency (p50/p95/p99) per source/destination service pair. Visualized in Grafana.
- **Distributed Tracing**: Sidecar propagates trace context headers (B3 format, W3C TraceContext). Traces sent to Jaeger or Zipkin. Requires applications to propagate headers (pass them through), but not to create spans.
- **Access Logs**: Per-request logs with full request metadata (source service, destination, HTTP method, status code, latency, trace ID).
- **Service Graph**: Tools like Kiali visualize the service topology and health as a graph, showing which services call which, and error/latency rates on each edge.

---

## When to Use a Service Mesh

### Use Cases That Justify a Service Mesh
1. **Many services (20+) in multiple languages**: Cross-cutting concerns (retries, mTLS, observability) cannot be implemented consistently in each service's codebase.
2. **Security requirement for zero-trust networking**: mTLS between all services, service identity-based authorization.
3. **Complex traffic management needs**: canary deployments, A/B testing, traffic mirroring for testing, blue-green deployments.
4. **Debugging distributed failures**: Distributed tracing and per-service error rate metrics are invaluable.
5. **Compliance requirements**: Encryption in transit between all services, audit trails.

### When NOT to Use a Service Mesh
1. **Small number of services (< 10)**: The operational overhead of running Istio outweighs the benefits.
2. **Single-language shop**: Language-specific libraries (e.g., Resilience4j for Java, go-kit for Go) may provide sufficient capabilities with less infrastructure complexity.
3. **Performance-critical workloads**: Every request passes through two Envoy proxies (source sidecar + destination sidecar) adding ~1-3ms latency. For sub-millisecond latency requirements, this may be unacceptable.
4. **Teams without Kubernetes expertise**: Service meshes add significant operational complexity (new CRDs, debugging proxy issues, certificate management).
5. **Simple internal tooling**: If all services are in the same team's control and security requirements are low, a service mesh may be overkill.

### Operational Complexity Costs
- Learning curve: xDS, Envoy filter chains, Istio CRDs are complex.
- Debugging: when something goes wrong, is it the application, the sidecar, the Istio control plane, or the Kubernetes network plugin?
- Resource overhead: each Envoy sidecar consumes ~50-100 MB memory and ~0.1 CPU cores. In a cluster with 1000 pods, that's 50-100 GB extra RAM and 100 CPU cores for sidecars.
- Certificate management: while Citadel automates this, certificate issues can cause widespread service outages.

### Alternatives to Consider
- **eBPF-based meshes** (Cilium): use Linux kernel's eBPF to implement L4/L7 policies without sidecars. Lower overhead, no sidecar injection, but less L7 feature support.
- **Application libraries**: Finagle (Twitter/Scala), Hystrix/Resilience4j (Java), Envoy as edge proxy only (not per-service sidecar).
- **API Gateway only**: If you only need ingress traffic management, an API gateway (Kong, AWS API Gateway) without a full mesh may suffice.

---

## Key Takeaways

1. **Data plane handles traffic; control plane handles configuration** — this separation is what allows service meshes to scale to thousands of services without a central bottleneck.
2. **Envoy's xDS API is the key abstraction** — any control plane that speaks xDS can program Envoy. This is why Istio, Consul, and others can all use Envoy as the data plane.
3. **mTLS in Istio is transparent to applications** — the sidecar handles TLS; apps talk plaintext to localhost. Zero code changes needed.
4. **Circuit breaking in Envoy is at the cluster level**: connection pools and outlier detection protect services from cascade failures without application changes.
5. **Canary deployments with Istio are traffic-split based, not infrastructure-based**: you don't need separate load balancers for v1 and v2 — just weight the VirtualService.
6. **Service meshes are not free**: expect 1-3ms added latency, ~100MB RAM per pod for sidecars, and significant operational complexity. Justify the cost against the benefits.
7. **For most teams: start without a mesh**, add one when you have clear, specific pain points (mTLS compliance requirement, canary deployment need, distributed tracing gap) rather than preemptively.
