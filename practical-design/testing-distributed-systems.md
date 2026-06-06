# Testing Distributed Systems

Distributed systems fail in ways that are fundamentally different from single-process software. Networks partition, clocks drift, processes crash mid-operation, and the resulting failure modes are often invisible until production. This document covers the most important techniques for formally specifying, testing, and validating distributed systems: TLA+, Jepsen, Deterministic Simulation Testing, Chaos Engineering, and Property-Based Testing.

---

## TLA+ — Temporal Logic of Actions

TLA+ was created by Leslie Lamport (inventor of Paxos, LaTeX, vector clocks, and much more). It is a formal specification language for modeling concurrent and distributed systems. The "+" refers to the addition of modules and other features beyond the core TLA (Temporal Logic of Actions).

### What TLA+ Is
- A mathematical language for specifying system behavior.
- You describe what a system does (its state space and transitions), not how to implement it.
- Once specified, TLC (TLA+ Model Checker) can exhaustively verify that your specification satisfies given properties.
- Not a programming language — no execution, no performance. Pure specification.
- Used at: Amazon (major distributed systems), Microsoft (Azure), Intel, Oracle, MongoDB, etc.

### State Machines in TLA+
- A TLA+ specification describes a system as a state machine:
  - **State**: assignment of values to variables.
  - **Initial state predicate**: `Init` — which states are valid starting states.
  - **Next-state relation**: `Next` — which state transitions are valid.
  - A behavior is a sequence of states: s0 → s1 → s2 → ...
  - A spec is the set of all valid behaviors: `Init /\ [][Next]_vars`.
- Variables represent system state: server status, message queues, client state, data values.
- Actions (transitions) are predicates over (old state, new state) pairs.

### Temporal Logic
- TLA+ uses temporal operators to express properties over sequences of states:
  - `[]P` — P is always true (invariant / safety).
  - `<>P` — P is eventually true (liveness).
  - `[]<>P` — P is infinitely often true.
  - `<>[]P` — P is eventually always true (stabilization).
- These allow specifying both what bad things should never happen (safety) and what good things must eventually happen (liveness).

### Safety Properties
- "Something bad never happens."
- Examples:
  - Two nodes never both believe they are the leader (split-brain prevention).
  - A value once committed is never lost.
  - Mutual exclusion: two processes never hold the same lock simultaneously.
- Expressed as invariants: `[]Invariant` where `Invariant` is a predicate over states.
- Violated by a finite trace: if TLC finds a state reachable from Init that violates the invariant, it outputs the sequence of steps leading to it.

### Liveness Properties
- "Something good eventually happens."
- Examples:
  - Eventually a leader is elected.
  - Every message is eventually delivered.
  - Every request eventually receives a response.
- Expressed as: `<>Delivered` or `[][request => <>response]`.
- Harder to check than safety: requires reasoning about infinite behaviors (fairness assumptions).
- TLC checks liveness by detecting cycles in the state space that never reach the required state.
- Fairness: assume that if an action is enabled infinitely often, it eventually fires. Without fairness assumptions, liveness is trivially violated (scheduler could always choose to not execute).

### Model Checking with TLC
- TLC explores the state space breadth-first or depth-first, checking properties at every state.
- On violation: outputs the shortest counterexample (sequence of state transitions reaching the bad state).
- Limitations: state space explosion for large models. Mitigation:
  - Model with small constants (3 nodes, 4 values).
  - Symmetry reduction: treat permutations of identical nodes as equivalent states.
  - Constraint the model to limit explored depth.
- TLC can run in parallel on multi-core machines; distributed TLC for very large models.

### Leslie Lamport's Famous Specs
- Paxos: Lamport has a TLA+ specification of both single-decree Paxos and Multi-Paxos.
- Raft: Diego Ongaro specified Raft in TLA+; the spec revealed a subtle liveness issue that was fixed before publication.
- These specifications are short (100–200 lines) compared to any implementation, yet capture the essential correctness properties.

### TLA+ at Amazon
- Amazon uses TLA+ for critical distributed systems design: S3, DynamoDB, EBS, internal distributed lock services.
- 2015 paper: "Use of Formal Methods at Amazon Web Services" — described finding 7 critical bugs (including data loss bugs) in designs before implementation, and used TLA+ to verify correctness of complex optimizations.
- Key finding: engineers initially skeptical but became proponents after TLA+ caught bugs their code reviews missed.

