# Cluster and Workflow Management

Large-scale distributed systems require two complementary capabilities: managing the physical and virtual infrastructure that runs workloads (cluster management), and orchestrating the logical sequences of work those systems perform (workflow orchestration). This document covers Facebook's Twine, Google's Autopilot, and Netflix Conductor as canonical examples of each.

---

## Facebook Twine — Containerized Cluster Management

### Overview
Twine is Meta's (Facebook's) internal cluster management system, managing containers across millions of servers in data centers globally. It orchestrates nearly all of Meta's services — from user-facing products (Facebook, Instagram, WhatsApp) to internal batch analytics and machine learning pipelines. Twine evolved from an earlier system called Tupperware, first deployed in 2011.

### Architecture Components

#### Scheduler (Control Plane)
- The scheduler is the brain of Twine: it manages job and container lifecycle across the cluster.
- Responsibilities:
  - Accepting job submissions (desired state declarations).
  - Tracking current state of all jobs and containers.
  - Detecting divergence between desired and actual state.
  - Issuing placement and lifecycle commands to fix divergence.
- The scheduler is sharded for scalability: multiple scheduler instances each own a slice of the job namespace.
- A **proxy layer** sits in front of the sharded schedulers, providing users with a single endpoint and routing requests to the correct shard transparently.
- This transparent sharding is a key design principle: the system scales horizontally without exposing shard topology to operators.

#### Allocator
- The allocator is separate from the scheduler and responsible for one specific task: given a container placement request, select the best physical server to run it on.
- Considers: resource availability (CPU, memory, GPU, disk), hardware affinity/anti-affinity constraints, rack and fault domain diversity, network topology (same rack = lower latency), security and compliance zones.
- The allocator uses a **scoring function** to rank candidate servers and selects the top candidate.
- Separation of concerns: the scheduler focuses on lifecycle, the allocator focuses on placement — each can evolve independently.

#### Resource Broker
- Acts as the **source of truth for server inventory and maintenance events**.
- Tracks all servers in all data centers: their hardware specs, current health, scheduled maintenance windows.
- When a server needs maintenance (hardware repair, OS patching), the Resource Broker coordinates with the scheduler to gracefully drain containers from that server before maintenance begins.
- Containers are relocated to other servers with minimal disruption to the running service.

#### Agent (Host Daemon)
- A lightweight daemon runs on every server in the fleet.
- Responsibilities: receive container start/stop commands from the scheduler, set up namespaces/cgroups for isolation, pull container images, monitor container health, report status back to the scheduler.
- The agent is the scheduler's actuator — it translates high-level commands into OS-level operations.

### Capacity Management

#### Elastic Compute
- Meta's workload has a strong diurnal pattern: user traffic peaks during day/evening, drops overnight.
- Twine supports **elastic scaling**: online services (e.g., the web tier) are scaled down during off-peak hours.
- The freed capacity is automatically made available to **batch workloads** (ML training jobs, data processing pipelines).
- This dramatically improves hardware utilization — machines that would otherwise sit idle overnight are put to work.
- The mechanism: the scheduler adjusts job resource allocations based on capacity policies. Services declare a minimum (never scale below this) and a maximum. The system fills the gap with batch work.

#### Capacity Pools
- Resources are organized into pools: production pool (reserved for latency-sensitive services), batch pool (best-effort for throughput workloads), and mixed pool.
- Twine enforces pool boundaries to prevent batch jobs from stealing resources from production services during traffic spikes.

### Health Checks and TaskControl

#### Standard Health Checks
- Twine performs periodic health checks on every container: HTTP health endpoint, TCP connection check, or custom script.
- Unhealthy containers are automatically restarted (configurable restart policy: always, on-failure, never).
- If a container repeatedly fails health checks, it is marked as failed and the job's desired count triggers a replacement.

