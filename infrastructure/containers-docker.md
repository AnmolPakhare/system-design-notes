# Containers and Docker

Containers are a form of operating system-level virtualization that allows multiple isolated user-space instances to share a single OS kernel. Docker popularized containers by providing a standardized toolchain for building, distributing, and running them. This document covers Docker's architecture in depth, CloudFlare's approach to serverless edge computing using V8 isolates, and Kubernetes as the dominant container orchestration platform.

---

## Docker Architecture

### High-Level Overview
Docker uses a **client-server architecture**:
- **Docker Client** (`docker` CLI or Docker Desktop): The user-facing tool. Sends commands via the Docker API.
- **Docker Daemon** (`dockerd`): The server-side process that actually manages containers, images, networks, and volumes.
- **Docker Registry**: A storage and distribution service for Docker images (Docker Hub, Amazon ECR, Google Artifact Registry, self-hosted).

These three components can run on the same machine (typical developer setup) or on separate machines (production: client on your laptop, daemon on a remote VM, registry in the cloud).

### Docker Daemon (`dockerd`)
- Runs as a background service on the host OS.
- Listens on a Unix socket (`/var/run/docker.sock`) by default. Can also be configured to listen on a TCP socket (for remote access).
- Responsibilities:
  - Building images from Dockerfiles.
  - Pulling/pushing images from/to registries.
  - Creating, starting, stopping, and deleting containers.
  - Managing volumes, networks, and plugins.
- The daemon delegates low-level container operations to `containerd` (which delegates further to `runc`).

### Containerd and runc
- Docker's architecture has been modularized over time:
  - `dockerd` is the high-level management layer.
  - `containerd` is the container runtime (manages container lifecycle, image storage, snapshotting).
  - `runc` is the OCI-compliant low-level runtime (actually calls Linux kernel APIs to create namespaces, cgroups, etc.).
- This separation matters for Kubernetes: Kubernetes communicates with `containerd` directly (via CRI — Container Runtime Interface), bypassing `dockerd`. Docker itself is no longer required on Kubernetes nodes.

### Docker Images
- An image is a **read-only, layered filesystem snapshot** that contains everything needed to run an application: OS base, runtime, libraries, application code, config.
- Images are built as a stack of **layers**, each layer representing a filesystem change (a set of files added, modified, or deleted).
- Layers are immutable and content-addressed (identified by SHA256 hash of their content).
- **Copy-on-Write (CoW)**: When a container starts, Docker creates a thin writable layer on top of the image layers. All writes go to this writable layer; the image layers below remain unmodified. Multiple containers can share the same image layers, saving disk space.

#### Dockerfile and Layer Caching
- Each instruction in a Dockerfile creates a layer: `FROM`, `RUN`, `COPY`, `ADD`, `ENV`, `EXPOSE`.
- Docker caches layers: if a layer's instruction and inputs haven't changed, the cached layer is reused during builds.
- **Best practice**: put frequently-changing instructions (e.g., `COPY . .`) at the end of the Dockerfile to maximize cache hits for slow instructions (e.g., `RUN apt-get install`).

### Containers
- A container is a **running instance of an image** — the image plus a writable CoW layer plus isolated execution context.
- Key properties:
  - **Isolated**: has its own process tree, network interfaces, filesystem mount points.
  - **Lightweight**: shares the host OS kernel — no hypervisor, no separate kernel boot. Start time is milliseconds vs. seconds for VMs.
  - **Ephemeral**: the writable layer is discarded when the container is removed. Data must be persisted to volumes for durability.

### Linux Namespaces — The Isolation Mechanism
Namespaces are the kernel feature that provides isolation. Docker uses several namespace types per container:

