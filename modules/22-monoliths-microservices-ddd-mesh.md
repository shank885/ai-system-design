# Module 22 — Monoliths, Microservices, DDD, Gateways & Service Mesh

> **TL;DR:** Parts II–V built up the parts of a large system: storage,
> replication, partitioning, messaging, resiliency, observability,
> deployment, security. This module opens **Part VI — Architecture at
> Large** with the question that comes before all of those: **how should
> one system be split into deployable pieces in the first place?** A
> **monolith** keeps everything in one process, with in-memory calls and
> local transactions. **Microservices** split it into independently
> deployable services, which buys team and scaling independence but turns
> every boundary into a network call, a partial failure, and possibly a
> distributed transaction. **Domain-driven design (DDD)** is the main
> tool for drawing those boundaries in the right places. **API gateways**
> and **service meshes** are the infrastructure that takes over the
> cross-cutting work — authentication, rate limiting, retries, mTLS,
> telemetry — once there are too many services to do it by hand in each.
> The central lesson: splitting a system is a trade, not an upgrade, and
> most of the cost is the material from Parts III and IV.

---

## 1. The monolith: one deployable unit

A **monolith** is a system built and deployed as a single unit: one
codebase, one build artifact, one process type (run as many identical,
stateless replicas behind a load balancer, as in Module 14). Inside, it
may be well organized into modules, but every module ships together and
calls every other module in memory.

"Monolith" is often used as an insult. It shouldn't be. Its advantages
are large and come directly from earlier modules:

- **In-process calls are nearly free.** A function call costs
  nanoseconds; Module 00's table puts a same-datacenter network round
  trip at ~0.5 ms — a difference of roughly **four orders of magnitude**,
  before counting serialization and the tail latency of each hop.
- **Real ACID transactions** (Module 06). Updating an order and its
  inventory in one database transaction is trivial. Split them across
  services and the same operation needs a Saga or an outbox (Module 13).
- **One thing to deploy, monitor, and debug.** A stack trace shows the
  whole request. No distributed tracing (Module 19) is needed to find
  which of 15 services was slow.
- **Refactoring is cheap.** Moving a responsibility between modules is
  a code change checked by the compiler, not a cross-team API migration
  with versioning (Module 03).

Its problems appear with **organizational** and **operational** scale,
not with traffic alone — a stateless monolith scales horizontally fine:

- **Deployment coupling:** 200 engineers ship through one build and one
  release. A bug in one module blocks everyone's release, and the test
  suite and build get slow.
- **Scaling coupling:** every replica carries every module. If image
  processing needs 10× the CPU of everything else, you scale the whole
  application to get it.
- **Failure coupling:** a memory leak or a runaway loop in one module
  takes down the process, and every other module with it.
- **Erosion of boundaries:** with nothing enforcing module boundaries,
  over years any code tends to call any other code — the "big ball of
  mud."

### 1.1 The modular monolith

A **modular monolith** keeps the single deployment but enforces strict
internal boundaries: each module has a public interface, owns its own
tables, and may not read another module's tables or internals (enforced
by build tooling or code review). It keeps most of the monolith's
advantages while fixing the "big ball of mud" problem — and if a module
later needs to become a service, its boundary is already clean, which
is most of the work of extracting it.

> **🎤 Interview Angle:** "Would you use microservices for this?" For a
> new product or a small team, the strong answer is usually "start with a
> modular monolith, and split out a service when a concrete pressure
> appears — independent scaling, independent deployment for a separate
> team, or fault isolation." Opening an interview by drawing 12
> microservices for a startup-scale problem is a common red flag.

---

## 2. Microservices: what they buy and what they cost

**Microservices** split a system into small services, each independently
deployable, owning its own data, and communicating only over the
network (synchronously via REST/gRPC, Module 03, or asynchronously via
messaging, Module 15).

### 2.1 What they buy

- **Independent deployment:** each team ships its service on its own
  schedule — the main reason large organizations adopt them.