#### TaskControl Interface (Stateful Services)
- Standard containerized workloads are stateless — any container can be killed and replaced freely.
- Stateful services (databases, stateful stream processors) need to participate in their own lifecycle decisions.
- TaskControl is an interface that stateful services implement to receive and acknowledge lifecycle events:
  - `PREPARE_FOR_DRAIN`: "We're going to kill you soon, prepare to hand off state."
  - `DRAIN_COMPLETE`: "State has been transferred, you can terminate now."
  - `ABORT_DRAIN`: "The drain was cancelled, continue normal operation."
- This prevents data loss during maintenance events: Twine will not kill a stateful container until the container confirms it has safely migrated its state.

### Cross-Datacenter Management
- A single Twine control plane manages servers across multiple data centers.
- Supports **cross-datacenter job placement**: a job can be spread across DCs for geographic redundancy.
- Automates cluster decommissioning: when an old data center is being retired, Twine gradually migrates all workloads to newer facilities with no manual intervention.

### Key Differences from Kubernetes
| Feature | Twine | Kubernetes |
|---------|-------|------------|
| Scope | Meta internal | Open source, general purpose |
| Stateful service support | TaskControl interface | StatefulSets + PVCs |
| Multi-DC | Native | Federation (complex) |
| Elastic batch/online mixing | Native | Manual resource quotas |
| Service discovery | Internal (ZooKeeper-based) | kube-dns + CoreDNS |

---

## Google Autopilot — VPA-Style Autoscaling

### Overview
Google Autopilot is Google's internal system for automatically right-sizing the resource requests (CPU and memory) of containerized workloads. It addresses a fundamental problem in cluster management: developers consistently over-provision resources out of caution, wasting enormous amounts of hardware. Autopilot uses ML-based recommendations to continuously tune resource allocations.

### The Problem: Slack Resources
- When engineers deploy a service, they must specify resource requests: "I need 4 CPU cores and 8 GB RAM per container."
- Human tendency: over-provision to avoid performance issues. A service that needs 2 CPU cores might be allocated 8.
- **Slack resources** = allocated resources - actually used resources. Google found that a large fraction of their fleet's capacity is slack.
- At Google's scale, even 10% slack = thousands of wasted machines.

### How Autopilot Works

#### Data Collection
- Autopilot collects resource usage metrics (CPU, memory) for every container at high frequency (every few seconds).
- Data is aggregated over time windows (last 24h, last 7d, last 30d) to capture diurnal patterns and weekly cycles.

#### ML-Based Recommendations
- For each job, Autopilot trains a model (or uses heuristics) to predict the resource requirements.
- The model considers: historical peak usage, p95/p99 usage distributions, time-of-day patterns, seasonality.
- Recommendations aim for the Nth percentile of usage (e.g., p95) with a safety margin, rather than the absolute peak. This balances efficiency against OOM risk.

#### Applying Recommendations
- For **CPU**: CPU throttling is a performance problem but not fatal. Autopilot can be aggressive about reducing CPU allocations. If a service is throttled, it will slow down but not crash. The recommendation can be validated with A/B testing.
- For **memory**: OOM kills are fatal (container dies). Autopilot must be more conservative with memory recommendations. It typically targets a higher percentile (p99 or p99.9) for memory.
- Changes are applied gradually: Autopilot doesn't slash 50% of resources overnight. It ramps down over days/weeks, monitoring for performance regression signals.

#### VPA (Vertical Pod Autoscaler) Comparison
Kubernetes' VPA is the closest open-source analog to Autopilot:
- VPA watches pod resource usage and periodically updates resource requests/limits.
- VPA requires pod restarts to apply new resource values (in-place resize is a newer feature still maturing).
- Autopilot, being internal, has deeper integration: it can resize without restarts in some configurations.
- VPA also only scales up or down within a single node; it doesn't interact with cluster-level scheduling directly.

