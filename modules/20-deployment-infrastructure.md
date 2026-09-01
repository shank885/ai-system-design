# Module 20 — Deployment & Infrastructure: Containers, K8s, Canary, Multi-Region, DR

> **TL;DR:** Every module so far has described *what* a system should do
> — this module covers how it actually gets **packaged, scheduled, and
> kept running** on real infrastructure: containers (a lighter-weight
> isolation mechanism than Module 01's full process model), Kubernetes
> (the orchestrator that automates scheduling and self-healing across a
> fleet), deployment strategies that safely roll out changes using Module
> 19's observability signals to catch problems early, and finally how to
> architect for surviving the loss of an entire region, not just a single
> machine.

---

## 1. Containers: lightweight isolation, revisited from Module 01

Recall Module 01's process/thread distinction: processes are isolated
(separate memory address spaces) but heavyweight to fully virtualize
(a full VM duplicates an entire OS kernel, drivers, etc.). **Containers**
sit at a useful middle point: they share the host machine's OS kernel
(unlike a VM, which virtualizes an entire separate OS) but use kernel
features (Linux namespaces and cgroups) to give each container its own
isolated view of the filesystem, network, and process list, plus resource
limits (CPU, memory) — isolation similar in spirit to Module 01's process
isolation, but achieved more cheaply, without needing a full OS per
isolated unit.

- **Container image:** a packaged, immutable snapshot containing an
  application and everything it needs to run (dependencies, runtime,
  configuration) — the same image runs identically regardless of the
  underlying host's own OS/library versions, directly solving the
  classic "it works on my machine" problem by eliminating environment
  drift between development, testing, and production.
- **Container vs. VM, precisely:** a VM virtualizes hardware and runs a
  full separate OS kernel per VM (heavier, slower to start, stronger
  isolation boundary); a container virtualizes at the OS level, sharing
  the host kernel across all containers on that machine (lighter, starts
  in roughly milliseconds to seconds rather than a VM's tens of seconds
  to minutes, but with a technically thinner isolation boundary since a
  kernel-level vulnerability could, in principle, affect multiple
  containers sharing that kernel).

> **🎤 Interview Angle:** "Why use containers instead of VMs for
> microservices?" reduces to this trade-off: containers' lighter weight
> and faster startup directly enable the kind of rapid, elastic scaling
> and frequent deployment this curriculum's later modules (Module 14's
> load balancing across many instances, this module's deployment
> strategies) assume is cheap and fast — if spinning up a new instance
> took the minutes a VM might, canary deployments (Section 3) and
> autoscaling would be far less practical.

---

## 2. Orchestration: why you need Kubernetes at scale

Running a handful of containers manually is easy; running hundreds or
thousands across many machines, each needing to be scheduled onto
available capacity, restarted on failure, and discovered by other
services, requires automation — this is what a **container orchestrator**
(Kubernetes, the dominant standard) provides.

### 2.1 Core concepts, briefly (this is a system design curriculum, not a
Kubernetes course — the point is recognizing what problem each concept
solves)

- **Pod:** the smallest deployable unit — one or more tightly-coupled
  containers that always run together on the same machine (e.g., an
  application container plus a helper "sidecar" container).