- **Independent scaling:** scale only the service under load, on the
  hardware it needs.
- **Fault isolation:** a crash in one service doesn't kill the others —
  *if* the callers handle the failure (Module 18). Without timeouts,
  circuit breakers, and bulkheads, one slow service still cascades.
- **Technology freedom:** each service can use the language and
  datastore that suits it — a different one of Module 07's data models
  per service, if needed.
- **Team ownership:** small teams own a service end to end.

**Conway's law** explains why that last point matters so much: systems
tend to mirror the communication structure of the organization that
builds them. Microservices work best when service boundaries match team
boundaries — one team per service (or a few services). Boundaries that
cut across teams create constant cross-team coordination for every
change, which is the opposite of what microservices are for.

### 2.2 What they cost

Every boundary between services turns an in-memory call into a network
call, and with it come almost all of Parts III and IV:

- **Latency:** each hop adds a network round trip plus serialization
  (Module 00, Module 03).
- **Partial failure:** a call can time out with no way to know whether
  it succeeded. Timeouts, retries, idempotency, and circuit breakers
  (Modules 13, 18) become mandatory, not optional.
- **Distributed data:** with each service owning its own database, an
  operation spanning services can't be one ACID transaction. It becomes
  a Saga with compensations, or an outbox-based event flow (Module 13),
  with the consistency trade-offs of Module 11.
- **Operations:** dozens or hundreds of deployables, each needing
  pipelines, dashboards, alerts, on-call, and security patches;
  debugging requires distributed tracing (Module 19).