### CPU Tuning
- CPU is measured in "millicores": 1000 millicores = 1 virtual CPU core.
- Autopilot tracks CPU utilization over rolling windows.
- Underutilized services: reduce CPU request → scheduler can pack more containers per node → improved utilization.
- Over-requested containers that were previously bottlenecked on memory, not CPU, are identified and right-sized.

### Memory Tuning
- Memory is measured in MiB/GiB.
- Autopilot is conservative: recommends memory at p99 of observed usage with a configurable safety buffer (e.g., 20% headroom).
- Tracks **working set** vs **cache**: container memory includes OS page cache. Autopilot distinguishes actual application heap from cache to avoid over-estimating true memory needs.

### Takeaways
- Autopilot demonstrates that resource allocation cannot be treated as a one-time configuration decision. It requires continuous, data-driven adjustment.
- Even modest improvements in resource utilization (5-10%) yield massive cost savings at Google's scale.
- The key insight: engineers are bad at right-sizing resources; automated systems with historical data are much better.
- For teams running Kubernetes: enable VPA in recommendation mode first, observe its suggestions for a few weeks, then enable auto-apply mode.

---

## Netflix Conductor — Workflow Orchestration

### Overview
Netflix Conductor is an open-source workflow orchestration engine built by Netflix to coordinate microservices. It was designed to solve the problem of orchestrating complex, multi-step workflows that span many independent microservices — such as the content encoding pipeline (ingest a video, transcode to multiple formats, validate, publish to CDN).

Conductor was open-sourced in 2016 and is now widely used outside Netflix.

### Core Problem It Solves
Without a workflow engine, developers implement orchestration logic in one of two ways:
1. **Hardcoded orchestrator service**: A dedicated service that calls service A, waits for response, calls service B with A's output, etc. This creates tight coupling, is hard to modify, and lacks visibility.
2. **Choreography with events**: Services emit events that trigger other services. Decoupled but hard to trace, test, and manage failure cases across the chain.

Conductor provides a third way: **declarative workflow definition** with centralized state tracking and built-in failure handling.

### DAG-Based Workflow Definitions
- Workflows are defined as a **Directed Acyclic Graph (DAG)** of tasks.
- Defined in JSON: each task specifies its type, input parameters, retry policy, and output mapping.
- Task types:
  - `SIMPLE`: executed by a worker (external microservice).
  - `DECISION`: branching logic (if/else based on workflow data).
  - `FORK_JOIN`: parallel execution — fork into parallel branches, then join when all complete.
  - `SUB_WORKFLOW`: invoke another workflow as a nested step.
  - `WAIT`: pause the workflow until an external event or signal.
  - `HTTP`: make an HTTP call directly (no worker needed).
  - `EVENT`: publish an event to a queue/topic.
- Example workflow: `ingest_video → [fork: transcode_480p, transcode_720p, transcode_1080p] → join → validate_outputs → publish_to_cdn`.

### Worker Polling Model
- Workers are **microservices that poll Conductor** for tasks to execute. This is the opposite of the push model (where Conductor would call workers).
- **Why polling?**
  - Workers control their own concurrency: each worker polls at a rate it can handle, avoiding overload.
  - No inbound firewall rules needed: workers initiate outbound connections to Conductor.
  - Decoupled: workers don't need to know about Conductor's topology; they just poll a well-known endpoint.
  - Self-throttling: if a worker is overwhelmed, it simply stops polling. Conductor queues the task until the worker recovers.
- Polling flow:
  1. Worker calls `GET /tasks/poll/{taskType}` to Conductor.
  2. If a task is available, Conductor returns the task definition and input data.
  3. Worker executes the task (calls downstream services, processes data, etc.).
  4. Worker reports the result: `POST /tasks/{taskId}` with status (`COMPLETED` or `FAILED`) and output data.
  5. Conductor records the result, maps outputs to next task inputs, and enqueues the next task.

