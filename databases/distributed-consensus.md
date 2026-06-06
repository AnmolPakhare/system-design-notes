# Distributed Consensus: Paxos, Raft, and Comparison

Distributed consensus is the problem of getting a group of nodes in a distributed system to agree on a single value (or a sequence of values) even when some nodes fail or messages are delayed. It is the foundational building block for replicated state machines, distributed databases, leader election, and fault-tolerant coordination services. This document covers the two most important consensus algorithms — Paxos and Raft — and provides a detailed comparison of their approaches.

---

## The Consensus Problem

### Formal Definition

Consensus requires:
1. **Agreement**: All non-faulty nodes decide on the same value.
2. **Validity**: The decided value must have been proposed by some node (no value "out of thin air").
3. **Termination** (Liveness): All non-faulty nodes eventually decide on a value.

In asynchronous systems (where message delays are unbounded), the FLP impossibility theorem (Fischer, Lynch, Paterson, 1985) proves that **perfect consensus is impossible** if even one node can fail. Real systems work around this by:
- Using timeouts (introducing partial synchrony assumptions).
- Accepting probabilistic guarantees.
- Using randomization.

---

### Why Consensus Matters

**Replicated State Machine**: A set of servers, each maintaining a state machine (e.g., a key-value store). The consensus algorithm ensures all servers execute the same sequence of commands in the same order → all replicas arrive at the same state.

```
Client Command → [Consensus Module] → Ordered Log → [State Machine]
                        ↑
              All replicas agree on
              the same log ordering
```

This pattern underlies: etcd, ZooKeeper, CockroachDB, TiKV, Kafka (ZooKeeper mode), Google Chubby, and many more.

---

## Paxos

### Overview

Paxos was invented by Leslie Lamport in 1989 (published 1998 in "The Part-Time Parliament"). It is the original distributed consensus algorithm. Lamport introduced a clearer version in "Paxos Made Simple" (2001). Paxos is notoriously difficult to understand and implement correctly, which eventually led to the development of Raft.

---

### Roles

In Paxos, nodes play three roles (a single physical node can play multiple roles):

1. **Proposer**: Initiates consensus by proposing a value. Tries to get acceptors to agree.
2. **Acceptor**: Votes on proposals. The "quorum" nodes. Their decisions determine what gets chosen.
3. **Learner**: Learns the chosen value once consensus is reached. Does not vote.

Typically: all nodes are acceptors and learners; one is elected as the primary proposer (leader).

---

### Single-Decree Paxos (Choosing One Value)

Single-decree Paxos reaches agreement on **one value** using two phases.

#### Phase 1: Prepare / Promise

**Step 1a — Prepare** (Proposer → Acceptors):
- Proposer selects a **proposal number** n (must be unique and monotonically increasing, e.g., using Lamport timestamps).
- Sends `Prepare(n)` to a majority of acceptors.

**Step 1b — Promise** (Acceptors → Proposer):
- If n > any proposal number the acceptor has previously promised:
  - Acceptor promises not to accept proposals with number < n.
  - Responds with `Promise(n, accepted_n, accepted_v)` where `accepted_n` and `accepted_v` are the highest-numbered proposal the acceptor has previously accepted (if any).
- If n ≤ previously promised: Ignore or send NACK.

#### Phase 2: Accept / Accepted (Learn)

**Step 2a — Accept** (Proposer → Acceptors):
- Proposer receives promises from a majority.
- Determines the value to propose:
  - If ANY acceptor returned a previously accepted value: Proposer **must** use the value from the highest `accepted_n` among all promises.
  - If NO acceptor has accepted any value: Proposer can freely choose its value.
- Sends `Accept(n, v)` to the same majority (or all acceptors).

**Step 2b — Accepted** (Acceptors → Proposer, Learners):
- If n ≥ the acceptor's current promised proposal number:
  - Acceptor accepts: sets `accepted_n = n`, `accepted_v = v`.
  - Sends `Accepted(n, v)` to all learners (and the proposer).