> **📐 Numbers:** Availability compounds across synchronous calls. If a
> user request must pass through 10 services in sequence, each with
> 99.9% availability, the request succeeds with probability
> 0.999¹⁰ ≈ **99.0%** — the composed system has ten times the failure
> rate of any one service: from ~8.7 hours of downtime a year
> (Module 00's "three nines") to ~87 hours. Tail latency compounds too:
> if a request fans out to 10 services in parallel and must wait for all
> of them, the chance that at least one responds at its own p99 latency
> is 1 − 0.99¹⁰ ≈ **9.6%** — the "1-in-100" slow response becomes a
> roughly 1-in-10 experience for the user.

- **⚠️ Trap:** the **distributed monolith** — services that are split
  apart physically but still coupled logically: they share one
  database, must be deployed together because their APIs change in
  lockstep, or call each other synchronously in long chains for every
  request. This has all the costs of microservices (network hops,
  partial failure, operational overhead) and none of the benefits
  (independent deployment, fault isolation). It is the most common
  outcome of splitting a system along the wrong boundaries.

> **🤖 AI/ML Callout:** ML systems give one of the clearest legitimate
> reasons to split a service: **different hardware and scaling
> profiles.** Model inference needs GPUs, loads multi-gigabyte weights
> slowly, and scales on GPU utilization or queue depth; the surrounding
> product logic is cheap CPU work. Embedding model serving inside the
> application would force every application replica onto expensive GPU
> machines. So model serving is almost always its own service (with its
> own autoscaling and deployment cadence, Module 20), even in systems
> that are otherwise monoliths.

---

## 3. Domain-driven design: drawing the boundaries

Section 2's trap is the core problem: microservices only pay off if the
boundaries are drawn where the system naturally divides, so that most
changes stay inside one service. **Domain-driven design (DDD)** is the
standard set of ideas for finding those boundaries by modeling the
*business domain*, not the database tables or the technical layers.

### 3.1 Ubiquitous language and bounded contexts

- **Ubiquitous language:** within one area of the business, engineers
  and domain experts use the same terms with the same precise meaning,
  in conversation and in code.
- **Bounded context:** the boundary within which one model and its
  language are consistent. The key insight is that **the same word
  means different things in different parts of a business**, and trying
  to build one model that satisfies everyone produces a bloated,
  contradictory model.

Take "Product" in an online store:

| Bounded context | What "Product" means there |
|---|---|
| Catalog | Title, description, images, category, search keywords |
| Pricing | Base price, discounts, currency rules, tax category |
| Inventory | Stock-keeping unit, quantity per warehouse, reorder level |
| Shipping | Weight, dimensions, hazardous-material flags |

A single shared `Product` table with all of these columns couples four
teams together: every schema change needs all four to agree. In DDD each
context owns *its own* model of a product, sharing only a common
identifier (`product_id`). **A bounded context is the natural candidate
for a service boundary** (or for a module boundary inside a modular
monolith).

### 3.2 Aggregates: the consistency boundary

Inside a context, an **aggregate** is a cluster of objects that must be
kept consistent together and is always changed through one root object —
for example, an `Order` with its `OrderLines`: the rule "the order total
equals the sum of its lines" must never be violated, so the order and
its lines change together, in **one transaction**.

The design rule that makes this useful:

- **One transaction modifies one aggregate.** Rules that span aggregates
  are kept *eventually* consistent, via **domain events** ("OrderPlaced")
  that other aggregates react to.

This is Module 06 and Module 13 expressed as a modeling rule: the
aggregate is exactly the scope where you get an ACID transaction, and
everything bigger goes through events, Sagas, and the outbox pattern. If
you find a business rule that genuinely requires two aggregates to change
atomically, that is a strong signal they belong in the same aggregate —
or at least the same service — rather than in two services connected by
a distributed transaction.

### 3.3 Context maps and the anti-corruption layer

Contexts still need to talk to each other; a **context map** documents
how. The most useful relationship to know is the **anti-corruption
layer (ACL)**: when your context must consume a model you don't control
(a legacy system, a third-party API, another team's awkward model), you
put a translation layer at the boundary that converts their model into
yours. Their naming, quirks, and changes stay outside; your model stays
clean.

> **🎤 Interview Angle:** "How would you split this system into
> services?" Weak answer: split by technical layer ("a frontend service,
> a business-logic service, a database service") or by noun ("a User
> service, a Product service") — both produce chatty, tightly coupled
> services where every feature touches every service. Strong answer:
> split by bounded context / business capability (Catalog, Ordering,
> Payments, Shipping), keep each aggregate's invariants inside one
> service, and connect services mainly through asynchronous domain
> events.

---

## 4. Data ownership and communication between services

### 4.1 Database per service

The rule that separates real microservices from a distributed monolith:
**each service owns its data, and no other service reads or writes its
database directly.** Other services go through its API or consume its
events.

Why so strict? A shared database is a hidden, unversioned API. If the
Ordering service reads the Inventory service's tables directly, then
Inventory can no longer change its own schema without breaking Ordering
— the two services are coupled exactly as tightly as modules in a
monolith, but now across team and deployment boundaries.

The cost is that queries spanning services get harder. The two standard
answers:

- **API composition:** a caller (often the gateway, Section 6) calls
  several services and joins the results in memory. Simple, but each
  query pays several network calls and depends on every service being
  up.
- **CQRS read models:** **Command Query Responsibility Segregation**
  separates the write model from the read model. Services publish
  events (via the outbox pattern, Module 13, or CDC, Module 16), and a
  separate read-side store is kept up to date by consuming them — for
  example, an "order history" view joining order, payment, and shipping
  data. Reads are fast and don't depend on other services at query time,
  at the cost of eventual consistency (Module 11): the view lags the
  sources by however long event propagation takes.

### 4.2 Synchronous vs. asynchronous communication

- **Synchronous (request/response, REST/gRPC):** simple to reason about,
  and the caller gets an answer immediately. But it couples **runtime
  availability**: the caller can only succeed if the callee is up, which
  produces Section 2.2's compounding.
- **Asynchronous (events/messages, Module 15):** the producer publishes
  "OrderPlaced" and moves on; consumers process it when they can. A
  consumer being down delays work instead of failing the user's request.
  The cost: eventual consistency, harder end-to-end tracing, and
  Module 15's delivery-semantics concerns (duplicates, ordering).

A practical default: use synchronous calls where the user needs the
answer right now (reading data, validating input) and events for
everything that can happen after the response (sending email, updating
search indexes, analytics, notifying other contexts).

Multi-step workflows across services take one of two shapes, which
Module 13 introduced for Sagas: **choreography** (each service reacts to
events and emits its own, with no central coordinator — loosely coupled
but hard to follow as the flow grows) or **orchestration** (one
coordinator service tells each participant what to do next — explicit and
easy to monitor, at the cost of a central component that knows the whole
flow).

---

## 5. Migrating from a monolith: the strangler fig

Rewriting a large monolith from scratch as microservices is
notoriously risky: the old system keeps changing while the rewrite
chases it, and nothing ships until everything ships. The standard
alternative is the **strangler fig pattern** (named after a vine that
gradually grows around a tree until it replaces it):

1. Put a routing layer (often the API gateway, Section 6) in front of
   the monolith, initially sending all traffic to it.
2. Pick one well-bounded capability (ideally a clear bounded context with
   few dependencies), and build it as a new service.
3. Route that capability's traffic to the new service — gradually, with
   a canary (Module 20) — while everything else still goes to the
   monolith.
4. Repeat, capability by capability. The monolith shrinks until it can
   be retired (or until what's left is fine to keep as a monolith).

The hard part is almost always the **data**. The extracted capability's
tables usually sit in the monolith's database, read by other code there.
Common sequence: first make the new service own its data through an
API while it still lives in the shared database; then move the data to
the service's own store, keeping any remaining readers in sync through
CDC or the outbox pattern (Modules 13, 16) until they're migrated too.

- **⚠️ Trap:** extracting a service but leaving it reading and writing
  the monolith's database "for now." That "now" often becomes permanent,
  and the result is Section 2.2's distributed monolith: two deployables
  coupled through a shared schema.

---

## 6. API gateways: managing north–south traffic

Module 03 introduced the **API gateway**: a single entry point in front
of the backend services that handles cross-cutting concerns once
instead of in every service, and is distinct from a load balancer. With
microservices it becomes essential, because clients shouldn't need to
know how the backend is split (and the split will keep changing).

Traffic in a service architecture is often described in two directions:
**north–south** traffic enters and leaves the system (clients ↔ backend),
and **east–west** traffic flows between services inside it. The gateway
manages north–south traffic; Section 7's service mesh manages east–west.

What a gateway typically does, with where each concern was taught:

- **Routing** by path, host, or header to the owning service (and to
  old vs. new implementations during a strangler-fig migration).
- **Authentication** at the edge (Module 21): validate the credential,
  reject bad ones cheaply, pass a verified identity downstream.
- **Rate limiting and quotas** (Module 17).
- **TLS termination** (Module 02).
- **Request aggregation:** combine several backend calls into one
  client response (Section 4.1's API composition), saving the client —
  especially a mobile client on a slow network — many round trips.

### 6.1 Backend for frontend (BFF)

Different clients need different things: a mobile app wants small,
pre-aggregated payloads; a web app wants richer data; a partner API needs
stability above all. One general-purpose gateway serving all of them
accumulates every client's special cases. The **backend-for-frontend
(BFF)** pattern gives each client type its own thin gateway layer,
usually owned by the team that builds that client, so it can shape
responses for its client without negotiating with everyone else.

- **⚠️ Trap:** letting business logic creep into the gateway. Each
  "small" rule added there (a discount calculation here, an eligibility
  check there) turns the gateway into a new monolith that every team
  must change and deploy through — reintroducing the deployment coupling
  microservices were adopted to escape. Keep gateways to routing,
  cross-cutting policy, and response shaping. The gateway is also on
  every request's path, so it must be replicated behind a load balancer
  (Module 14) like any other critical stateless component.

> **🤖 AI/ML Callout:** Many companies now run an **LLM gateway** (also
> called an AI gateway) between their applications and model providers.
> It is an API gateway specialized for model calls: one place to hold
> provider API keys instead of in every service (Module 21), route
> requests between models or providers by cost and capability, fall back
> to another provider when one is down or rate-limiting (Module 18),
> enforce per-team **token** quotas rather than request quotas (Module
> 17), cache repeated responses (Module 08), and log prompts and costs
> centrally (Module 19).

---

## 7. Service mesh: managing east–west traffic

Inside the system, every service-to-service call needs the same set of
behaviors this curriculum has accumulated:

- service discovery and load balancing (Module 14);
- timeouts, retries with backoff and jitter, circuit breaking (Module 18);
- mTLS for service identity and encryption (Module 21);
- metrics and trace propagation (Module 19);
- traffic splitting for canary releases (Module 20).

Implementing all of that in a client library for every service works
when every service is written in one language — but with five languages
it means five libraries to keep consistent, and every fix requires every
team to upgrade and redeploy.

A **service mesh** moves these behaviors out of application code and
into the infrastructure:

- **Data plane:** a small proxy runs next to every service instance —
  typically as a **sidecar** container in the same Kubernetes pod
  (Module 20). The service makes a plain local call; its sidecar handles
  discovery, mTLS, retries, timeouts, and telemetry, and talks to the
  destination's sidecar, which hands the request to the destination
  service.
- **Control plane:** a central component that pushes configuration to
  all the proxies — routing rules, retry policies, which services may
  call which — and issues and rotates the certificates for mTLS.

The result: policy is configured centrally and applied uniformly,
regardless of what language a service is written in, and changing a
timeout or a traffic split doesn't require redeploying any application.

### 7.1 What a mesh costs

- **Latency:** each service-to-service call now passes through two
  proxies (caller's sidecar and callee's sidecar).
- **Resources:** a proxy in every pod consumes CPU and memory.
- **Complexity:** the mesh itself is a critical distributed system to
  operate, upgrade, and debug. When it misbehaves, every service
  misbehaves.

> **📐 Numbers:** If each sidecar traversal adds a few tenths of a
> millisecond at p50, a call adds two traversals, so a request that makes
> 5 sequential service calls adds 10 traversals — on the order of 2–5 ms
> at p50, and more at the tail. Resource overhead scales with pod count:
> at ~50 MB of memory per sidecar, 2,000 pods spend ~100 GB of memory on
> proxies alone. Whether that is worth it depends on how much
> hand-written per-service networking code it replaces. (Newer
> "sidecarless" mesh designs move the proxy to a shared per-node
> component to cut this overhead.)

- **⚠️ Trap:** **retry amplification across layers.** If the mesh retries
  failed calls *and* the application's client library retries *and* the
  gateway retries, the attempts multiply. With 3 attempts at each of 3
  layers, one user request can turn into 3 × 3 × 3 = **27** calls to a
  struggling service at the bottom of the chain — exactly when it is
  least able to handle extra load. This is Module 18's retry storm,
  created by configuration rather than by code. Retry at one layer only
  (usually the one closest to the failing call), and use retry budgets.

> **🎤 Interview Angle:** "Gateway or service mesh?" They aren't
> alternatives: the gateway governs north–south traffic entering the
> system (client authentication, rate limits, aggregation); the mesh
> governs east–west traffic between services (mTLS, retries, discovery,
> telemetry). A strong answer also states when a mesh *isn't* worth it:
> with a handful of services in one language, a shared client library is
> simpler and cheaper.

---

## Cheat Sheet (for fast revision)

- **Monolith:** one deployable; in-memory calls (~10⁴× cheaper than a
  network hop), real ACID transactions, simple debugging. Problems are
  organizational and operational (deployment, scaling, and failure
  coupling), not raw traffic — a stateless monolith scales horizontally.
- **Modular monolith:** single deployment with enforced internal
  boundaries and per-module data ownership. Usually the right starting
  point; makes later extraction cheap.
- **Microservices** buy independent deployment, scaling, fault
  isolation, tech freedom, and team ownership. They cost network
  latency, partial failure, distributed data (Sagas/outbox instead of
  transactions), and operational load. Availability compounds:
  10 serial services at 99.9% ≈ 99.0%.
- **Conway's law:** systems mirror organization structure; align
  service boundaries with team boundaries.
- **Distributed monolith:** split physically but coupled logically
  (shared DB, lockstep deploys, long sync chains) — all the costs, none
  of the benefits.
- **DDD:** bounded contexts (same word, different model per context —
  "Product" in Catalog vs. Inventory vs. Shipping) are the natural
  service boundaries. **Aggregates** are the transaction boundary: one
  transaction per aggregate, domain events between them. **Anti-
  corruption layer** translates foreign models at the boundary.
- **Database per service:** no reading another service's tables. Cross-
  service queries via API composition (simple, fragile) or CQRS read
  models built from events (fast, eventually consistent).
- **Sync vs. async:** sync couples runtime availability; async decouples
  it at the cost of eventual consistency. Sync for what the user needs
  now; events for everything after.
- **Strangler fig:** route-and-replace one capability at a time behind
  a gateway; data migration (via CDC/outbox) is the hard part.
- **API gateway** = north–south: routing, edge auth, rate limiting, TLS
  termination, aggregation. **BFF** = one gateway per client type. Keep
  business logic out.
- **Service mesh** = east–west: sidecar data plane + control plane;
  mTLS, retries, timeouts, discovery, telemetry, traffic splitting,
  language-independent. Costs extra hops, per-pod resources, and an
  extra critical system. Retry at one layer only (3 layers × 3 attempts
  = 27×).

---

## Quiz

1. A startup with 6 engineers proposes building their new product as 15
   microservices "so it can scale." Using the monolith's advantages from
   this module (with numbers), argue for a different starting point,
   and name two concrete signals that would later justify extracting a
   service.
2. A checkout request synchronously calls 8 services in sequence, each
   with 99.95% availability. Compute the request's availability, convert
   both figures to approximate downtime per year, and propose two
   architectural changes (one from Module 18, one from this module) that
   improve the result.
3. Two teams split an e-commerce system into an Order service and an
   Inventory service, but both still read and write the same database,
   and every release requires deploying both together. Name this
   anti-pattern, explain why it is worse than the monolith it replaced,
   and describe how to fix it.
4. In a single `Customer` model shared by Sales, Support, and Billing,
   each team keeps adding fields and arguing over the schema. Explain
   how DDD's bounded contexts address this, and what the different
   contexts still need to share.
5. A business rule says "a customer's total open orders may never exceed
   their credit limit." Orders and the credit account currently live in
   two different services. Using the concept of an aggregate, explain
   why this rule is hard to enforce as designed, and give two options
   for fixing it, with the trade-off of each, connecting to Module 13.
6. A product page needs data from Catalog, Pricing, Inventory, and
   Reviews, each owned by a different service. Compare serving it via
   API composition vs. a CQRS read model, in terms of latency,
   availability dependence, and freshness.
7. A company runs an API gateway with 3 retry attempts, a service mesh
   configured for 3 attempts per call, and application clients that also
   make 3 attempts. The deepest service in a chain starts timing out.
   Quantify what happens to its load per user request, explain why this
   is especially harmful at this moment (Module 18), and state how you
   would reconfigure the system.

<details>
<summary><b>Answers — click to expand</b></summary>

1. Microservices mainly solve **organizational and operational**
   scaling problems — many teams needing to deploy independently, parts
   of the system needing very different resources — and a 6-person team
   has neither. What they would pay instead: every boundary turns a
   nanosecond-scale in-process call into a ~0.5 ms network round trip
   (Module 00), roughly 10⁴ times slower before serialization and tail
   effects; every cross-service operation loses its ACID transaction
   (Module 06) and needs Sagas or the outbox pattern (Module 13);
   every call needs timeouts, retries, and circuit breakers (Module 18);
   debugging needs distributed tracing (Module 19); and 6 people must
   operate 15 pipelines, dashboards, and on-call surfaces. Traffic
   scaling doesn't require microservices: a stateless monolith scales
   horizontally behind a load balancer (Module 14). The better starting
   point is a **modular monolith** with enforced module boundaries and
   per-module data ownership, so extraction is cheap later. Signals that
   would justify extracting a service: (a) **divergent scaling or
   hardware needs** — e.g. a model-inference or video-transcoding
   component needing GPUs or 10× the CPU of everything else; (b)
   **independent deployment pressure** — a separate team that owns a
   capability and is blocked by the shared release cadence; (c) **fault
   isolation** — a risky component whose crashes or memory leaks keep
   taking down the whole process.

2. Availability of the chain: 0.9995⁸ ≈ 1 − 8 × 0.0005 ≈ **0.996**, i.e.
   about **99.6%** (the exact value is ≈ 0.99601). Downtime: one service
   at 99.95% is down ~0.05% of ~8,760 hours ≈ **4.4 hours/year**; the
   chain at ~99.6% is down ~0.4% ≈ **35 hours/year** — eight times
   worse, because a request fails if *any* of the 8 fails. Improvements:
   (a) **Module 18 — graceful degradation and fallbacks:** classify
   which of the 8 calls are truly essential; for non-essential ones
   (recommendations, loyalty points display), apply short timeouts and
   circuit breakers and return the page without them, so their failures
   no longer fail checkout — removing them from the multiplication. (b)
   **This module — move work off the synchronous path:** steps that
   don't need to complete before responding (sending the confirmation
   email, updating analytics, notifying fulfillment) become asynchronous
   consumers of an `OrderPlaced` event (Module 15), so their
   availability no longer enters the checkout calculation at all. With
   only, say, 3 truly essential synchronous calls left, availability
   becomes 0.9995³ ≈ 99.85%. (Merging tightly coupled services that are
   always called together is a third option.)

3. This is a **distributed monolith**. It is *worse* than the original
   monolith because it keeps all of the monolith's coupling — the shared
   schema means neither service can change its tables independently,
   and lockstep releases mean no independent deployment — while adding
   all of microservices' costs: calls between them now cross the network
   (latency, partial failure, retries), there are two deployables to
   operate, and a release now needs coordinated deployment of two
   systems instead of one. It also often loses the monolith's simple
   transactions in exactly the places that needed them. The fix has two
   parts. **Data ownership:** decide which service owns which tables
   (Inventory owns stock levels; Order owns orders), forbid direct access
   to the other's tables, and have Order use Inventory's API (e.g.
   "reserve stock") or consume its events instead. **Decoupled
   contracts:** version the APIs between them (Module 03) and make
   changes backward compatible, so each can deploy on its own. If, after
   analysis, nearly every change still requires touching both, the
   boundary itself is probably wrong, and merging them back into one
   service — or one module of a modular monolith — is a legitimate fix.

4. DDD's diagnosis: "Customer" means different things in different
   parts of the business. Sales cares about leads, deal stage, and
   account owner; Support about tickets, product versions, and
   entitlement level; Billing about payment methods, invoices, and tax
   status. Forcing all of these into one model gives a bloated schema
   that every team must coordinate on, where one team's change can break
   another's code. With **bounded contexts**, each context owns its own
   `Customer` model containing only what it needs, in its own
   ubiquitous language, and each team evolves its model independently —
   these contexts are the natural service (or module) boundaries. What
   they still share is a **stable common identifier** (`customer_id`),
   plus a small, deliberate set of **published facts** exchanged through
   events or APIs — for example, Billing publishing `CustomerSuspended`
   so Support can see that an account is suspended. Where a context must
   consume another's model, an **anti-corruption layer** translates it,
   so changes in Sales' model don't leak into Billing's code.

5. An **aggregate** is the boundary inside which invariants are enforced
   in one transaction. The rule "open orders ≤ credit limit" spans data
   in two services — orders in one, the credit account in another — so
   no single transaction covers it. Two orders placed concurrently can
   each check the limit, both see room, and both succeed, overspending
   the limit: a race that only a transaction (or lock) spanning both
   could prevent. Options: **(a) Make the invariant local** — move the
   data the rule needs into one aggregate in one service, for example a
   `CreditAccount` aggregate that tracks committed open-order amounts.
   Placing an order first atomically reserves credit on that aggregate
   (one transaction, fully consistent), then creates the order. The
   trade-off: the credit aggregate is updated by every order of that
   customer, becoming a contention point, and the boundary has to be
   redesigned. **(b) Accept eventual consistency with a Saga** (Module
   13): place the order as `PENDING`, ask the Credit service to reserve
   credit, and confirm or cancel (compensate) the order depending on the
   reply, using the outbox pattern for reliable messaging. The trade-off:
   orders exist briefly in a pending state, the flow is more complex,
   and the user experience must handle "order rejected" after
   submission. (2PC across the two services would also work in principle,
   but Module 13 showed why it's rarely used: blocking on coordinator
   failure and tight runtime coupling.)

6. **API composition:** at request time, the gateway or a BFF calls all
   four services (in parallel) and merges the results. *Latency:* the
   page is as slow as the slowest of the four calls, and tail latency
   compounds — with four parallel calls, the chance at least one hits
   its p99 is 1 − 0.99⁴ ≈ 4%. *Availability:* the page depends on all
   four services being up at request time (unless non-essential parts
   like Reviews degrade gracefully). *Freshness:* always current —
   every request reads live data. **CQRS read model:** each service
   publishes change events (outbox or CDC); a consumer builds a
   denormalized "product page" document in a read store. *Latency:* one
   fast lookup. *Availability:* the page needs only the read store; the
   four services can be down without affecting reads. *Freshness:*
   eventually consistent — the view lags by the event-propagation delay,
   so a price change may appear seconds later. A common hybrid: serve the
   page from the read model, but fetch the few fields that must be exact
   (live stock level, final price at checkout) synchronously from their
   owning services.

7. Retries multiply across layers: 3 (gateway) × 3 (application client)
   × 3 (mesh) = **27 attempts** at the deepest service for every user
   request that fails there. (Because retries wait for timeouts, each
   user request also takes much longer to fail.) This is especially
   harmful because the service is timing out — most likely because it
   is **already overloaded** — and the retries multiply its load by up
   to 27× at exactly the moment it is least able to absorb it. That
   prevents it from recovering, and its slowness spreads upward as
   callers' threads and connections pile up waiting: Module 18's
   **retry storm** feeding a **cascading failure**. Reconfiguration:
   **retry at one layer only**, normally the one closest to the failing
   call (often the mesh, since it is configured centrally), and set the
   other layers to zero retries; apply **exponential backoff with
   jitter** and a **retry budget** (e.g. retries may add at most 10–20%
   extra load); only retry **idempotent** operations (Module 18, Module
   13); and add **circuit breakers** so that once the deep service is
   clearly failing, callers fail fast instead of piling on more work.

</details>

---

## What's next

**Module 23 — Data Architecture: OLTP vs OLAP, Warehouses, Lakes,
Lakehouses** completes **Part VI**. This module split a system into
services that each own their data; the next one asks how an organization
then *analyzes* all of that scattered data together — why the
transactional databases that run the product are the wrong place for
analytics, and how warehouses, data lakes, and lakehouses (fed by the CDC
and batch/stream pipelines from Module 16) are built for that job.
