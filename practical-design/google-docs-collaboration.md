# Real-Time Collaborative Editing: Google Docs Architecture

Real-time collaborative editing — multiple users simultaneously editing the same document with instant synchronization — is one of the most technically challenging problems in distributed systems. This document covers the two main algorithmic approaches (Operational Transformation and CRDTs), Google Docs' architecture, and the challenges of collaborative editing at scale.

---

## The Core Problem

When two users concurrently edit a document, their edits can conflict. The system must:
1. Apply both edits to reach the same final state on all clients (convergence).
2. Preserve the intent of each edit (not just blindly applying one or the other).
3. Do this in real-time with low latency.
4. Handle network partitions, reconnections, and offline editing.

**Example conflict:**
- Document: "Hello World"
- User A (position 5) inserts "Beautiful " → "Hello Beautiful World"
- User B (position 6) deletes "World" → "Hello "
- If both edits are received and applied naively in different orders, clients diverge.

---

## Operational Transformation (OT)

OT was first described by Ellis and Gibbs in 1989 (GROVE system). It became the dominant approach for collaborative text editing for two decades.

### Core Idea
- Every edit is represented as an **operation**: insert(position, character) or delete(position).
- When a concurrent operation is received, **transform** it against all operations that have been applied since the two users diverged.
- Transformation adjusts positions to account for previously applied operations.
- After transformation, applying the transformed operation produces the correct result.

### Transformation Functions

**Inclusion Transformation (IT):**
- `IT(op1, op2)` → `op1'` such that applying op1' after op2 achieves the same effect as applying op1 before op2.
- In other words: transform op1 to include the effect of op2 having already happened.

**Example — Insert vs Insert:**
- Document: "Hello World" (length 11)
- op1 = insert(5, " Beautiful") — insert at position 5
- op2 = insert(0, "Say: ") — insert at position 0 (applied first on server)
- IT(op1, op2): op2 inserted 5 characters before position 5, so op1 position shifts: insert(10, " Beautiful").
- Now applying transformed op1 after op2 gives: "Say: Hello Beautiful World" ✓

**Example — Delete vs Insert:**
- Document: "Hello" (length 5)
- op1 = delete(2, 1) — delete character at position 2 ('l')
- op2 = insert(0, "X") — insert at position 0 (applied first)
- IT(op1, op2): op2 inserted 1 character before position 2, so delete position shifts by 1: delete(3, 1).
- Result: "XHelo" → delete at position 3 → "XHeo" ✓

**Exclusion Transformation (ET):**
- `ET(op1, op2)` → `op1'` such that applying op1' excludes the effect of op2.
- Used for undo operations: given that op2 has been applied, produce op1' that achieves op1's intent without op2's contribution.
- More complex than IT; required for undo/redo in collaborative settings.

### Convergence and the CP1/CP2 Properties
- **CP1 (Convergence Property 1)**: for any two concurrent operations op1 and op2: `apply(apply(doc, op1), IT(op2, op1)) == apply(apply(doc, op2), IT(op1, op2))`.
- CP1 guarantees two clients converge after one round of transformation.
- **CP2**: more complex; required for multi-operation scenarios. `IT(IT(op1, op2), IT(op3, op2)) == IT(IT(op1, op3), IT(op2, op3))`.
- CP2 is hard to satisfy for all operation types — most OT algorithms have subtle CP2 violations that manifest as rare bugs.

### Causality Preservation
- Operations have causal relationships: op2 might depend on the result of op1.
- Causality tracked via vector clocks or operation IDs referencing parents.
- Operations must be transformed relative to their causal history, not just absolute time.
- Violation: applying op2 before its causal prerequisite op1 can produce nonsensical results.
- In Google Wave/Docs server: operations tagged with their parent state (document version at time of creation).

### Server-Based OT (Jupiter/Google's Approach)
- Challenge: peer-to-peer OT with N clients requires transforming against all pairs of concurrent operations — O(N²) complexity and CP2 violations.
- Solution: **centralized server** acts as single point of serialization.
- **Jupiter Protocol** (Nichols et al., 1995): each client maintains a single transformation path against the server state. Only two parties (client and server) need OT at any time.
- Every client maintains: local operations sent to server but not yet acknowledged (in-flight).
- On receiving server operation: transform it against in-flight local operations before applying locally.
- Server serializes all operations; all clients eventually converge to server's order.
- Google Docs uses a variant of this: server maintains the canonical document state; every operation is transformed against the server state and all concurrently submitted operations.

### OT in Google Wave (2009)
- Google Wave extended OT to rich text (XML-based "wavelets") and multi-party scenarios.
- Operations: retain(N), insertCharacters(text), deleteCharacters(text), insertElement, deleteElement.
- Server-based OT with a single server per wave.
- Wave was discontinued but the technical work influenced Google Docs.

### Limitations of OT
- Complex to implement correctly: subtle bugs in transformation functions lead to divergence.
- Hard to verify correctness: exhaustive testing of concurrent operation combinations is combinatorially explosive.
- Limited to text or simple data models: extending OT to rich text (bold, tables, images) requires defining transformations for every pair of operation types.
- Central server dependency: the Jupiter/Google approach requires a server to serialize operations; pure P2P OT at scale is unsolved.