### PlusCal
- An algorithmic language that compiles to TLA+. Easier for programmers to read/write.
- Looks more like pseudocode with variables, if/else, while loops.
- Suitable for simple algorithms; TLA+ directly needed for complex temporal reasoning.

---

## Jepsen Testing

Jepsen is a framework created by Kyle Kingsbury (aphyr) for black-box testing of distributed databases and coordination services under network partitions and other fault conditions.

### The Jepsen Approach
- Black-box testing: Jepsen treats the system as a black box, sending real API calls and recording results.
- Does not require source code access.
- Runs against real distributed deployments (typically 3–5 VMs using LXC or Docker).
- Test structure:
  1. **Generators**: produce a sequence of client operations (reads, writes, compare-and-swap, etc.).
  2. **Clients**: connect to cluster nodes and execute operations; record result, start time, end time.
  3. **Nemeses**: inject faults concurrently (partition network, kill processes, slow clocks, corrupt data).
  4. **Checker**: analyze the operation history for consistency violations.

### Network Partitions and Nemeses
- Network partition: iptables rules used to drop packets between specific nodes.
- Partition types: split-brain (A and B cannot talk), island partition (one node isolated), bridge partition.
- Other nemeses: kill/restart processes, pause processes (SIGSTOP), slow/asymmetric network (tc netem), corrupt disk writes, clock skew.
- Jepsen nemeses run concurrently with client operations — this is the key: operations happen during and immediately after faults.
- Heal: after a partition period, faults are removed. Does the system recover and converge?

### Linearizability Checking with Knossos
- **Linearizability**: operations appear to take effect atomically at some point between their start and completion.
- For a sequence of concurrent operations (each with start time, end time, request, response), linearizability means you can assign each operation a single "effective" point in time (between start and end) such that the resulting sequence is consistent with the data structure's sequential specification.
- **Knossos**: Jepsen's linearizability checker. Takes the operation history as input; runs a model-checking search to determine if a linearizable execution exists.
- If no linearizable execution is possible for the observed history → linearizability violation → bug found.
- Knossos is expensive: NP-hard in general. Practical for histories with moderate concurrency.
- WGL (Wing-Gong-Lowe) algorithm used internally.

### Jepsen's Real-World Database Failures Found
- **MongoDB 2.4 (2013)**: under network partition, elected two primaries simultaneously (no majority quorum check). Lost writes, returned stale reads as current.
- **Cassandra (2013)**: under partition, lost and silently dropped writes despite acknowledgment. Counter increments lost.
- **Redis Sentinel (2013)**: elected new master while old master still accepting writes → diverged; old master data overwritten on reconnect.
- **etcd 2.x (2014)**: split-brain, leader election bugs under specific partition types.
- **CockroachDB**: multiple versions tested; bugs found and fixed over years of testing. CockroachDB team now runs Jepsen themselves continuously.
- **VoltDB, RethinkDB, NuoDB, TiDB, YugabyteDB**: all tested; various violations found and reported.
- **PostgreSQL**: tested for serializable isolation; found specific scenarios where SSI implementation could allow non-serializable executions.
- **Elasticsearch**: write loss under partition; search returning deleted documents.

### Jepsen's Impact
- Forced the industry to take distributed systems correctness seriously.
- Many database vendors now run Jepsen tests themselves (CockroachDB, TigerBeetle, FaunaDB, etc.).
- "Jepsen-tested" has become a marker of quality in the distributed databases space.
- Kyle Kingsbury's blog posts are essential reading for distributed systems engineers.

### What Jepsen Does Not Check
- Jepsen tests behavioral correctness (linearizability, serializability), not performance.
- It does not exhaustively enumerate all failure scenarios — only those the nemeses produce.
- Finding no violations ≠ the system is correct; only that it passed the specific tests run.
- Does not check internal invariants (only externally observable behavior).

---

## Deterministic Simulation Testing (DST)

Deterministic Simulation Testing is arguably the most powerful testing technique for distributed systems, but requires building it in from the start. Pioneered by FoundationDB.

### The FoundationDB Approach
- FoundationDB (acquired by Apple in 2015) was built with simulation as a first-class design principle from day one.
- The entire system (network, disk, time, processes) runs in a **single-threaded simulation** that can be fully controlled and replayed.
- A single random seed → deterministic simulation run → same bugs reproduced every time.

### Simulating the Environment
For deterministic simulation to work, all sources of non-determinism must be virtualized:

- **Time**: replace `clock_gettime` with a simulated clock. Time advances as the simulation dictates, not wall clock. Can simulate time jumps, time freezes, clock skew.
- **Network**: replace socket calls with a simulated network. Can inject packet loss, delay, reordering, partitions — all controlled by the simulation.
- **Disk I/O**: replace file system calls with a simulated disk. Can inject I/O errors, partial writes, torn sectors, out-of-space errors.
- **Processes**: simulate process crashes (SIGKILL equivalent in simulation), restarts, partial execution.
- **Random number generators**: seeded deterministically so each simulation run is reproducible.

### How It Works
1. Pick a random seed.
2. Run the simulation: client workload + faults (controlled by seed-derived random decisions).
3. After simulation: check invariants (data consistency, no lost writes, correct ordering).
4. On failure: the seed reproduces the exact failing scenario.
5. Shrinking: reduce the seed to find simpler failing cases.
6. Debug: step through the deterministic simulation in a debugger. No race conditions, no Heisenbugs.

### Reproducibility: The Key Advantage
- In real distributed systems testing: a failure might require exactly the right timing of 5 concurrent events. Extremely hard to reproduce.
- With DST: seed 123456789 always produces the same execution. Share the seed with a colleague; they reproduce the same bug immediately.
- Debugging: add logging, re-run with same seed → same execution, same bug, with logs. No need to stare at distributed traces hoping the bug reoccurs.

### Fault Injection at Scale
- Because the simulation runs in a single process (no real network), a single test machine can simulate a 20-node cluster.
- Fault injection can be cranked to absurd levels: 50% packet loss, processes crashing every 100ms, disk errors on every 10th write.
- This finds rare race conditions in hours of simulation that would take years of production operation to encounter.
- FoundationDB reportedly simulated billions of operations per hour with extreme fault injection.

### What DST Found in FoundationDB
- FoundationDB famously had no production bugs related to data loss or corruption for years after launch.
- Simulation found and fixed bugs before shipping that would have caused data loss in production.
- The team estimated DST found 10x more bugs per engineer-hour than any other testing technique.

### Adopters Beyond FoundationDB
- **TigerBeetle** (financial database): built with simulation testing from day one. Every version extensively simulation-tested.
- **Antithesis** (startup): provides DST-as-a-service. Instruments software to run deterministically; used by CockroachDB, others.
- **Resonate HQ**: async/durable execution platform built with DST.
- Rust's single-threaded async runtime (tokio) is amenable to DST with mocking.

### Challenges of DST
- Requires upfront investment: the codebase must be designed for simulation from day 1. Retrofitting DST is extremely hard.
- All I/O must go through abstraction layers that can be replaced by simulation implementations.
- Business logic must be separated from I/O. Easier in languages/runtimes with clean I/O abstraction.
- Testing model must capture real system behavior accurately — if simulation doesn't model real network behavior, it finds different bugs than production.

---

## Chaos Engineering

Chaos Engineering is the discipline of experimenting on a distributed system in order to build confidence in the system's capability to withstand turbulent conditions in production. Pioneered by Netflix.

### Origin: Chaos Monkey (2011)
- Netflix moved to AWS and microservices ~2010. An outage anywhere in the cloud could cascade.
- Chaos Monkey: a tool that randomly terminates EC2 instances in production during business hours.
- Rationale: if instances die randomly all the time, engineering teams MUST design for resilience. Failures become routine rather than catastrophic.
- Teams that knew Chaos Monkey would kill their instances built automatic recovery, circuit breakers, and graceful degradation.

### The Simian Army
Netflix extended Chaos Monkey into a suite of chaos tools (the "Simian Army"):
- **Chaos Monkey**: kills random instances.
- **Chaos Gorilla**: simulates failure of an entire AWS availability zone.
- **Latency Monkey**: introduces artificial latency in RESTful client-server communication layer.
- **Doctor Monkey**: looks for unhealthy instances (high CPU, etc.) and removes them from service.
- **Janitor Monkey**: looks for unused resources and cleans them up (cost savings).
- **Security Monkey**: finds security misconfigurations.
- **10-18 Monkey** (Localization-Internationalization): detects i18n/l10n configuration issues.
- Most of these were open-sourced; the suite concept influenced all chaos engineering practice.