| Namespace | What It Isolates |
|-----------|-----------------|
| `pid` | Process IDs. Container processes have their own PID tree (container's init = PID 1). Cannot see host processes. |
| `net` | Network interfaces, routing tables, firewall rules. Container gets its own virtual network interface. |
| `mnt` | Filesystem mount points. Container has its own root filesystem. |
| `uts` | Hostname and domain name. Container can have its own hostname. |
| `ipc` | SysV IPC objects (shared memory, message queues). Container IPC is isolated from host. |
| `user` | User and group IDs. Allows container root to map to an unprivileged host user (user namespace remapping). |
| `cgroup` | cgroup hierarchy. Container sees only its own cgroup subtree. |

### cgroups — The Resource Control Mechanism
- **Control Groups (cgroups)** are the kernel feature that limits and monitors resource usage.
- Docker uses cgroups to enforce:
  - **CPU limits**: `--cpus=2.0` limits the container to 2 CPU cores worth of time.
  - **Memory limits**: `--memory=512m` limits container memory. Exceeding it triggers an OOM (Out of Memory) kill.
  - **I/O limits**: Throttle disk read/write bandwidth and IOPS.
  - **Network limits**: (via `tc` — traffic control) limit bandwidth.
- cgroups v2 (default in modern kernels) provides a unified hierarchy and improved memory accounting.

### Overlay Networks
- Docker creates virtual networks to allow containers to communicate with each other and with the outside world.
- Default network drivers:
  - **bridge**: Default for single-host setups. Creates a virtual bridge (`docker0`). Containers on the same bridge can communicate; they're NATted to the host's network for external access.
  - **host**: Container shares the host's network stack directly. No NAT — best performance, no isolation.
  - **overlay**: Multi-host networking. Creates a VXLAN-based virtual network that spans multiple Docker hosts or Swarm nodes. Used for Docker Swarm and is how containers on different machines communicate.
  - **macvlan**: Assigns a real MAC address to each container. Useful for legacy applications that expect direct L2 network access.
  - **none**: No networking. Complete network isolation.
- **Overlay network mechanics (VXLAN)**:
  - Each Docker host has a virtual tunnel endpoint (VTEP).
  - Container traffic is encapsulated in UDP packets (VXLAN header) and sent to the destination host's VTEP.
  - The destination host decapsulates the packet and delivers it to the target container.
  - This creates a flat Layer 2 network across multiple hosts.

### Volumes
- Volumes are the recommended mechanism for persisting data beyond container lifecycle.
- Types:
  - **Named volumes**: Managed by Docker, stored in `/var/lib/docker/volumes/`. Best for production data.
  - **Bind mounts**: Mount a specific host directory into the container. Good for development (mount source code into container).
  - **tmpfs mounts**: In-memory filesystem. Fast, but data lost when container stops. Good for sensitive data (secrets) or scratch space.
- Volumes can be shared between containers (multiple containers mounting the same named volume).

---

## CloudFlare Workers and Containers — V8 Isolates vs. Containers

### CloudFlare Workers (V8 Isolates)
- Workers are CloudFlare's serverless edge computing platform. Code runs at CloudFlare's 200+ PoPs (Points of Presence) globally, close to users.
- Instead of containers, Workers use **V8 isolates** — lightweight JavaScript/WebAssembly execution contexts within the V8 engine (same engine as Chrome/Node.js).

#### What Is a V8 Isolate?
- A V8 isolate is an isolated JavaScript heap and execution context.
- Multiple isolates can run in the same OS process, each with strict memory and execution isolation.
- Security: isolates share the V8 process's address space, but V8 enforces strict heap isolation between isolates. One isolate cannot access another's memory.

#### Cold Start Comparison
| | V8 Isolate (Workers) | Container (Docker) |
|---|---|---|
| Cold start time | ~0ms (sub-millisecond) | 100ms–several seconds |
| Memory overhead per instance | ~3 MB | 50–500 MB |
| Isolation mechanism | V8 heap isolation | OS namespaces + cgroups |
| Language support | JavaScript, WebAssembly (+ WASM-compiled langs) | Any language |
| Shared state | No shared state between isolates | Container can use local storage |
| Kernel access | None (sandboxed V8) | Full (within namespace) |

- Workers achieve near-zero cold start because the V8 engine is already running; creating a new isolate is just allocating a new heap — no process fork, no container image pull, no kernel namespace setup.
- This makes Workers viable for ultra-low-latency edge scenarios where a 200ms container cold start would be unacceptable.

#### CloudFlare Containers (Launched 2024)
- CloudFlare also offers container support for workloads that need full OS access, languages beyond JavaScript/WASM, or longer-running processes.
- CloudFlare Containers run at the edge like Workers but in actual container runtimes.
- Cold starts are higher than isolates but benefits are: any language, any binary, stateful file system within the container lifecycle.
- Use case split:
  - **Workers (isolates)**: Request/response handlers, auth middleware, edge caching logic, URL routing, image transformations — anything that needs sub-millisecond startup and runs < a few seconds.
  - **Containers**: AI inference, video transcoding, stateful game servers, legacy application porting — longer-running, larger workloads.

#### Tradeoffs of Isolate Model
- **Advantages**: Density (thousands of isolates per machine), cold start speed, cost efficiency.
- **Disadvantages**:
  - Memory limits are strict and low (128 MB per Worker by default).
  - CPU time is limited (50ms per request for CPU-intensive work on free tier).
  - No access to OS primitives: no file system (except KV bindings), no raw sockets, no child processes.
  - Shared fate: if V8 crashes, all isolates in that process die (mitigated by process-per-PoP redundancy).

---

## Container Orchestration with Kubernetes

### Why Kubernetes
Running a single container with `docker run` is simple. Running hundreds of containers across dozens of machines with requirements like: "keep 5 replicas running at all times", "restart failed containers", "route HTTP traffic to healthy containers", "roll out a new version without downtime" — this is what Kubernetes solves.

### Core Abstractions

#### Pod
- The smallest deployable unit in Kubernetes.
- A pod wraps one or more tightly coupled containers that:
  - Share the same network namespace (same IP address, same ports).
  - Share the same `pid` namespace (optional).
  - Can share volumes (same volume mounted in multiple containers).
- Single-container pods are the most common pattern.
- Multi-container pod patterns:
  - **Sidecar**: Helper container alongside the main container (e.g., log shipper, service mesh proxy like Envoy).
  - **Init containers**: Run before the main container starts (e.g., database migration, config rendering).
  - **Ambassador**: Proxy container that forwards network traffic (e.g., TLS termination sidecar).

#### Deployment
- Manages a set of replicated pods.
- Declarative: you specify desired state (`replicas: 5`, `image: myapp:v2`), Kubernetes converges actual state to desired.
- **Rolling updates**: When you update the image, Kubernetes gradually replaces old pods with new ones, ensuring minimum availability (configurable: `maxUnavailable`, `maxSurge`).
- **Rollback**: `kubectl rollout undo deployment/myapp` instantly reverts to the previous ReplicaSet.
- Deployments are backed by **ReplicaSets** (which maintain the specified number of pod replicas).

#### Service
- An abstraction that provides a stable virtual IP and DNS name for a set of pods.
- Pods are ephemeral and get new IPs when recreated. A Service provides a stable endpoint.
- Service types:
  - **ClusterIP**: Internal-only virtual IP. Accessible within the cluster via `<service-name>.<namespace>.svc.cluster.local`.
  - **NodePort**: Exposes the service on a static port on every node. Accessible from outside: `<NodeIP>:<NodePort>`.
  - **LoadBalancer**: Provisions a cloud load balancer (AWS ELB, GCP Load Balancer) pointing to the service.
  - **ExternalName**: DNS CNAME alias to an external hostname.
- kube-proxy implements Services by programming iptables/ipvs rules on each node.

### Resource Limits and Requests
- Every container should declare resource **requests** (minimum guaranteed) and **limits** (maximum allowed).
- **Request**: How much CPU/memory Kubernetes reserves for this container on the scheduled node. Affects scheduling decisions.
- **Limit**: The hard cap. Exceeding CPU limit → throttled. Exceeding memory limit → OOM killed.
- **QoS Classes** (determined by request/limit configuration):
  - `Guaranteed`: requests == limits for all containers. Highest priority, last to be evicted.
  - `Burstable`: requests < limits. Middle priority.
  - `BestEffort`: No requests or limits set. Lowest priority, first to be evicted under memory pressure.

### Health Probes
Kubernetes uses three types of health probes to manage container lifecycle:

| Probe | Failure Action | Use Case |
|-------|---------------|----------|
| **Liveness probe** | Container is restarted | Detect deadlock/hang. Container is alive but unable to make progress. |
| **Readiness probe** | Pod removed from Service endpoints | Detect temporary unavailability (warming up, dependent service down). Stop sending traffic without restarting. |
| **Startup probe** | Container is restarted (like liveness) | Allow slow-starting containers (e.g., JVM) extra time to start before liveness probes begin. |

- Probe types: HTTP GET (checks HTTP endpoint), TCP socket (checks if port is open), exec (runs a command inside container).

### Horizontal Pod Autoscaler (HPA)
- Automatically scales the number of pod replicas based on observed metrics.
- Default metric: CPU utilization (e.g., `targetCPUUtilizationPercentage: 70` → scale up when average CPU > 70%, scale down when < 70%).
- Custom metrics via the Metrics API: can autoscale on application-level metrics (requests per second, queue depth).

### Ingress
- An API object that manages external HTTP/HTTPS access to services in the cluster.
- Works with an Ingress Controller (NGINX, Traefik, AWS ALB Controller, etc.).
- Supports: host-based routing, path-based routing, TLS termination, redirects.
- Example: route `api.example.com/users` → user-service, `api.example.com/orders` → order-service.

---

## Key Takeaways

1. **Docker's layered image model** with copy-on-write enables efficient storage and fast container startup — understand this to write efficient Dockerfiles (layer ordering matters for caching).
2. **Namespaces provide isolation; cgroups provide resource control** — these are the two Linux kernel primitives that make containers possible. VMs use hypervisors; containers use kernel features.
3. **V8 isolates vs. containers**: isolates win on startup speed and density; containers win on language support, OS access, and memory capacity. Choose based on workload characteristics.
4. **Kubernetes' core contract**: declare desired state; the control plane continuously reconciles actual state toward desired state. Never think "run this command"; think "declare this state."
5. **Resource requests and limits are mandatory** in production Kubernetes. Without them, you get `BestEffort` QoS and unpredictable eviction behavior under node memory pressure.
6. **Readiness vs. Liveness probes serve different purposes**: liveness = should this container be restarted? Readiness = should this container receive traffic? Conflating them causes bad behavior (unnecessary restarts or traffic to warming-up containers).
7. **Volumes solve the ephemeral container problem**: containers are meant to be stateless. For stateful data, always use volumes (named volumes, PVCs in Kubernetes). Never rely on the container's writable layer for important data.