---

## CRDT — Conflict-Free Replicated Data Types

CRDTs were formalized by Shapiro et al. in 2011. They provide a mathematical framework for data structures that can be replicated, updated concurrently, and merged deterministically without conflicts.

### Core Idea
- Design the data structure so that any two replicas can be merged and the result is the same regardless of merge order.
- No need for transformation functions or central coordination.
- Guaranteed convergence by mathematical construction.

### State-Based CRDTs (CvRDTs — Convergent)
- Replicas periodically exchange entire state.
- Merge function is commutative, associative, and idempotent (CvRDT merge).
- Example: G-Counter (grow-only counter): each node maintains its own counter; merge = take max of each node's count; total = sum of all.
- Example: 2P-Set (two-phase set): add-set and remove-set; element present if in add-set but not remove-set. Merge: union of both sets.
- Downside: transmitting full state is expensive for large structures.

### Operation-Based CRDTs (CmRDTs — Commutative)
- Replicas exchange operations (not full state).
- Operations must be commutative: applying them in any order gives the same result.
- Requires: exactly-once delivery (no duplicate operations), causal ordering.
- More network efficient; operations are small.
- Example: OR-Set (observed-remove set): each element tagged with unique tag; remove operation removes specific tag. Concurrent add and remove of same element: add wins (different tag).

### Last-Write-Wins Register (LWW-Register)
- Simplest CRDT: each update carries a timestamp; merge = take higher timestamp.
- Convergent: all replicas will have the same value after seeing all updates.
- Problem: concurrent updates — one update silently dropped. Acceptable for some use cases (last write wins is the intended semantics), not for collaborative editing where you want to preserve both edits.

### CRDT for Text Editing

**RGA (Replicated Growable Array):**
- Each character assigned a unique identifier (typically: (logicalTimestamp, nodeID)).
- Identifiers are globally ordered: total order on (timestamp, nodeID).
- On insert: character inserted relative to its left neighbor's ID.
- On delete: character "tombstoned" (marked deleted but kept for ordering).
- Merge: two replicas can merge by taking the union of all characters, sorted by ID, with tombstones applied.
- Convergence guaranteed by the total order on IDs.
- Example: insert 'A' at position 3 → stored as "insert after ID:(3, node1), char='A', ID:(5, node2)".

**LOGOOT / LSEQ:**
- Assign each character a position identifier that is fractional (between its neighbors).
- Position identifiers are unique and totally ordered.
- Insert: allocate a position between left and right neighbor.
- Problem: position identifiers grow over time (interleaving inserts at the same position requires ever-smaller fractions). LSEQ uses adaptive allocation to control growth.

**Automerge / Yjs (Modern CRDT libraries):**
- **Automerge** (JavaScript/Rust): CRDT library based on LSEQ-like text CRDT + JSON document CRDT. Used in collaborative apps.
- **Yjs**: performance-optimized CRDT for text, rich text, arrays, maps. Used in many collaborative editors (ProseMirror, Monaco Editor integration). Very fast; optimized binary encoding.
- **Diamond Types**: Ian Johnson's high-performance CRDT implementation in Rust; faster than Yjs in benchmarks.

### CRDT vs OT Comparison
| Dimension | OT | CRDT |
|-----------|-----|------|
| Convergence guarantee | Algorithm-dependent | Mathematical |
| Central server needed | For Jupiter-based | No (can be P2P) |
| Implementation complexity | High (CP1/CP2) | Moderate |
| Memory overhead | Low | Higher (metadata per character) |
| Offline support | Harder | Natural |
| History/undo | Complex | Depends on design |
| Rich text support | Hard | Automerge/Yjs handle it |
| Industry adoption | Google Docs, Etherpad | Figma, some newer apps |

---

## Google Docs Architecture

Google Docs has been running at scale since 2006 (acquired Writely). The architecture has evolved significantly.

### Document Model
- Documents represented as a structured sequence of "elements" in a tree: paragraphs, tables, lists, images.
- Each element has formatting attributes (bold, font size, color).
- Operations expressed in terms of this model: insert text, delete text, apply formatting to range, insert table, etc.

### Real-Time Sync Flow
1. User types a character in browser.
2. Browser JavaScript generates an operation (insert at position X with character Y).
3. Operation immediately applied locally (optimistic update — user sees change instantly).
4. Operation sent to Google's collaboration servers via HTTP long-polling or WebSocket.
5. Server receives operation; transforms it against any concurrent operations from other users since the client's known state.
6. Transformed operation stored in operation log; applied to server's canonical document state.
7. Server broadcasts transformed operation to all other connected clients.
8. Other clients receive operation; apply it to their local state (after transforming against their own in-flight operations).
9. Client that submitted operation receives acknowledgment; in-flight operation removed.