- If n < promised: Ignores.

**Chosen**: A value is **chosen** when a majority of acceptors have accepted it.

---

### Paxos Example Walkthrough

```
3 Acceptors (A1, A2, A3), 2 Proposers (P1, P2)

Round 1: P1 tries to propose value "X"
  P1 → Prepare(n=1) → A1, A2, A3
  A1, A2, A3 → Promise(1, null, null)  [no previous accepts]
  P1 → Accept(1, "X") → A1, A2, A3
  A1, A2 → Accepted(1, "X")          [A3 delayed/crashed]
  Quorum achieved! Value "X" is chosen.

Round 2: P2 (didn't know about P1's success) tries to propose "Y"
  P2 → Prepare(n=2) → A1, A2, A3
  A1 → Promise(2, accepted_n=1, accepted_v="X")
  A2 → Promise(2, accepted_n=1, accepted_v="X")
  P2 sees "X" was previously accepted at n=1 → MUST propose "X" (not "Y")
  P2 → Accept(2, "X") → A1, A2, A3   [P2 is forced to reinforce "X"]
```

This is the key safety property: **once a value is chosen, all future proposals in any round must use that value**. Paxos is safe even with multiple competing proposers.

---

### Multi-Paxos: Agreeing on a Log (Sequence of Values)

Single-decree Paxos agrees on one value. For a replicated log (sequence of commands), we need **Multi-Paxos**.

#### Naïve Extension
Run one instance of single-decree Paxos for each log slot:
- Slot 1: Run Paxos → choose command C1.
- Slot 2: Run Paxos → choose command C2.
- Each slot requires 2 round trips (Prepare + Accept).

#### Optimization: Stable Leader (Leader Election)
- Elect one proposer as the **leader** (using a separate election mechanism).
- The leader performs Phase 1 (Prepare) for all future log slots at once (with a large proposal number).
- All acceptors promise the leader for all slots.
- For each new command, the leader only needs Phase 2 (Accept) — 1 round trip per command.
- This is the critical optimization that makes Paxos practical.

#### Leadership and Phase 1 Amortization
```
Leader elected:
  Leader → Prepare(n=100, all_slots) → Majority
  Majority → Promise(100, ...)

For each new client command:
  Leader → Accept(100, slot_i, command) → Majority  [single round trip]
  Majority → Accepted → Done
```

---

### Liveness Issues in Paxos

Paxos can **livelock** when two proposers keep interrupting each other:

```
P1: Prepare(n=1) → promises
P2: Prepare(n=2) → promises (P1's n=1 is now rejected)
P1: sees n=1 rejected → Prepare(n=3)
P2: sees n=2 rejected → Prepare(n=4)
... infinite loop, no value ever chosen
```

**Solutions**:
1. **Random backoff**: Proposers wait a random time before retrying.
2. **Stable leader**: Only one proposer at a time (leader election). If the leader fails, elect a new one. The new leader's Prepare preempts the old.
3. **Exponential backoff**: Proposers increase wait time on each collision.

---

### Paxos Safety Properties

**Safety** (nothing bad happens):
- **Agreement**: Two distinct values cannot both be chosen in the same slot.
  - Proof: If v is chosen, it was accepted by majority M1. For any other proposal to be accepted, its proposer must have done Prepare with higher n and received promises from a majority M2. M1 ∩ M2 is non-empty (quorum intersection). At least one node in the intersection will report that v was previously accepted → proposer is forced to choose v.

**No progress** if fewer than a majority are available. Paxos requires a majority (quorum) to make progress. It tolerates f failures with 2f+1 nodes.

---

### Challenges with Paxos