- **Deployment:** describes the *desired state* (e.g., "run 5 replicas of
  this pod") — Kubernetes continuously works to reconcile actual state
  toward this desired state, automatically restarting failed pods or
  rescheduling them onto healthy machines if one fails, without a human
  needing to intervene (**self-healing**, a concrete, automated
  application of Module 12's failure detection and Module 14's health
  checks).
- **Service:** a stable network identity/address for a set of pods that
  may individually come and go (as they're restarted or rescheduled) —
  this is Kubernetes's built-in **service discovery** mechanism (Module
  14), automatically keeping track of which pod IPs are currently healthy
  and routing traffic accordingly.
- **Scheduler:** decides which physical machine each pod should run on,
  based on resource requirements and availability — Module 04/16's data
  locality principle has an analog here: the scheduler can also consider
  data/resource locality (e.g., scheduling a pod near a GPU it needs, or
  near data it will process) when making placement decisions.

> **🤖 AI/ML Callout:** GPU scheduling in Kubernetes is a distinctive,
> important variant of Section 2.1's scheduler concept: GPUs are scarce,
> expensive, and often can't be subdivided as flexibly as CPU/memory
> (a pod typically needs a whole GPU, or a specific fraction via more
> specialized sharing mechanisms), making GPU-aware scheduling a real,
> distinct challenge in production ML infrastructure — directly connecting
> to Module 25's GPU batching/scheduling discussion, but at the
> infrastructure-provisioning layer rather than the request-batching layer.

### 2.2 Kubernetes as the practical embodiment of earlier modules

Much of what Kubernetes automates is a direct, concrete implementation
of concepts already covered abstractly:

- **Horizontal Pod Autoscaling** — automatically adjusting the number of
  running pod replicas based on observed load (CPU, custom metrics) — a
  direct, automated version of Module 14's "add more instances to handle
  more load" and Module 17's admission-control-adjacent capacity
  management, now driven by real-time metrics (Module 19) rather than
  manual intervention.
- **Liveness and readiness probes** — Kubernetes's specific
  implementation of Module 14's active health checks, distinguishing
  "is this container alive at all" (liveness — restart if failing) from
  "is this container ready to receive traffic right now" (readiness —
  temporarily remove from load balancing if failing, without necessarily
  restarting it) — a precise, useful distinction Module 14's general
  health check discussion didn't need to make explicit, but that matters
  in practice (e.g., a container might be alive but still warming up a
  cache before it's ready to serve traffic well).

---

## 3. Deployment strategies: safely rolling out change

Every deployment strategy answers the same underlying question: **how do
you replace a running system's code with new code, while minimizing the
blast radius if the new code turns out to be broken** — directly using
Module 19's observability signals to detect trouble, and Module 18's
resiliency thinking about limiting blast radius, now applied to the
deployment process itself rather than runtime dependency failures.

### 3.1 Rolling deployment

Replace old instances with new ones gradually, a few at a time, rather
than all at once — at any given moment during the rollout, some
instances run the old version and some run the new version, with load
balancing (Module 14) spreading traffic across both. If the new version
is broken, only a fraction of traffic is affected at any point, and the
rollout can be paused/reversed before every instance is replaced.

- **⚠️ Trap:** during a rolling deployment, requests can be served by
  *either* the old or new version essentially at random (whichever
  instance the load balancer happens to route to) — if the old and new
  versions have any behavioral incompatibility (e.g., a changed API
  response format, or a database schema change not yet backward-compatible
  with the old code still running), users can experience inconsistent
  behavior mid-rollout. This is exactly why Module 03's "additive-only,
  backward-compatible schema evolution" guidance matters so much in
  practice — a rolling deployment implicitly requires the old and new
  versions to coexist correctly for the rollout's duration.

### 3.2 Blue-Green deployment

Run two complete, identical production environments ("blue" = current
live version, "green" = new version) — deploy and fully test the new
version in the green environment while blue continues serving all live
traffic, then switch all traffic to green atomically (e.g., via a load
balancer or DNS change) once green is verified healthy.

- **Pros:** avoids the mixed-version-coexistence problem from Section 3.1
  entirely (traffic is either 100% on blue or 100% on green, never mixed)
  and enables a fast, clean rollback (just switch back to blue).
- **Cons:** requires running **two full production environments**
  simultaneously (at least during the transition), doubling
  infrastructure cost for that period.

### 3.3 Canary deployment

Route a small percentage of real traffic (e.g., 1-5%) to the new version,
while the vast majority continues on the old version — closely monitor
the canary's Module 19 SLIs (error rate, latency) against the stable
version's baseline, and only proceed to roll out further (eventually to
100%) if the canary's metrics look healthy; automatically (or manually)
**roll back** if they don't.

- This is the deployment strategy most directly and explicitly built
  around Module 19's observability framework — a canary deployment's
  entire safety mechanism *is* comparing real-time SLIs between two
  versions and making an automated or human decision based on that
  comparison, tying this module concretely back to the previous one.
- **📐 Numbers:** if a canary deployment catches a bug affecting 100% of
  requests to the new version, but that version is only receiving 2% of
  total traffic, the actual user-facing impact is capped at roughly 2% of
  total requests, for roughly however long detection and rollback take —
  a direct, quantifiable illustration of "limiting blast radius," the
  same principle as Module 18's bulkheads, now applied to deployment risk
  instead of runtime dependency failure.

> **🎤 Interview Angle:** "How would you safely roll out a risky change to
> a model serving system?" (Module 25/27) is directly answerable via
> canary deployment: route a small percentage of live inference traffic
> to the new model version, compare its actual production accuracy/
> latency/error metrics against the currently-serving model, and only
> proceed with a full rollout once the new model's real-world performance
> is confirmed — this is a very common, practical real-world ML
> deployment pattern, not just a general software engineering one.

---

## 4. Multi-region architecture: surviving the loss of an entire region

Everything from Module 09 (replication) through Module 14 (load
balancing) can be deployed within a single region; **multi-region**
architecture extends these same patterns across multiple, geographically
distinct regions, for two distinct reasons: **latency** (serving users
from a region physically close to them, Module 00's cross-continent
round-trip problem again) and **disaster recovery** (surviving the
complete loss of one entire region, not just one machine or one data
center's individual rack).

### 4.1 Active-Passive (a.k.a. Active-Standby)

One region actively serves all live traffic; one or more other regions
maintain a replicated copy of data (Module 09's replication, at
region-scale) and stand ready to take over if the active region fails,
but don't serve live traffic under normal conditions.

- **Pros:** Simpler — no need to solve Module 09's multi-leader write
  conflict problem, since only one region ever accepts writes at a time.
- **Cons:** The standby region's capacity sits mostly idle/unused
  under normal conditions (a real cost), and **failover** to the standby
  region takes time (Section 5's RTO) and can lose recent, not-yet-
  replicated writes (Section 5's RPO) — precisely Module 09's
  asynchronous-replication data-loss risk, now at the scale of an entire
  region's worth of traffic rather than a single database's followers.

### 4.2 Active-Active

Multiple regions **simultaneously** serve live traffic, each with its own
local write path — this is Module 09's **multi-leader replication**,
applied at the region level, inheriting exactly the same write-conflict
resolution requirement (LWW, application-level merge, or CRDTs) discussed
there, now needed because two different regions can genuinely accept
conflicting writes for the same data independently and concurrently.

- **Pros:** No idle standby capacity (every region is doing useful work
  all the time), lower latency for users near any active region (Module
  02), and better resilience (losing one region doesn't require a
  failover process at all — the remaining active regions simply continue
  serving, absorbing the failed region's traffic).
- **Cons:** Genuinely harder to build correctly — inherits every
  challenge Module 09 raised about multi-leader replication's conflict
  resolution, now at a scale and latency (cross-region replication delay)
  where those conflicts are more likely and slower to reconcile.

> **🎤 Interview Angle:** "Should this system be active-active or
> active-passive across regions?" is directly Module 09's single-leader-
> vs-multi-leader trade-off, now scoped to entire regions — a strong
> answer explicitly makes this connection rather than treating multi-
> region architecture as an unrelated, brand-new topic, and picks based
> on whether the system can tolerate/resolve write conflicts (favoring
> active-active) or genuinely needs a single, unambiguous writer at all
> times (favoring active-passive, accepting its idle-capacity cost and
> failover risk).

---

## 5. Disaster recovery: RTO and RPO

Two standard metrics precisely define a system's disaster recovery
requirements and directly determine which architecture (Section 4) is
actually necessary:

- **RTO (Recovery Time Objective):** how long the system is allowed to be
  *down* after a disaster before service is restored. A low RTO (minutes)
  requires infrastructure that can fail over quickly (active-active, or a
  well-automated, pre-tested active-passive failover); a high RTO (hours)
  affords a simpler, slower, manual recovery process.
- **RPO (Recovery Point Objective):** how much *data* the system is
  allowed to lose, measured as a time duration (e.g., "we can tolerate
  losing up to 5 minutes of the most recent writes"). A low RPO (seconds)
  requires synchronous or near-synchronous cross-region replication
  (Module 09's synchronous replication trade-off, at a much larger
  latency cost given the distances involved); a high RPO (hours) affords
  periodic, cheaper batch backups instead.

> **📐 Numbers:** These two numbers, agreed upon upfront as actual
> business/product requirements (not engineering guesses), directly
> determine architecture cost: an RPO of "zero data loss" essentially
> requires synchronous cross-region replication for every write, which
> (Module 02's cross-continent latency) can add hundreds of milliseconds
> to *every single write*, everywhere, permanently — a substantial,
> ongoing cost that's only justified if the business genuinely cannot
> tolerate losing any data under any circumstances (e.g., certain
> financial transaction systems). A more lenient RPO of "5 minutes" might
> instead be satisfied by asynchronous replication with a bounded
> replication lag SLA, at a small fraction of the synchronous approach's
> ongoing latency cost — this is exactly why RTO/RPO must be gathered as
> genuine requirements before choosing an architecture, echoing Module
> 00's opening point about clarifying non-functional requirements first.

---

## 6. Infrastructure as Code, briefly

**Infrastructure as Code (IaC)** — defining infrastructure (servers,
networking, Kubernetes configuration) in version-controlled configuration
files rather than manual, ad-hoc setup — matters for this module's topics
specifically because it makes deployment strategies (Section 3) and
disaster recovery (Section 5) actually *reliable and repeatable*: a
region failover, or standing up a new environment for blue-green
deployment, is only as trustworthy as the confidence that the
newly-provisioned infrastructure will be configured identically to what
it's replacing — manual setup introduces exactly the kind of untested,
error-prone inconsistency that makes disaster recovery drills (testing
your RTO/RPO assumptions *before* an actual disaster) essential practice,
not optional paranoia.

---

## Cheat Sheet (for fast revision)

- Containers share the host OS kernel (namespaces/cgroups for isolation)
  instead of virtualizing a full separate OS like a VM — lighter, faster
  to start, enabling the rapid scaling/deployment this module's later
  sections assume. Container images eliminate environment drift.
- Kubernetes automates scheduling, self-healing (reconciling actual state
  toward desired state), and service discovery across many containers —
  Pods (smallest unit), Deployments (desired state), Services (stable
  network identity for churning pods), Scheduler (placement, including
  GPU-aware scheduling for ML workloads).
- Deployment strategies, in increasing safety (and cost/complexity):
  Rolling (gradual replacement, but old/new versions coexist —
  requires backward-compatible changes), Blue-Green (two full
  environments, atomic switch, no mixed-version risk, 2x infra cost
  during transition), Canary (small % of real traffic to new version,
  compared against Module 19's SLIs before full rollout — the strategy
  most directly built on observability).
- Active-Passive (one region live, one standby) vs. Active-Active
  (multiple regions live simultaneously) is Module 09's single-leader-vs-
  multi-leader trade-off, applied at region scale — active-active needs
  the same conflict resolution machinery, active-passive is simpler but
  has idle capacity and failover risk (data loss, delay).
- RTO (how long can you be down) and RPO (how much data can you lose) are
  the two numbers that determine which multi-region architecture and
  replication strategy is actually required — low RPO needs synchronous
  cross-region replication (costly, adds latency to every write); higher
  RPO tolerance allows cheaper async replication or periodic backups.
- Infrastructure as Code makes deployment strategies and disaster
  recovery actually reliable/repeatable, rather than dependent on
  error-prone manual setup — a prerequisite for trustworthy DR drills.

---

## Quiz

1. Explain precisely why containers start faster than VMs, in terms of
   what each actually virtualizes, and connect this to why fast startup
   matters for the deployment strategies covered later in this module.
2. Explain the specific risk a rolling deployment introduces that a
   blue-green deployment avoids, and connect this risk to a specific
   guidance from Module 03.
3. A canary deployment routes 5% of traffic to a new version, which turns
   out to have a bug affecting every request it receives. Explain, using
   Module 19's SLI concept, how this bug is detected, and quantify the
   actual user-facing blast radius compared to a full rollout with the
   same bug.
4. Explain why "should this system be active-active or active-passive
   across regions" is fundamentally the same question as one from Module
   09, and state which specific problem active-active inherits as a
   result.
5. A financial system requires an RPO of zero (no data loss is
   acceptable under any circumstances). Explain what specific replication
   strategy this requires, and what cost it imposes on every single
   write, connecting your answer to a concept from Module 02.
6. Contrast RTO and RPO precisely — what does each actually measure, and
   give an example of a system where a low RTO but a relatively high RPO
   would be an acceptable, deliberate design choice.
7. Explain why liveness and readiness probes (Kubernetes's health check
   mechanisms) need to be distinguished from each other, using a concrete
   scenario where a container is alive but should not yet receive
   traffic.

<details>
<summary><b>Answers — click to expand</b></summary>

1. A VM virtualizes hardware and runs a **full, separate OS kernel** for
   every VM — booting a VM means booting an entire operating system from
   scratch, which takes real time (tens of seconds to minutes). A
   container instead **shares the host machine's existing, already-running
   kernel**, using kernel-level isolation features (namespaces, cgroups)
   to create an isolated view of the filesystem/network/processes without
   needing to boot a separate kernel at all — starting a container is
   closer to just starting a new isolated process on an already-running
   system, which takes milliseconds to a few seconds rather than an
   entire OS boot cycle. This fast startup matters directly for this
   module's deployment strategies: rolling deployments, blue-green's need
   to stand up a full parallel environment quickly, and especially canary
   deployments and autoscaling (Section 2.2) all depend on being able to
   spin up new instances rapidly and cheaply — if each new instance took
   VM-boot-time minutes to become available, these strategies would be
   far slower and less practical to execute or roll back quickly.

2. During a rolling deployment, old and new version instances **coexist
   and serve live traffic simultaneously** for the duration of the
   rollout, with the load balancer routing requests essentially randomly
   between them — a blue-green deployment avoids this entirely, since
   traffic is always either 100% on the old (blue) environment or 100% on
   the new (green) one, never mixed. This risk connects directly to
   **Module 03's guidance on additive-only, backward-compatible schema
   evolution**: a rolling deployment implicitly requires that the old and
   new application versions (and whatever data/API formats they both
   read and write) remain mutually compatible for the entire rollout
   window, since some fraction of real requests will be served by each
   version simultaneously — if the new version introduced a
   non-backward-compatible change (e.g., a new required field the old
   version doesn't know how to produce, or a removed field the old
   version still expects), the coexistence period would cause real,
   user-visible errors or corrupted data, specifically because rolling
   deployment guarantees this brief mixed-version state that blue-green
   was designed to avoid.

3. Using Module 19's SLI concept: the canary version's key SLIs (error
   rate, latency, or whatever metrics are being monitored for this
   deployment) are compared in real time against the stable version's
   baseline SLIs — since the bug affects every request to the new
   version, the canary's error rate SLI would show a dramatic, easily
   detectable spike relative to the stable version's baseline error rate,
   triggering an automated or human-initiated rollback well before the
   rollout proceeds further. The actual user-facing blast radius: since
   only 5% of total traffic was routed to the buggy canary version, and
   the bug affects 100% of *that* 5%, the real-world impact is capped at
   roughly **5% of total requests** experiencing the bug (for however
   long detection and rollback take) — compared to a full, un-canaried
   rollout of the same buggy version, which would have exposed **100% of
   all requests** to the bug for the same detection-and-rollback
   duration, a 20x difference in actual user impact purely from limiting
   the canary's traffic percentage.

4. This is the same question as Module 09's **single-leader vs.
   multi-leader replication** trade-off because it's asking exactly the
   same structural question, just scoped to entire regions instead of
   individual database replicas: should there be **one** authoritative
   place accepting writes at any given time (active-passive — analogous
   to single-leader, where only the active region's writes are
   authoritative and the passive region merely replicates them), or
   should **multiple** places be allowed to accept writes simultaneously
   and independently (active-active — analogous to multi-leader, where
   each active region accepts its own local writes)? Active-active
   inherits Module 09's **write conflict problem** as a direct
   consequence: because more than one region can now accept writes to
   potentially the same underlying data independently and concurrently,
   the system needs the same conflict resolution machinery discussed
   there (Last Write Wins, application-level merge logic, or CRDTs) to
   correctly handle the case where two regions each accept a different,
   conflicting update to the same record before either region has heard
   about the other's write.

5. An RPO of zero requires **synchronous cross-region replication** for
   every write — the write cannot be acknowledged to the client as
   successful until it has been confirmed as durably received by at least
   one other region (or enough regions to satisfy whatever durability
   guarantee "zero data loss" is meant to provide), precisely mirroring
   Module 09's synchronous replication discussion, now applied across
   regions rather than within one. The cost this imposes: every single
   write must wait for a full network round trip to another, geographically
   distant region before it can be acknowledged — per **Module 02's**
   cross-continent latency figures (~150ms round trip), this adds a
   substantial, unavoidable latency cost to *every write in the system,
   permanently*, not just occasionally — a cost that's only justified when
   the actual business requirement (zero tolerable data loss, as stated
   for this financial system) genuinely demands it, since it's a
   significant, ongoing performance/latency price paid on every single
   write operation for as long as the system runs.

6. **RTO (Recovery Time Objective)** measures **how long the system is
   allowed to remain unavailable/down** after a disaster before service
   must be restored — it's a measure of downtime tolerance. **RPO
   (Recovery Point Objective)** measures **how much data (expressed as a
   time duration of recent writes) the system is allowed to lose** in a
   disaster — it's a measure of data-loss tolerance, entirely separate
   from how long the outage itself lasts. Example of a system where a low
   RTO but a relatively high RPO is an acceptable, deliberate design
   choice: a content/media streaming platform's video-watch-history or
   recommendation-tracking data — the platform might require the overall
   service to be back up and serving video within minutes of any failure
   (a low RTO, since prolonged unavailability directly and immediately
   hurts the user experience and business), while being entirely willing
   to accept losing, say, the last 15-30 minutes of freshly-recorded
   watch-history/analytics events in the rare event of a disaster (a
   relatively high, more lenient RPO for this specific, non-critical
   data) — because losing a bit of recent viewing history data has far
   lower real business/user consequence than the service itself being
   down, so it doesn't justify paying the ongoing cost (Section 5's
   numbers) of near-zero-RPO synchronous replication for this
   particular category of data.

7. **Liveness** and **readiness** need to be distinguished because they
   answer genuinely different questions, requiring different responses
   when they fail: liveness asks "has this container's process
   fundamentally crashed or hung, such that it needs to be killed and
   restarted?" while readiness asks "is this container currently in a
   state where it should receive live traffic right now?" — a container
   can very reasonably be alive (its process is running fine, not hung or
   crashed) while genuinely not ready (still performing necessary startup
   work). Concrete scenario: a service that, on startup, needs to warm up
   a large in-memory cache (Module 08) by loading a substantial dataset
   before it can serve requests efficiently — during this warm-up period,
   the container's process is completely healthy and alive (a liveness
   probe correctly reports it's fine, and restarting it would be
   pointless and disruptive, since restarting would just require the
   warm-up to begin all over again), but it is genuinely **not ready**
   to receive production traffic yet, since requests arriving during
   warm-up would either fail or perform very poorly against a not-yet-
   populated cache — a readiness probe correctly reports "not ready"
   during this window, causing Kubernetes to temporarily withhold traffic
   from this specific pod (without restarting it) until the readiness
   probe reports success once warm-up completes.

</details>

---

## What's next

**Module 21 — Security: AuthN/AuthZ, OAuth/OIDC, Encoding vs Encryption
vs Tokenization, Password Storage, Multi-Tenancy** closes out **Part V**,
covering the security concerns that cut across everything built so
far — who's allowed to do what, how identity is verified and trusted
across the distributed systems this curriculum has been building, and how
sensitive data is protected at rest and in transit.