### Steady State Hypothesis
- Chaos Engineering is not random destruction. It is a scientific experiment:
  1. **Define steady state**: what does "normal" look like? Metrics: requests/sec, error rate, P99 latency, revenue per minute. Choose a measurable output.
  2. **Hypothesize**: "If we inject fault X, the steady state will not change."
  3. **Inject fault**: partition a network, kill a service, exhaust CPU, introduce disk latency.
  4. **Observe**: did steady state metrics change? By how much?
  5. **Conclude**: if steady state held → increased confidence. If violated → found a weakness.

### Blast Radius
- Limit the impact of chaos experiments to prevent inadvertent customer impact.
- Start small: one instance → one service → one availability zone.
- Use feature flags to limit which subset of traffic is affected.
- Run in a lower environment first: canary, staging, pre-production.
- Monitor closely: abort experiment if metrics degrade beyond threshold.
- Principle of least blast radius: find the smallest experiment that still tests the hypothesis.

### Game Days
- Structured exercises where teams simulate failure scenarios together.
- Format: define scenario, announce to on-call engineers, execute failure, observe response.
- Purpose: test human response as well as system resilience — do engineers know how to diagnose and mitigate?
- Popularized by Amazon/AWS (Correctness GameDays, Failover GameDays).
- DiRT (Disaster Recovery Testing) at Google: annual exercises simulating major disasters, testing DR procedures.

### Chaos in Production vs Non-Production
- **In production** (Netflix approach): real traffic, real failures, real confidence. Higher risk.
- **In staging/canary**: lower risk but staging may not replicate production behavior (different load, different data).
- **Dark testing**: replay production traffic to a shadow environment; inject faults in shadow without affecting users.
- Most organizations start in non-production and gradually move to production as maturity increases.

### Tooling Landscape
- **Chaos Monkey** (Netflix OSS): AWS-specific instance termination.
- **Chaos Toolkit**: open-source, vendor-neutral framework with plugins for Kubernetes, AWS, Azure, GCP.
- **Litmus Chaos**: CNCF project for Kubernetes chaos engineering. Extensive fault library.
- **Gremlin**: commercial SaaS chaos engineering platform. Easy UI, team collaboration, rollback.
- **AWS Fault Injection Service (FIS)**: AWS-native chaos engineering. Integrates with EC2, RDS, ECS, EKS.
- **Chaos Mesh**: CNCF project for Kubernetes. Network faults, pod faults, I/O faults, JVM faults.

### What Chaos Engineering Finds
- Services that crash on upstream dependency failure (missing circuit breakers).
- Cascading failures: A fails → B retries excessively → B exhausts CPU → C times out on B → ... → total outage.
- Retry storms: exponential backoff not implemented → spike in load on recovering service.
- Bad failure messages: vague errors that make diagnosis hard.
- Missing fallbacks: no cached response, no default value → user-facing error.
- Slow consumer: service consuming from queue doesn't process fast enough → queue backs up → OOM.

---

## Property-Based Testing

Property-based testing generates random inputs and verifies that specified properties hold, rather than testing specific examples.

### QuickCheck (Haskell, 1999)
- Created by Koen Claessen and John Hughes. Hugely influential.
- Define properties as functions from input to Boolean.
- QuickCheck generates random inputs (hundreds or thousands), runs property, reports failures.
- Ported to virtually every programming language: ScalaCheck, PropEr (Erlang), Hypothesis (Python), fast-check (JavaScript), Kotest (Kotlin), QuickCheck (Rust), jqwik (Java).

### What is a Property?
- A statement that should be true for all valid inputs, not just specific examples.
- Examples:
  - Reversing a list twice yields the original: `reverse(reverse(list)) == list`
  - Sorting is idempotent: `sort(sort(list)) == sort(list)`
  - Encoding then decoding is identity: `decode(encode(x)) == x`
  - After any sequence of insert/delete operations, a CRDT's value is the same regardless of order.

### Shrinking
- When a property-based test finds a failing input, it attempts to find the smallest/simplest input that still fails.
- Automatic shrinking: the framework tries smaller versions of the failing input (remove list elements, decrease integers) until it can't shrink further.
- Result: instead of "this 10,000-element list fails," you get "this 3-element list fails: [0, -1, Int.MAX_VALUE]."
- Shrinking is often where the real value is — the minimal failing case is usually immediately clear as to why it's wrong.