1. **Hard to understand**: The algorithm is subtle. The interaction between proposals, promises, and the value-selection rule is easy to misimplement.
2. **No clear leader**: Basic Paxos doesn't prescribe how to elect a leader. Multi-Paxos implementations vary widely.
3. **Log gaps**: A leader can leave "holes" in the log (if a slot's Accept messages are lost). Filling holes requires another round of Paxos for that slot.
4. **Leader change**: When a leader fails, the new leader must run Phase 1 for all uncommitted slots — complex.
5. **Disk persistence**: Acceptors must persist their `accepted_n` and `accepted_v` to durable storage before responding to Prepare/Accept. A crash without persistence = promise violations.
6. **Configuration changes**: Adding/removing nodes ("cluster membership changes") is not addressed by basic Paxos. Multi-Paxos extensions handle it but add complexity.

---

## Raft

### Overview

Raft was designed by Diego Ongaro and John Ousterhout (2014 paper: "In Search of an Understandable Consensus Algorithm"). The primary design goal was **understandability** — making a consensus algorithm that could be implemented correctly by a wider audience. Raft decomposes consensus into three relatively independent subproblems: leader election, log replication, and safety.

Raft is used in: etcd (Kubernetes), CockroachDB, TiKV, Consul, InfluxDB, YugabyteDB, and many other production systems.

---

### Server States

Each Raft server is in one of three states:

```
         timeout, starts election
FOLLOWER ─────────────────────────→ CANDIDATE
    ↑                                    │
    │ discovers current leader           │ receives votes from majority
    │ or new term                        ↓
    └──────────────────────────── LEADER
              discovers server with higher term
```

- **Follower**: Passive; responds to requests from leader and candidates. If no heartbeat from leader within election timeout → becomes candidate.
- **Candidate**: Trying to become leader; sends RequestVote RPCs.
- **Leader**: Handles all client requests; replicates log entries to followers; sends heartbeats.

---

### Terms

Raft divides time into **terms** — arbitrary-length periods, each numbered with a consecutive integer.

```
Term 1: [Leader election | Leader in power ...]
Term 2: [Election | Leader ...]
Term 3: [Election failed, no leader] Term 4: [Election | Leader ...]
```

- Each term begins with an election.
- At most one leader per term (possibly no leader if election fails).
- Terms act as a **logical clock** — every RPC carries the sender's current term.
- If a server receives a message with a higher term: update to that term, revert to follower.
- If a server receives a message with a lower term: reject/ignore it.

---

### Leader Election

#### Election Timeout
- Each follower has a random **election timeout** (typically 150–300ms).
- If no heartbeat received within the timeout: follower converts to candidate.
- Random timeout range prevents all followers from timing out simultaneously (reduces split-vote frequency).

#### Requesting Votes
1. Candidate increments its term, votes for itself.
2. Sends `RequestVote(term, candidateId, lastLogIndex, lastLogTerm)` to all other servers.
3. A server grants a vote if:
   - It hasn't voted in this term yet (or voted for this candidate).
   - The candidate's log is **at least as up-to-date** as the voter's log (see Log Matching below).
4. Candidate wins if it receives votes from a majority.
5. On winning: immediately sends heartbeats to all servers to establish authority.

#### Vote Granting Rule — Log Up-to-Date Check
A candidate's log is "up-to-date" if:
- Its last log entry's **term is higher** than the voter's, OR
- Terms are equal AND the candidate's log is at least as long.

This ensures a new leader will have all committed entries.

#### Split Vote
- Multiple candidates can start elections simultaneously.
- Each collects some votes but no majority.
- They all time out and start a new election with a new (higher) term.
- Random timeouts reduce the probability of repeated splits.
- Eventually, one candidate has a shorter timeout and wins.

---

### Log Replication

#### Appending Entries
1. Client sends a command to the leader.
2. Leader appends the command to its log as a new entry (with current term).
3. Leader sends `AppendEntries(term, leaderId, prevLogIndex, prevLogTerm, entries[], leaderCommit)` to all followers.
4. Followers append the entry to their log if the `prevLogIndex`/`prevLogTerm` match.
5. Once a majority have appended: leader **commits** the entry.
6. Leader applies to state machine, responds to client.
7. Leader notifies followers of commit index in subsequent AppendEntries (or heartbeat).
8. Followers apply committed entries to their state machines.

#### Heartbeats
- The leader sends empty `AppendEntries` RPCs (heartbeats) periodically (every 150ms typically).
- Prevents followers from starting elections.
- If a follower doesn't receive a heartbeat within the election timeout, it starts an election.

---

### Log Matching Property (Safety)

The **Log Matching Property** is Raft's core safety guarantee:

> If two entries in different logs have the same index and term, then:
> 1. They store the same command.
> 2. All preceding entries in the logs are identical.

This is maintained by the **consistency check** in AppendEntries:
- Leader sends `prevLogIndex` and `prevLogTerm` for the entry just before the new entries.
- Follower rejects AppendEntries if its log doesn't have an entry at `prevLogIndex` with `prevLogTerm`.
- Leader decrements `prevLogIndex` and retries until matching — then repairs the follower's log.

#### Log Inconsistency After Leader Failure

A follower might have missing entries (leader crashed before replicating) or extra conflicting entries (old leader crashed after replicating to some followers, then new leader wrote different entries to same index).

Raft resolves inconsistencies by **overwriting follower logs to match the leader**:
1. Leader finds the point where the follower's log diverges (decrements `nextIndex[follower]` until AppendEntries succeeds).
2. Leader sends all entries from that point forward → follower overwrites its conflicting entries.

This is safe because conflicting entries are never committed (they were from a previous leader that never got majority acknowledgment before crashing).

---

### Commit and Safety

#### When is an Entry Committed?
An entry is committed when the leader has **replicated it to a majority** of servers.

#### The Current-Term Commitment Rule
A subtle but critical rule: **Raft leaders only count replications of current-term entries toward commitment, even if old entries are also replicated**.

Example (the Figure 8 problem from the paper):
```
Scenario where a previous leader's entry is replicated to a majority
but is later overwritten by a new leader:

Leader L1: log = [T1:a, T2:b]  (T1, T2 = terms 1, 2)
L1 sends T2:b to servers S1 and S2 (majority achieved!)
L1 crashes before committing.

New leader L2 (term 3): log = [T1:a]
L2 can overwrite T2:b on S1 and S2 with T3:c at index 2.
```

To prevent this: L2 must have received votes from a majority (including S1 or S2), and L2's log must be at least as up-to-date — handled by the log up-to-date vote check.

The rule: L2 will not commit the old T2:b entry even if it's on a majority. It waits until a T3 entry is committed. When T3 is committed (majority), T2:b is also implicitly committed (it precedes T3 in the log). This prevents the anomaly.

---

### Split Brain Prevention

**Split brain** occurs when two nodes both believe they are the leader and both accept writes → diverged state.

Raft prevents split brain by:

1. **Term-based authority**: Any leader receiving a message from a higher-term candidate immediately steps down to follower.
2. **Quorum for elections**: A new leader can only be elected with votes from a majority → the old leader (which is in a minority network partition) cannot also have majority → only one leader per term.
3. **Quorum for commits**: A leader can only commit an entry if a majority acknowledges it → a partitioned leader with a minority cannot commit → committed entries are safe.

**What if a leader is partitioned?**
- Partitioned leader: still thinks it's leader, but can't replicate to majority → no commits.
- Majority partition: elects a new leader (old leader's heartbeats don't reach the majority → election timeout fires).
- When old leader rejoins: it receives a message from the new leader with a higher term → steps down.
- During partition: old leader may have had client requests that it could not commit. Those clients will time out and retry to the new leader.

---

### Cluster Membership Changes

Adding or removing servers is dangerous in consensus algorithms (risk of two different majorities being active simultaneously).

Raft uses a **joint consensus** approach:
1. A transitional `C_old+new` configuration is first committed (both old and new configurations are used).
2. Then the `C_new` configuration is committed.
3. A server that is being removed can still vote until `C_new` is committed.

Alternative: Raft implementations often use **single-server changes** (add or remove only one server at a time) which is simpler and safe.

---

### Log Compaction: Snapshots

Logs grow unboundedly. Raft supports **snapshots** to compact the log:

1. A server takes a snapshot of its state machine state at log index N.
2. All log entries up to N are deleted.
3. The snapshot includes: last included log index, last included term, and the full state machine state.
4. If a follower is too far behind (its `nextIndex` is before the leader's log start), the leader sends the snapshot via `InstallSnapshot` RPC.

---

## Paxos vs Raft: Detailed Comparison

### Conceptual Differences

| Aspect | Paxos (Multi-Paxos) | Raft |
|--------|---------------------|------|
| Core abstraction | Choose a value per slot independently | Append entries to a replicated log |
| Leader | Implicit (just one proposer at a time) | Explicit, well-defined leader state |
| Leader election | Not specified by algorithm | Built-in (RequestVote, election timeout) |
| Log ordering | Each slot decided independently | Strong leader: all entries flow through leader |
| Log gaps | Possible (holes in log) | Not possible (leader fills gaps sequentially) |
| Randomization | Not required (but used for liveness) | Random election timeouts (required) |
| Phase 1 frequency | Once per leadership period (amortized) | Implicit (RequestVote = election) |
| Log repair | Complex (need per-slot recovery) | Simple (leader overwrites follower log) |
| Understandability | Difficult (even experts disagree on details) | Designed for understandability |

---

### Safety Mechanism Comparison

**Paxos Safety**:
- Quorum intersection guarantees agreement.
- If a value is chosen, any future proposer will discover it in Phase 1 and must re-propose it.
- Safety comes from the "must use previously accepted value" rule.

**Raft Safety**:
- Leader completeness: A leader has all committed entries.
- Guaranteed by the "up-to-date" vote check in elections.
- Only one leader at a time (term + quorum).
- Log matching property ensures consistent logs.

---

### Liveness Comparison

**Paxos Liveness Issues**:
- Dueling proposers (livelock) — requires randomized backoff or stable leader.
- Network partition: if fewer than majority available → no progress (acceptable, per FLP).
- Leader failure: new leader must re-run Phase 1 for all uncommitted slots.

**Raft Liveness**:
- Randomized election timeouts minimize dueling elections.
- Leader failure: new election within ~election_timeout (150–300ms typical).
- Requires majority available (same as Paxos).
- Guaranteed progress as long as majority is up and messages eventually delivered.

---

### Performance Comparison

Both algorithms require the same number of message round trips for the normal case (one round trip from leader to majority, plus application):

| Operation | Paxos (Multi-Paxos, stable leader) | Raft |
|-----------|-------------------------------------|------|
| Normal write | 1 RTT (Accept → majority) | 1 RTT (AppendEntries → majority) |
| Leader election | Phase 1 + Phase 2 for each slot + possible retries | 1 RTT (RequestVote → majority) |
| Log repair | Complex per-slot recovery | Linear scan backward, O(n) messages |
| Snapshot install | Not specified | InstallSnapshot RPC |

---

### Implementation Complexity

**Paxos**:
- Many independent implementations differ in non-trivial ways.
- Google Chubby (Paxos), Apache ZooKeeper (ZAB, Paxos-like), Google Spanner (Paxos Groups).
- Subtle bugs are easy to introduce.
- The paper itself is ambiguous on many implementation details.

**Raft**:
- One canonical paper with a clear specification.
- Reference implementation: etcd/raft, hashicorp/raft, tikv/raft-rs.
- Easier to verify with TLA+ formal specification (Raft has a published TLA+ spec).
- Well-understood membership change protocol.

---

### When to Use Each

**Use Raft** (for new systems):
- Starting a new distributed system that needs consensus.
- Want a well-understood, well-tested implementation (etcd, Consul, CockroachDB).
- Need to implement yourself (Raft is implementable; Paxos is risky).

**Paxos still appears in**:
- Google internal systems (Chubby, Spanner, Megastore).
- Systems built before Raft existed.
- Research contexts and formal proofs.
- ZAB (ZooKeeper Atomic Broadcast) — Paxos-inspired, used in ZooKeeper/Kafka.

---

### Common Misconceptions

1. **"Raft is different from Paxos"**: They are equivalent in terms of safety and fault tolerance (both require a majority quorum, both are safe with f failures in a 2f+1 cluster). Raft is a more prescriptive and understandable specification of the same consensus family.

2. **"Consensus gives linearizability automatically"**: Consensus provides agreement on the log ordering. You still need to implement reads correctly (a stale leader might serve stale reads). Etcd uses "read index" optimization; CockroachDB uses lease-based reads to ensure linearizability.

3. **"Adding more nodes makes consensus faster"**: More nodes = larger majority quorum = more round trips needed. Consensus performance often degrades with more nodes. Typical production: 3 or 5 nodes.

4. **"Paxos/Raft handles Byzantine failures"**: No. Both algorithms handle **crash failures** (nodes stop responding). Neither handles **Byzantine failures** (nodes lie, send malicious/incorrect messages). Byzantine fault tolerance requires different algorithms (PBFT, Tendermint, HotStuff).

---

## Key Takeaways

1. **Consensus = agreement on a value in the presence of failures**. Requires: Agreement (all non-faulty nodes decide the same), Validity (decided value was proposed), Termination (all non-faulty nodes eventually decide).

2. **Paxos two phases**: Phase 1 (Prepare/Promise) establishes authority and discovers previous choices. Phase 2 (Accept/Accepted) proposes and commits a value. The key rule: if any acceptor previously accepted a value, the proposer MUST re-propose that value.

3. **Multi-Paxos amortizes Phase 1**: A stable leader sends Prepare once for all future slots. Each subsequent command only needs one round trip (Phase 2 only). This is the optimization that makes Paxos practical for replicated logs.

4. **Paxos safety**: Quorum intersection guarantees no two different values can be chosen. If v is chosen by majority M1, any future Phase 1 to majority M2 will encounter at least one node from M1 → proposer is forced to re-propose v.

5. **Raft terms** are a logical clock. No two leaders can exist in the same term. A server receiving a higher-term message immediately steps down. This prevents split-brain.

6. **Raft election**: Candidate wins with majority votes. Vote granted only if candidate's log is at least as up-to-date as voter's. This ensures the new leader has all committed entries (leader completeness property).

7. **Raft log replication**: All entries go through the leader. The leader's log is the authoritative source. Inconsistent follower logs are overwritten by the leader (safe because inconsistent entries were never committed).

8. **Log Matching Property**: If two logs have an entry with the same (index, term), then all preceding entries are identical. Proven by induction on the AppendEntries consistency check.

9. **Split brain prevention** in Raft: Only one leader per term (quorum for election); commits require quorum (leader with minority partition cannot commit); old leader steps down when it sees higher-term messages.

10. **Raft vs Paxos**: Equivalent in safety/fault tolerance. Raft is more prescriptive, decomposed into understandable subproblems (election, replication, safety), and easier to implement correctly. Paxos has more theoretical elegance but is ambiguous on many implementation details.

11. **Quorum size**: Both algorithms tolerate f failures with 2f+1 nodes (majority = f+1). Increasing cluster size increases fault tolerance but increases quorum size → more round trips. Production deployments typically use 3 nodes (1 failure) or 5 nodes (2 failures).

12. **Neither Paxos nor Raft is Byzantine fault tolerant**. For BFT consensus (nodes can send incorrect data), use PBFT (3f+1 nodes for f Byzantine failures), Tendermint, or HotStuff (used in blockchains like LibraBFT/DiemBFT).