### Operational Transformation on Server
- Server maintains canonical document state and full operation history.
- Each operation tagged with its parent state version (which version of the document it was based on).
- On receiving op from client at version V: server has applied operations V, V+1, ... N since version V.
- Server transforms the incoming op against those N operations.
- Assigns it version N+1 and applies it.
- This is the Jupiter protocol in practice.

### Cursor Sharing
- Presence information (who is in the document, where their cursor is) is separate from document operations.
- Cursor positions are ephemeral: not stored in operation log, not subject to OT.
- Broadcast as separate "awareness" messages: userId, cursor position, selection range, color.
- Cursor positions updated frequently (on every keystroke navigation) but displayed with low priority.
- On receipt: cursor position adjusted if preceding document operations shifted positions.
- Cursor colors assigned per-user from a palette; shown in the document and user list.

### Comment Threads
- Comments attached to a text range (anchor position).
- Comment threads stored separately from document body; document has a reference to comment ID.
- On collaborative edit: if the anchor text is edited or deleted, comment must re-anchor or be marked "orphaned."
- Comment resolution, replies, and emoji reactions are separate data types with their own sync.

### Revision History
- Every version of the document is stored (all operations in order).
- "Named versions" can be explicitly saved by users.
- Any version can be restored.
- Diff between versions: replay operations from version A to version B.
- Storage: operation log compacted periodically; full snapshots taken at intervals for fast access to recent history.
- Privacy: revision history visible to all editors; viewers with link-only access cannot see revision history.

### Offline Support
- Service Worker + IndexedDB enables offline editing in browser.
- Changes made offline stored locally in IndexedDB as operations.
- On reconnect: offline operations sent to server; server transforms against operations that happened while offline.
- This is exactly the same OT mechanism as online editing, but with a longer divergence period.
- Conflict presentation: if the same text was edited both online (by another user) and offline (by this user), OT resolves it; sometimes the result is unexpected and users must manually reconcile.

---

## Collaborative Editing Challenges

### Network Partitions
- If client loses connectivity, its local buffer of pending operations grows.
- On reconnect: must replay all buffered operations through server transformation.
- For long partitions (hours offline): large catch-up burst; transformation must handle many operations correctly.
- Operational log must be retained server-side for at least as long as clients might be offline.

### Latency and Perceived Responsiveness
- Typing latency must be imperceptible: <16ms to update local display (one frame at 60fps).
- Local (optimistic) application of operations achieves this — user sees their own edits immediately.
- Remote user edits visible in ~100–300ms depending on network (real-time collaboration bandwidth: very low, just operation messages).
- Reducing server round-trip for acknowledgment: batching multiple keystrokes into one operation before sending.

### Conflict Resolution User Experience
- Most conflicts (concurrent inserts) are resolved by OT without user visibility.
- Occasionally: two users edit the same word → characters interleaved in unexpected way.
- Google Docs does not surface "merge conflicts" to users — all conflicts are auto-resolved.
- For structured data (tables, images): OT/CRDT must handle structural conflicts gracefully.

### Cursor Tracking
- When another user inserts text before your cursor, your cursor position must shift.
- This requires transforming cursor positions using the same operations applied to document content.
- Cursor is an ephemeral range; must be re-adjusted on every received operation.
- Implementation: cursor stores (operationID, offset) pairs, not absolute positions — resolves correctly on transformation.

### Scale Considerations
- Google Docs: a single large document with 100+ concurrent users is unusual but must be handled.
- Server-side: per-document state machine managing operations and transformation.
- Operations log: append-only, durable storage; must handle spikes in collaborative activity.
- Fanout: broadcasting each operation to all connected clients. N users = N sends per operation. At 100 users, this is fine; at 10,000 users it becomes a broadcast problem (live events use different architecture).

---

## Key Takeaways

1. **Operational Transformation** requires a central server for practical implementations (Jupiter model) — it serializes all operations at the server, eliminating the exponential complexity of peer-to-peer OT.
2. **CP1 and CP2** are the convergence properties OT must satisfy; CP2 is extremely hard to get right and historically the source of subtle bugs in OT implementations.
3. **CRDTs provide mathematical convergence guarantees** without a central server, making them naturally suited for offline-first and peer-to-peer scenarios.
4. **CRDT text types (RGA, LSEQ)** assign unique identifiers to each character; these identifiers establish a total order enabling deterministic merge from any two replicas.
5. **Yjs and Automerge** are the mature CRDT libraries used in production today; Yjs is particularly performant and widely integrated with rich-text editors.
6. **Optimistic local application** is critical for UX: users must see their own edits immediately regardless of server round-trip time.
7. **Cursor positions are separate from document operations** — they are ephemeral presence data broadcast on a different channel, but still need position adjustment when document operations shift text.
8. **Offline support reuses the same OT/CRDT machinery** as real-time online editing — offline is just a longer divergence period followed by a catchup sync.
9. **Revision history in Google Docs** is implemented by storing the full operation log; any version can be reconstructed by replaying operations up to that point.
10. **Google Docs chose OT over CRDTs** historically (before CRDT libraries matured); newer collaborative tools (Figma, Linear, Notion) increasingly use CRDT-based approaches.
