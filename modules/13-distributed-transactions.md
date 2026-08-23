# Module 13 — Distributed Transactions: 2PC, Sagas, Outbox, Idempotency

> **TL;DR:** Module 06 showed how one database guarantees atomicity within
> itself, using a WAL. But what happens when one logical operation must
> update *two different databases* (or a database and a message queue)
> atomically — e.g., "debit this account and credit that one," where the
> two accounts live in different services? There's no single WAL spanning
> both. This module — closing out Part III — covers the classical answer
> (Two-Phase Commit), why it's mostly avoided at scale, and the patterns
> that actually dominate in practice (Sagas, the Outbox pattern), all
> built on rigorous idempotency — tying together nearly everything Part
> III has covered.

---

## 1. The problem: atomicity without a shared WAL

A **distributed transaction** spans multiple independent
resources — separate databases, services, or a database and a message
queue — that need to either *all* commit their part or *all* roll back,
exactly like Module 06's ACID atomicity, but now across systems with no
single, shared log to coordinate through.

The classic motivating example: transferring money between two accounts
held in two different microservices' databases. If you debit account A's
database successfully but then the credit to account B's database fails
(network error, service crash, whatever), you've now permanently lost
money from the system — a partial failure that violates atomicity, and
there's no single database transaction that could have wrapped both
operations, since they're in genuinely separate systems.

> **⚠️ Trap:** "Just wrap both database calls in application code with a
> try/catch and roll back manually if the second one fails" doesn't
> actually solve this — if the *first* operation already committed and
> the process crashes before the compensating rollback can run, you're
> left in exactly the same inconsistent state. Distributed transactions
> are hard precisely because Module 00's "failure is not an edge case"
> principle applies at every single step of a multi-step process, not just
> the obvious ones.

---

## 2. Two-Phase Commit (2PC): the classical, strict approach

**2PC** coordinates a distributed transaction across multiple
**participants** (the databases/services involved) via a **coordinator**,
in two phases:

### 2.1 Phase 1: Prepare

The coordinator asks every participant: "can you commit this?" Each
participant does everything necessary to *guarantee* it can commit if
told to (acquiring locks, writing to its own WAL as a "prepared" but not
yet finalized state) and replies **yes** or **no**.

### 2.2 Phase 2: Commit or Abort

- If **all** participants said yes, the coordinator tells everyone to
  **commit** — each participant finalizes its prepared change.
- If **any** participant said no (or didn't respond in time), the
  coordinator tells everyone to **abort** — each participant rolls back
  its prepared change.

This achieves atomicity: either every participant commits, or every
participant rolls back — no partial outcome, matching Module 06's
atomicity guarantee, now across systems.

### 2.3 Why 2PC is a blocking, availability-hostile protocol

This is the critical weakness that explains why 2PC is largely avoided at
scale, and it's a direct, concrete instance of Module 11's CAP/PACELC
framing:

- **The coordinator is a single point of failure during the protocol.**
  If the coordinator crashes after participants have said "yes" (prepared)
  but before sending the final commit/abort decision, every participant is
  stuck **holding its locks indefinitely**, unable to unilaterally decide
  to commit or abort on its own (it doesn't know what the other
  participants decided, or whether the coordinator will eventually
  recover and tell it) — this is precisely "blocking."
- **Locks held during Phase 1 reduce availability for everyone else**
  trying to touch the same data, for the entire duration of the protocol —
  including any period the coordinator is stalled or crashed.
- 2PC is, in CAP/PACELC terms, an extreme **CP/PC** choice: it prioritizes
  strict atomicity so strongly that it's willing to make the *entire
  transaction, and every resource it touches, completely unavailable*
  rather than risk any inconsistency — a cost most large-scale systems
  find unacceptable in practice, especially as the number of participants
  (and thus the probability that *something* fails mid-protocol) grows.

> **🎤 Interview Angle:** "Why not just use 2PC?" is a very fair, common
> follow-up once a candidate proposes a multi-service atomic operation.
> The strong answer names the blocking/coordinator-SPOF problem
> specifically (not just "it doesn't scale," which is vague), and
> connects it explicitly to the CAP/availability cost from Module 11 —
> this is exactly the kind of connective, precise answer this
> curriculum has been building toward.

---

## 3. Sagas: giving up atomicity for a sequence of compensable steps

A **Saga** takes a fundamentally different approach: instead of one
atomic all-or-nothing transaction, break the operation into a **sequence
of local transactions**, each in its own service/database (using that
service's own normal ACID guarantees, Module 06, for just its own step) —
and if a later step fails, run **compensating transactions** that
semantically undo the effects of the steps that already succeeded, in
reverse order.

### 3.1 Example: the money transfer, as a Saga

1. Local transaction: debit account A. (Committed, normally, in A's own
   database.)
2. Local transaction: credit account B. If this **fails**...
3. **Compensating transaction:** credit account A back the same amount
   (undoing step 1's effect) — not a database rollback (that transaction
   already committed and is gone), but a **new, separate transaction**
   that achieves the equivalent effect of undoing it.

### 3.2 The crucial difference from real rollback

A compensating transaction is not a true rollback — it's a **new forward
operation** that happens to cancel out a prior one. This has a real
consequence: **there is a window of time during which the intermediate,
inconsistent-looking state (account A already debited, account B not yet
credited) is genuinely visible** to anyone reading the data during that
window — Sagas explicitly give up Module 06's Isolation guarantee (no
partial transaction visible) in exchange for avoiding 2PC's blocking/
availability cost. This is Module 11's trade-off framing again: Sagas
choose availability/liveness over the strict isolation 2PC (at great
availability cost) provides.

> **⚠️ Trap:** Not every operation can be cleanly compensated. "Send a
> confirmation email" has no meaningful undo. "Charge a credit card" can
> be compensated with a refund, but a refund is not identical to "the
> charge never happened" (it has its own processing delay, potential fees,
> and is itself a visible, auditable event) — designing a correct Saga
> requires each step's compensating action to be genuinely well-defined
> and, ideally, tolerable as a real, visible business event, not assumed
> to be a clean, invisible undo.