### Retry and Failure Handling
- Each task definition specifies:
  - `retryCount`: how many times to retry on failure.
  - `retryDelaySeconds`: wait time between retries.
  - `retryLogic`: `FIXED` (constant delay) or `EXPONENTIAL_BACKOFF`.
  - `timeoutSeconds`: task-level timeout. If a worker doesn't respond within this window, the task is marked timed out and retried.
  - `timeoutPolicy`: `RETRY` (retry the task) or `TIME_OUT_WF` (fail the entire workflow).
- Workflow-level failure handling:
  - A `failureWorkflow` can be specified: if the main workflow fails, this secondary workflow is automatically triggered (useful for cleanup/compensation logic).
  - This implements the **Saga pattern** for distributed transaction compensation.

### Versioning
- Workflows are versioned: `workflow_name/version`.
- Multiple versions can run concurrently: in-flight executions of v1 continue while new executions start on v2.
- This is critical for long-running workflows (days or weeks): a video encoding job started on v1 should complete on v1 even if v2 is deployed.
- Version routing: operators can configure which version new workflow starts use (latest by default, but can pin to a specific version).

### State Storage
- Conductor stores all workflow and task state in a backing store (originally Dynomite/Redis at Netflix, but the open-source version supports multiple backends: Redis, Cassandra, MySQL, PostgreSQL, Elasticsearch for indexing/search).
- State includes: workflow inputs, outputs of each completed task, current status, retry counts, execution timestamps.
- This complete audit trail is invaluable for debugging: you can see exactly where a workflow failed and what data was present at each step.

### Conductor UI
- Conductor ships with a web UI for:
  - Viewing running and completed workflows.
  - Filtering by workflow type, status, time range.
  - Drilling into a specific workflow execution to see the DAG with task-level status (green = completed, red = failed, yellow = in progress).
  - Manually restarting failed workflows from a specific failed task (without re-running completed tasks).
  - Viewing task input/output data for debugging.
- This observability is one of Conductor's biggest advantages over ad-hoc orchestration.

### Netflix Use Cases
- **Content encoding pipeline**: Ingest → multiple transcode jobs → quality validation → CDN publishing.
- **User notification workflows**: Multi-step personalization, A/B test assignment, notification dispatch, engagement tracking.
- **Infrastructure workflows**: Automated remediation sequences (detect anomaly → isolate → diagnose → repair → validate → restore).

### Conductor vs. Apache Airflow
| Feature | Conductor | Airflow |
|---------|-----------|---------|
| Primary use case | Microservice orchestration | Data pipeline orchestration |
| Worker model | Polling workers (any language) | Python operators |
| Workflow definition | JSON | Python DAG code |
| Long-running workflows | Excellent (days/weeks) | Good |
| Real-time triggering | Yes (event-driven) | Primarily scheduled |
| UI | Built-in | Built-in |
| Horizontal scalability | High | Moderate (depends on executor) |

---

## Key Takeaways

1. **Cluster management and workflow orchestration are complementary**: Twine handles where and how containers run; Conductor handles what sequence of operations those containers should perform.
2. **Facebook Twine's key insight**: Separate the scheduler (lifecycle management) from the allocator (placement decisions) and the resource broker (inventory). Each can scale and evolve independently.
3. **Elastic capacity mixing** (running batch on idle online-service capacity) is how large companies achieve high hardware utilization without wasting money on dedicated batch infrastructure.
4. **TaskControl for stateful services** is the right pattern: stateful workloads must participate in their own lifecycle rather than being killed abruptly.
5. **Autopilot/VPA addresses the over-provisioning trap**: humans are conservative allocators; automated right-sizing based on historical data yields substantial efficiency gains.
6. **Conductor's worker polling model** is a crucial design decision: workers control their own concurrency, making the system naturally back-pressure-aware.
7. **DAG-based workflow definitions with versioning** allow complex multi-step operations to be managed, debugged, and evolved without rewriting orchestration logic in application code.
8. **Workflows need observability**: Conductor's UI and state storage show exactly what happened in every workflow execution — this is essential for debugging distributed failures.