### Hypothesis (Python)
- State-of-the-art property-based testing library for Python by David MacIver.
- Features: automatic shrinking, stateful testing, database of previously found failures (never miss a regression), multiple strategies (primitives, lists, dicts, custom types).
- `@given` decorator: `@given(st.lists(st.integers()))` generates random lists of integers.
- Stateful testing (Hypothesis stateful / `RuleBasedStateMachine`): test sequences of operations on a stateful object, checking invariants after each step.

### Stateful Property-Based Testing for Distributed Systems
- Model-based testing: define a simple "ideal" model (correct but not performant); test that the real system produces the same outputs as the model.
- Example: Redis + a Python dict as model. Generate random sequences of SET/GET/DEL operations; apply to both. Verify results match. If they ever differ → bug in Redis client, Redis behavior, or test model.
- Can combine with fault injection: random operation sequence + random faults (disconnect, restart) → verify eventual consistency.

### Combining PBT with Distributed Systems Testing
- Generate random workloads (operation sequences) rather than hand-crafting test cases.
- Generate random fault injection schedules.
- Check global invariants (all replicas eventually consistent, no lost writes, no duplicate deliveries).
- Example: raft-testing using property-based test generation of client requests and node failures to find consensus bugs.
- QuickCheck for distributed systems: John Hughes' work at Ericsson used QuickCheck to find bugs in the AUTOSAR traffic shaping implementation. Found 100+ bugs in software that had passed traditional testing.

### Property Examples for Distributed Systems
- **Idempotency**: applying an operation twice has the same effect as once. Important for retry logic.
- **Commutativity**: for CRDT operations — `apply(apply(state, op1), op2) == apply(apply(state, op2), op1)`.
- **Associativity**: for CRDT merges — `merge(merge(a, b), c) == merge(a, merge(b, c))`.
- **Convergence**: after all operations from all replicas are applied, all replicas have the same state.
- **Durability**: data acknowledged as written is never lost, even after N node failures.
- **Monotonicity**: vector clocks only increase. Log sequence numbers only increase.

---

## Comparing Testing Techniques

| Technique | When to Use | What It Finds | Investment |
|-----------|-------------|---------------|------------|
| TLA+ | System design phase | Design bugs, protocol violations, safety/liveness | High upfront learning; saves implementation cost |
| Jepsen | Testing deployed databases | Consistency violations under real faults | Medium; requires Clojure knowledge, cluster setup |
| DST | When building from scratch | Deep concurrency bugs, rare race conditions | Very high upfront; extraordinary ROI for critical systems |
| Chaos Engineering | Production/staging systems | Missing circuit breakers, cascade failures, ops gaps | Medium; cultural buy-in required |
| Property-Based Testing | Unit/integration level | Edge cases, invariant violations, encoding bugs | Low; add to any test suite |

---

## Key Takeaways

1. **TLA+** allows you to verify system designs before writing a single line of code — Amazon found 7 critical bugs (including data loss bugs) purely through TLA+ model checking of design documents.
2. **TLC model checker** explores all reachable states for given model bounds; a violation always comes with a concrete counterexample trace showing exactly which state transitions led to the bad state.
3. **Safety vs liveness** is the fundamental property classification: "nothing bad ever happens" (safety, checked by invariant) vs "something good eventually happens" (liveness, checked by temporal formula with fairness).
4. **Jepsen tests real systems with real faults** and checks linearizability on the observed operation history — it found split-brain bugs in MongoDB, write loss in Cassandra, and dozens of other critical production-quality databases.
5. **Knossos** (Jepsen's linearizability checker) is NP-hard in general — it works for moderate concurrency levels but large histories require approximate checkers or Elle (Jepsen's newer checker for transactional isolation).
6. **Deterministic Simulation Testing** is the most powerful technique for deep distributed bugs: by controlling all sources of non-determinism (time, network, disk), failures are fully reproducible from a single seed number.
7. **DST requires designing for simulation from day one** — retrofitting is extremely difficult. FoundationDB and TigerBeetle show what's possible when it's a first-class concern.
8. **Chaos Engineering is about building confidence through controlled experiments**, not random destruction. The Steady State Hypothesis framework (define normal → hypothesize → inject → observe → conclude) gives chaos experiments scientific rigor.
9. **Blast radius** must be explicitly limited in chaos experiments — start with one instance, one AZ, then gradually expand scope as confidence grows.
10. **Property-based testing with shrinking** finds edge cases that human-written tests miss; for distributed systems, stateful PBT (testing sequences of operations with invariants) and CRDT commutativity/associativity properties are particularly valuable.