### 3.3 Orchestration vs. choreography

- **Orchestration:** a central coordinator service explicitly calls each
  step in sequence and explicitly triggers compensating transactions on
  failure — easier to understand and monitor as a single defined
  workflow, but reintroduces a central component (though notably *not*
  one that blocks/holds locks the way a 2PC coordinator does — it's just
  directing already-independently-committed local transactions, so its
  own failure doesn't leave participants stuck holding locks the way a
  2PC coordinator's failure does).
- **Choreography:** each service reacts to events published by the
  previous step (Module 15's event-driven patterns) and independently
  decides what to do next (including triggering its own compensating
  action if it detects a failure downstream) — no central coordinator,
  but the overall flow logic is now implicitly scattered across many
  services' event-handling code, which can become hard to trace/debug as
  the number of steps grows.

> **🎤 Interview Angle:** "Design an order-processing flow spanning
> inventory, payment, and shipping services" is a canonical Saga scenario.
> A strong answer explicitly proposes Sagas over 2PC (naming why), picks
> orchestration or choreography with a stated reason (orchestration for
> observability/simplicity of a well-defined workflow; choreography for
> loose coupling if steps are added/changed frequently by different
> teams), and names at least one step's specific compensating action.

---

## 4. The Outbox pattern: solving the "dual write" problem

A extremely common, specific instance of the distributed transaction
problem: a service needs to **both** update its own database **and**
publish an event/message (e.g., to Kafka, Module 15) about that change —
and these are two separate systems (the database and the message broker),
so a crash between the two operations leaves them inconsistent (the DB
updated but no event published, or an event published for a DB write that
then failed/rolled back) — this is called the **dual write problem**.

### 4.1 The Outbox pattern's mechanism

Instead of writing to the database *and* separately publishing to the
message broker, the service does only **one** atomic operation: write
both the actual data change *and* a row representing "the event to be
published" into the **same local database transaction** (an `outbox`
table, in the same database, updated atomically alongside the real data —
trivially achievable since it's all one normal, local ACID transaction,
Module 06). A **separate background process** (often implemented via
**Change Data Capture**, Module 16, watching the outbox table for new
rows) then reads unpublished outbox rows and actually publishes them to
the message broker, marking them published once confirmed.

### 4.2 Why this works

The hard part (atomically doing two different-looking things: "update
real data" and "record that an event needs to be sent") has been reduced
to a **single local database transaction** — something Module 06's normal
ACID guarantees handle perfectly well, since both writes are now in the
*same* database. The separate concern (actually getting the event to the
message broker) is decoupled into an asynchronous step that can be safely
retried indefinitely without any atomicity concern, because retrying "try
to publish this already-durably-recorded outbox row again" is naturally
idempotent-*izable* (Section 5) — worst case, it's retried and the event
is published more than once, which downstream consumers must be built to
handle safely (again, Section 5), but the event is **never silently
lost** the way it could be under a naive dual-write.

> **🤖 AI/ML Callout:** The Outbox pattern's core move — "make the hard,
> atomicity-requiring part local and simple, push the failure-prone,
> cross-system part into an asynchronously-retried, idempotent-tolerant
> background process" — is the same shape of design as reliably triggering
> a downstream ML pipeline step (e.g., "when a new document is saved,
> ensure it eventually gets embedded and indexed into the vector store,
> Module 26"). Rather than trying to atomically save the document *and*
> synchronously call the embedding service in one operation (fragile, dual-
> write-prone), a production RAG ingestion pipeline typically records "this
> document needs embedding" durably alongside the save (an outbox-style
> row or an event), then lets an asynchronous, retry-safe worker actually
> perform the embedding and indexing — exactly the same pattern, just with
> "call an embedding model" in place of "publish to Kafka."

---

## 5. Idempotency: the property that makes retry-based recovery safe

Nearly every mechanism in this module — Saga compensating actions, Outbox
event republishing, retried service calls in general — relies on being
able to **safely retry an operation without knowing for certain whether
the previous attempt actually succeeded**. This is Module 00's
idempotency concept and Module 03's idempotency keys, now revealed as the
load-bearing property underneath essentially all of distributed
transaction handling, not just a nice-to-have for REST APIs.

### 5.1 At-least-once delivery is the default you must design for

Message brokers (Module 15) and retry-based communication generally
provide **at-least-once delivery** as their practical default (guaranteeing
**exactly-once** delivery across a genuinely distributed system is
extremely difficult and expensive — closely related to the same
consensus/coordination costs from Module 12, and most systems that claim
"exactly-once" actually achieve it by combining at-least-once delivery
*with* idempotent processing on the receiving end, rather than truly
preventing duplicates at the transport layer). This means: **any consumer
of an event, or any recipient of a retried request, must be built to
handle receiving the same message/request more than once, safely.**

### 5.2 Making non-idempotent operations idempotent

- **Idempotency keys** (Module 03): attach a unique ID to each logical
  operation; the receiver tracks which IDs it has already processed and
  skips/returns the cached result for duplicates.
- **Natural idempotency via design:** structure the operation itself to be
  inherently idempotent regardless of retries — e.g., "set the order
  status to SHIPPED" (idempotent — same end state no matter how many
  times applied) instead of "increment shipped-orders count by 1"
  (not idempotent) — the exact `SET x=5` vs. `x+=1` distinction from
  Module 00, now recognized as a *design choice* you can often make
  proactively, rather than a property you're stuck accepting or rejecting.
- **Deduplication windows:** track recently-processed message/request IDs
  for some bounded time window (not forever, for practicality), rejecting
  exact duplicates seen within that window — a pragmatic compromise when
  full idempotency-by-design isn't achievable for a given operation.

> **📐 Numbers:** This module's three major patterns (2PC, Sagas, Outbox)
> can be understood as three different answers to the exact same question
> Module 00 first raised: "how do you make an operation correct even when
> you can't be sure whether a previous attempt succeeded?" 2PC answers
> by preventing the ambiguity from ever existing (at a severe availability
> cost). Sagas and the Outbox pattern both answer by *accepting* the
> ambiguity (steps might be retried, events might be duplicated) and
> making every individual piece safely, idempotently retriable instead —
> which is why idempotency isn't just "one more topic" in this module, but
> the actual foundation the two more commonly-used-in-practice patterns
> are built on.

---

## Cheat Sheet (for fast revision)

- Distributed transactions span multiple independent systems with no
  shared WAL — a partial failure mid-operation can't be handled by a
  single database's normal ACID atomicity (Module 06).
- 2PC: coordinator asks all participants to prepare (phase 1), then
  commits or aborts everyone together (phase 2) — achieves strict
  atomicity, but is **blocking**: a coordinator crash after prepare
  leaves participants holding locks indefinitely, unable to decide alone.
  An extreme CP/PC choice (Module 11) — availability cost is why it's
  largely avoided at scale.
- Sagas: a sequence of independent local transactions, each with its own
  compensating transaction to run if a later step fails. Gives up strict
  isolation (the intermediate, "partially undone" state is genuinely
  visible) in exchange for avoiding 2PC's blocking/availability cost.
  Orchestration (central coordinator, easier to observe) vs. choreography
  (event-driven, no central coordinator, harder to trace) are the two
  implementation styles.
- Compensating transactions are new forward operations that cancel a
  prior effect, not true rollbacks — not every operation compensates
  cleanly (e.g., "send an email").
- Outbox pattern: solves the "dual write" problem (atomically updating a
  DB and publishing an event to a different system) by writing the event
  as a row in the *same* local DB transaction as the real data change,
  then asynchronously, idempotently publishing it via a background
  process (often CDC-based, Module 16) — reduces a cross-system atomicity
  problem to a single-database one plus a safely-retriable async step.
- Idempotency is the load-bearing property underneath all of this: since
  at-least-once delivery is the practical default (true exactly-once is
  prohibitively expensive), every retried/duplicated operation must be
  safe to apply more than once — via idempotency keys, naturally
  idempotent operation design (`SET` not `+=`), or bounded deduplication
  windows.

---

## Quiz

1. Explain precisely why 2PC is described as "blocking," walking through
   the specific failure scenario (coordinator crashes at a specific
   point) that causes participants to be stuck.
2. Connect 2PC's design explicitly to Module 11's CAP/PACELC framing —
   which side of the trade-off does it choose, and at what cost?
3. A Saga's compensating transaction for "charge a credit card" is
   "issue a refund." Explain why this is not the same as the charge
   "never having happened," and why this distinction matters for how
   Sagas relate to Module 06's Isolation guarantee.
4. Walk through the "dual write problem" precisely: what are the two
   separate systems involved, and what specific inconsistent outcomes
   are possible without the Outbox pattern?
5. Explain exactly how the Outbox pattern reduces a cross-system
   atomicity problem into a single-database atomicity problem — what's
   the "one atomic operation" it actually relies on, and why is that one
   operation safe when the original dual write wasn't?
6. Why is "the system provides exactly-once delivery" usually a
   simplification of what's actually happening under the hood? What two
   things are typically combined to produce that observed behavior?
7. Explain how "SET order status to SHIPPED" vs. "increment shipped-orders
   count by 1" is the same underlying distinction as Module 00's `SET
   x=5` vs. `x+=1` example — and explain why recognizing this as a
   proactive *design choice* (not just a property to detect) matters for
   building distributed-transaction-safe systems.

<details>
<summary><b>Answers — click to expand</b></summary>

1. 2PC is "blocking" because of the following specific scenario: in
   Phase 1, all participants respond "yes" (prepared) — meaning each has
   already acquired the necessary locks and written enough state to
   *guarantee* it can commit if told to, but hasn't yet actually
   finalized/committed. If the **coordinator crashes at this exact
   point** — after collecting all "yes" votes but before sending out the
   final commit/abort decision in Phase 2 — every participant is left in
   an ambiguous state: each one knows it voted "yes," but has no way to
   know whether every *other* participant also voted "yes" (in which case
   the correct outcome is commit) or whether some other participant voted
   "no" or never responded (in which case the correct outcome is abort).
   A participant cannot safely guess and unilaterally decide either way —
   guessing "commit" risks violating atomicity if another participant
   actually needed to abort, and guessing "abort" risks the same in the
   other direction. So each participant is forced to simply **wait**,
   continuing to hold whatever locks it acquired during Phase 1
   indefinitely, until the coordinator recovers and tells it the actual
   outcome — this is "blocking": the participants are stuck, unable to
   make forward progress or release their locks, for as long as the
   coordinator remains unavailable.

2. 2PC makes an extreme **CP (and PC, in PACELC terms)** choice: it
   prioritizes strict, all-or-nothing atomicity/consistency so strongly
   that it's willing to make the entire transaction — and every resource
   any participant is holding locked as part of it — completely
   unavailable to other operations for as long as necessary to guarantee
   that atomicity, including the entire duration the coordinator might be
   crashed or unreachable (per Question 1). This is the cost: unlike a
   typical CP system (Module 11) that sacrifices availability only on the
   minority side of an active partition, 2PC's blocking behavior means a
   *single* coordinator failure — even a brief one, with no partition
   involved at all — can stall every participant's held locks for an
   unbounded period, which is a substantially more severe and
   unpredictable availability cost than most large-scale systems are
   willing to accept, especially as more participants (and thus more
   chances for something in the protocol to fail) are added.

3. A refund is not equivalent to the charge never having happened because
   it is itself a distinct, new, visible transaction — it has its own
   processing delay (the customer may see both the original charge and,
   later, a separate refund on their statement, rather than nothing at
   all), can incur its own fees or processing friction depending on the
   payment provider, and is an independently auditable business event in
   its own right, not a clean, invisible erasure of the original charge.
   This matters for Sagas' relationship to Isolation (Module 06) because
   it illustrates concretely what "giving up Isolation" actually means in
   practice: during the window between the original charge committing and
   the refund compensating transaction executing, an observer (the
   customer checking their statement, a reconciliation system, etc.)
   can genuinely see the "in-between" state — charged, not yet refunded —
   which a strictly isolated transaction would never expose; Sagas
   explicitly accept this visible, real intermediate state as the cost of
   avoiding 2PC's blocking behavior.

4. The two separate systems are **the service's own database** and
   **a message broker** (or any other separate downstream system an event
   needs to be published to). Without the Outbox pattern, a service
   performing both operations as two independent steps can fail between
   them in either direction: (a) the database write commits successfully,
   but the process crashes (or the network call to the broker fails)
   before the event is actually published — resulting in a **silently
   lost event**, where the data changed but nothing downstream (e.g., a
   search index, an analytics pipeline, another service relying on that
   event) ever finds out; or (b) the event is published successfully to
   the broker, but the database write that was supposed to happen
   alongside it then fails or is rolled back — resulting in **a
   published event describing a change that never actually took effect**,
   which downstream consumers will incorrectly act on as if it were real.
   Both outcomes leave the two systems permanently, silently inconsistent
   with each other.

5. The Outbox pattern reduces the problem by writing **both** the real
   data change **and** a row representing "an event needs to be
   published, containing this payload" into the **same local database
   transaction**, targeting only the service's own single database — this
   is the "one atomic operation" it relies on. This is safe precisely
   because it's no longer a cross-system operation at all: it's an
   entirely ordinary, single-database, multi-row transaction, which
   Module 06's normal ACID atomicity guarantee already handles perfectly —
   either both the data row and the outbox row are committed together, or
   neither is, with no possibility of one succeeding without the other,
   since they're protected by the same database's own transaction
   mechanism. The genuinely cross-system, failure-prone part (actually
   getting the event delivered to the separate message broker) is then
   pushed into a **separate, asynchronous background step**, which is
   safe to retry indefinitely without any atomicity risk, because "has
   this specific outbox row been published yet" is a simple, idempotency-
   friendly question that doesn't require cross-system atomicity to answer
   correctly — worst case, a crash mid-publish just means the background
   process retries publishing that row again later, at most causing a
   harmless duplicate rather than ever silently losing the event.

6. "Exactly-once delivery" is usually a simplification because achieving
   **true** exactly-once delivery at the transport/messaging layer itself
   — where a message is guaranteed to arrive at the consumer precisely
   one time, no more, no less, even across network failures and retries —
   is extremely difficult and expensive, closely related to the same
   fundamental coordination costs consensus algorithms (Module 12) incur,
   since it effectively requires the sender and receiver to agree with
   certainty on delivery state despite an unreliable network. What
   systems that claim "exactly-once" typically actually provide is a
   combination of **(1) at-least-once delivery** at the transport layer
   (the message might be delivered more than once, particularly under
   retries after ambiguous failures) **and (2) idempotent processing** on
   the consumer side (the consumer safely recognizes and ignores/no-ops
   on duplicate deliveries, often via an idempotency key or deduplication
   window, Section 5.2) — the combination of "maybe delivered more than
   once" plus "processing a duplicate has no additional effect" produces
   an observable end-to-end effect that looks like exactly-once from the
   application's perspective, without requiring the much harder guarantee
   of literally-exactly-one-delivery at the transport level.

7. "SET order status to SHIPPED" and "SET x=5" are both operations whose
   end result is the same regardless of how many times they're applied —
   applying "set status to SHIPPED" twice (or ten times) leaves the order
   in exactly the same final state as applying it once, making it
   naturally idempotent. "Increment shipped-orders count by 1" and
   "x += 1" are both read-modify-write operations whose result depends on
   how many times they're applied — each additional application changes
   the outcome further, making them non-idempotent and dangerous to retry
   blindly without additional safeguards (like an idempotency key
   specifically preventing the *same* logical increment from being
   counted twice). Recognizing this as a proactive **design choice**
   matters because, unlike some operations where non-idempotency is
   unavoidable given what the operation fundamentally means (e.g., "append
   a new line item to this order" is inherently additive), many operations
   *can* be reformulated into an idempotent form at design time simply by
   choosing to express them as "set to this absolute end state" rather
   than "adjust relative to current state" — building a distributed-
   transaction-safe system means actively looking for these opportunities
   during design (favoring "SET" formulations wherever the business logic
   allows it) rather than only discovering after the fact, during an
   incident, that some operation wasn't safe to retry.

</details>

---

## What's next

This closes **Part III — Distribution**. **Module 14 — Load Balancing,
Proxies & Service Discovery** opens **Part IV — Scale and Traffic**,
shifting from "how do multiple machines agree on and coordinate shared
state" (Part III) into "how does traffic actually get routed to the right
machine among many, and how does a system stay resilient and performant
under real production load" — starting with the mechanisms that decide
which specific instance of a service handles any given request.
