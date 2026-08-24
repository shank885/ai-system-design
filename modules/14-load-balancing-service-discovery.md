# Module 14 — Load Balancing, Proxies & Service Discovery

> **TL;DR:** Every module so far has assumed requests somehow arrive at
> "the right machine." This module opens **Part IV — Scale and Traffic**
> by covering the actual mechanism: load balancers distribute traffic
> across interchangeable instances of a service, proxies sit in the
> request path doing so on behalf of clients or servers, and service
> discovery answers the prerequisite question — which instances even
> exist right now, and where are they? These three mechanisms are the
> connective tissue that makes every other module's "many machines"
> assumption actually work in practice.

---

## 1. Forward proxy vs. reverse proxy: fixing a commonly blurred distinction

Both sit between a client and a server, but on **whose behalf**:

- **Forward proxy:** acts on behalf of the **client**, sitting between the
  client and the wider internet. The client knows it's using a proxy (often
  explicitly configured); the destination server may not know the original
  client's identity at all. Common uses: corporate network content
  filtering/monitoring, anonymizing client identity, bypassing geographic
  restrictions.
- **Reverse proxy:** acts on behalf of the **server**, sitting between
  clients and one or more backend servers. Clients typically don't know
  (or need to know) they're talking to a proxy rather than the "real"
  server directly. Common uses: load balancing (Section 2), TLS
  termination (Module 02), caching (Module 08's reverse proxy layer),
  and — as covered in Module 03 — API gateway functionality is often
  implemented as a specialized reverse proxy.

> **⚠️ Trap:** "Proxy" without qualifying which direction is a common
> source of confusion in interviews and documentation alike. Always be
> explicit: a load balancer is specifically a **reverse proxy** (it
> protects/represents the backend servers from the client's perspective),
> and confusing this with a forward proxy (which protects/represents the
> client) is an easy, avoidable mistake that undermines an otherwise solid
> answer.

---

## 2. Load balancing: Layer 4 vs. Layer 7

Recall Module 02's layered networking model. Load balancers operate at one
of two layers, with meaningfully different capabilities and costs:

### 2.1 Layer 4 (Transport) load balancing

Operates at the TCP/UDP level — makes routing decisions based only on IP
addresses and ports, without inspecting the actual content of the traffic
(it doesn't parse HTTP, doesn't know about URLs or headers at all).

- **Pros:** Very fast (minimal processing per packet), protocol-agnostic
  (works for any TCP/UDP traffic, not just HTTP).
- **Cons:** Can't make routing decisions based on request content — can't
  route `/api/orders` to one backend and `/api/users` to another, since it
  never looks that deep into the traffic.

### 2.2 Layer 7 (Application) load balancing

Operates at the application protocol level (HTTP, gRPC) — can inspect
actual request content: URL paths, headers, cookies, even request bodies.

- **Pros:** Enables content-based routing (the API Gateway functionality
  from Module 03 is fundamentally an L7 capability), more sophisticated
  health checks (can check for an HTTP 200 on a specific health endpoint,
  not just "is the TCP port open"), and features like sticky sessions
  (Section 5) based on cookies.
- **Cons:** More processing overhead per request (must fully parse the
  application-layer protocol), and is protocol-specific (an L7 load
  balancer configured for HTTP doesn't help with arbitrary TCP traffic).

> **🎤 Interview Angle:** "Should this be an L4 or L7 load balancer?"
> reduces to: does the routing decision need to depend on anything above
> the TCP/UDP level (URL path, headers, cookies)? If yes, L7 is required,
> not optional — no amount of L4 configuration can route based on HTTP
> path, since L4 genuinely never looks at that data. If routing is purely
> "spread connections across these backend IPs," L4's lower overhead is
> usually the better, simpler choice.

---

## 3. Load balancing algorithms

Given a load balancer needs to pick *which* backend instance handles a
given request/connection, several algorithms are in common use:

- **Round robin:** cycle through backends in order, one request each.
  Simple, but assumes every backend and every request are roughly equal
  cost — poor fit if requests vary wildly in cost or backends have
  different capacities.
- **Weighted round robin:** like round robin, but backends with more
  capacity (bigger machines) get proportionally more requests — a direct
  fix for heterogeneous backend capacity.
- **Least connections:** route to whichever backend currently has the
  fewest active connections — adapts better than round robin when request
  processing time varies significantly (a backend stuck on a slow request
  won't keep receiving new ones just because "it's its turn").
- **IP hash / consistent hashing:** route based on a hash of the client's
  IP (or another key), so the same client consistently reaches the same
  backend — this is Module 10's consistent hashing, applied at the load
  balancing layer, and is the mechanism underlying sticky sessions
  (Section 5) when done via IP rather than cookies.
- **Least response time:** route to whichever backend has both few active
  connections *and* the lowest recent response time — a more adaptive,
  but more complex-to-implement, refinement of least connections.

> **🤖 AI/ML Callout:** LLM inference serving has its own specialized load
> balancing consideration beyond these general algorithms: requests
> (prompts) can have wildly different costs depending on prompt length and
> expected output length, and a GPU serving one long-running generation is
> effectively "occupied" for that request's full duration in a way a
> typical stateless web request isn't — this makes **least-connections-
> style routing (or even more specialized, load-aware routing based on
> current GPU memory/batch occupancy, covered in Module 25) far more
> appropriate than simple round robin**, since round robin would happily
> route a new request to a GPU already deep into a long, expensive
> generation, ignoring the actual load imbalance this creates.

---

## 4. Health checks: knowing which backends can receive traffic

A load balancer must know which backend instances are actually healthy
before routing to them — connecting Module 12's failure detection
discussion directly to a concrete, everyday mechanism:

- **Active health checks:** the load balancer periodically sends a probe
  (a TCP connection attempt for L4, or an HTTP request to a dedicated
  `/health` endpoint for L7) and marks a backend unhealthy if it fails to
  respond correctly within some timeout — this is precisely Module 12's
  heartbeat-based failure detection, applied to load balancer-to-backend
  monitoring specifically, inheriting the exact same false-positive
  (backend marked unhealthy despite being fine, just briefly slow) versus
  slow-detection trade-off discussed there.
- **Passive health checks:** instead of separate probe traffic, the load
  balancer observes real traffic's outcomes (error rates, timeouts on
  actual requests) and marks a backend unhealthy based on that — avoids
  the overhead of separate probe traffic, but is inherently slower to
  detect a backend that's failing but hasn't yet received enough real
  traffic to reveal it.

> **⚠️ Trap:** A `/health` endpoint that only checks "is this process
> running" (trivially always returns 200) provides much weaker protection
> than one that checks "can this instance actually serve real requests" —
> e.g., verifying it can reach its own database/dependencies. A common,
> costly failure mode: a backend instance whose database connection pool
> is exhausted or whose downstream dependency is down still reports
> "healthy" to a naive health check, so the load balancer keeps sending
> it traffic that will simply fail or time out, rather than routing
> around it.

---

## 5. Sticky sessions: when statefulness collides with load balancing

Recall Module 03's stateless-vs-stateful distinction and its note that
WebSockets are inherently stateful connections. When a backend holds
client-specific state in memory (a WebSocket connection, an in-memory
session not stored in a shared store), the load balancer must route that
specific client's *every subsequent request* to the *same* backend
instance — this is a **sticky session** (a.k.a. session affinity),
typically implemented via a cookie (L7) or a consistent hash of the
client's IP (Section 3).

> **⚠️ Trap:** Sticky sessions are a real, ongoing operational cost, not
> a free convenience feature — they reintroduce a form of coupling
> between a specific client and a specific backend instance, which
> complicates: rolling deployments (that instance can't simply be taken
> down without disrupting its "stuck" clients), load rebalancing (traffic
> can't be freely redistributed away from an overloaded instance if
> clients are pinned to it), and horizontal scaling generally (new
> instances start with zero pinned clients and can only gain them as new
> sessions begin, not by having existing load redistributed to them). The
> stronger, more scalable alternative — wherever feasible — is to make
> backends **stateless** by moving session state into a shared external
> store (Redis, Module 08) that any backend instance can read, eliminating
> the need for sticky sessions entirely; sticky sessions should generally
> be treated as a targeted accommodation for a specific hard constraint
> (like a live WebSocket connection, which genuinely can't be
> transparently moved between backend processes), not a default,
> convenient pattern to reach for.

---

## 6. Service discovery: knowing what instances exist and where

Load balancing assumes you already have a current list of healthy backend
instances and their addresses — **service discovery** is the mechanism
that maintains and provides that list, which is a nontrivial problem on
its own in a dynamic environment where instances are constantly being
added, removed, or replaced (auto-scaling, deployments, failures).

### 6.1 Client-side discovery

The client (or a client-side library) directly queries a **service
registry** to get the current list of healthy instances for a service, and
then does its own load balancing locally, connecting directly to a chosen
instance.

- **Pros:** No extra network hop through a separate load balancer
  component for every request.
- **Cons:** Every client needs discovery logic (and its own local load
  balancing implementation) — more complexity duplicated across every
  service that needs to call other services, and every client language/
  stack needs its own compatible client library.

### 6.2 Server-side discovery

Clients simply send requests to a well-known load balancer (or DNS name),
which itself queries the service registry and handles routing to a
current, healthy instance — the pattern most of this module has been
implicitly describing.

- **Pros:** Discovery logic lives in one place (the load balancer),
  clients stay simple and don't need any service-discovery-aware code.
- **Cons:** The load balancer itself becomes another component in the
  request path (an extra network hop, and — if not itself made highly
  available — a potential new bottleneck/SPOF).

### 6.3 The service registry itself

The registry holding "which instances of which services are currently
alive and where" needs to be itself highly available and consistent
enough to be trustworthy — this is a direct, practical application of
Module 12's coordination services (etcd, ZooKeeper, Consul): service
registries are one of the canonical use cases those consensus-backed
systems are built for, precisely because incorrect/stale service
discovery data (routing to an instance that's actually already dead)
causes real, user-visible failures.

- **DNS-based discovery:** a simpler, more limited approach — a DNS name
  resolves to the current set of healthy instance IPs (Module 02's DNS
  round-robin), refreshed periodically. Simpler to operate, but
  constrained by Module 02's DNS TTL/caching behavior — updates propagate
  more slowly and coarsely than a purpose-built service registry with
  push-based updates and real-time health awareness.

> **🎤 Interview Angle:** "How does service A find and reach service B in
> a system with dozens of microservices, each auto-scaling independently?"
> is a direct service-discovery question. A strong answer names the
> specific mechanism (a registry backed by etcd/Consul, or a simpler
> DNS-based approach for a smaller system) and explicitly states whether
> discovery happens client-side or server-side, along with the actual
> trade-off driving that choice (extra hop and potential SPOF for
> server-side, vs. duplicated logic and client complexity for
> client-side) — not just "there's a service registry" without
> engaging with which shape it takes.

---

## Cheat Sheet (for fast revision)

- Forward proxy acts on behalf of the client (hidden from the destination
  server); reverse proxy acts on behalf of the server (hidden from the
  client) — a load balancer is always a reverse proxy.
- L4 load balancing: fast, protocol-agnostic, routes on IP/port only —
  can't make content-based routing decisions. L7: inspects application-
  layer content (URL, headers, cookies), enables content-based routing
  and sticky sessions, costs more processing per request.
- Algorithms: round robin (simple, assumes uniform cost), weighted round
  robin (accounts for heterogeneous capacity), least connections (adapts
  to variable request cost), IP hash/consistent hashing (Module 10,
  applied here — same client to same backend), least response time
  (most adaptive, most complex).
- Health checks: active (periodic probes, inherits Module 12's false-
  positive/slow-detection trade-off) vs. passive (observes real traffic
  outcomes, no probe overhead but slower to detect an untested-path
  failure). A health check must verify real serviceability (dependencies
  reachable), not just "process is running."
- Sticky sessions (session affinity) are needed when backends hold
  client-specific state (e.g., WebSockets) — but they're a real
  operational cost (complicate deployments, rebalancing, scaling), not a
  free convenience; prefer externalizing state (Redis) to keep backends
  stateless wherever feasible.
- Service discovery answers "what instances exist and where" —
  client-side (client queries registry + load-balances itself: no extra
  hop, but duplicated logic per client) vs. server-side (client hits a
  load balancer that queries the registry: simple clients, but an extra
  hop/potential SPOF). Registries are commonly backed by Module 12's
  coordination services (etcd/Consul); DNS-based discovery is simpler but
  constrained by DNS TTL/caching behavior (Module 02).

---

## Quiz

1. A junior engineer says "we added a proxy in front of our API servers."
   Explain what additional information you'd need to determine whether
   this is a forward or reverse proxy, and why the distinction matters.
2. Explain precisely why an L4 load balancer cannot route `/api/orders`
   and `/api/users` to different backend pools, while an L7 load balancer
   can — what specific data does each layer have access to?
3. A system uses round-robin load balancing across backends of identical
   hardware capacity, but request costs vary enormously (some requests
   take 10ms, others take 5 seconds). Explain why round robin performs
   poorly here and name a better-suited algorithm.
4. A backend instance's health check endpoint always returns HTTP 200
   regardless of whether its database connection pool is exhausted.
   Explain the concrete, user-visible failure mode this causes, and how
   to fix the health check to prevent it.
5. Explain why sticky sessions complicate rolling deployments specifically
   — walk through what happens to a client pinned to an instance that
   needs to be taken down for a deployment.
6. Contrast client-side and server-side service discovery in terms of
   where the extra network hop (if any) occurs and where the discovery
   logic complexity lives — under what circumstance would you prefer
   each?
7. Explain why a service registry is a natural fit for Module 12's
   coordination services (etcd/Consul/ZooKeeper) rather than, say, a
   general-purpose relational database — connect your answer to what
   those systems are specifically built to guarantee.

<details>
<summary><b>Answers — click to expand</b></summary>

1. You'd need to know **on whose behalf** the proxy is acting: if it sits
   between external clients and these API servers, protecting/
   representing the API servers (clients don't necessarily know they're
   not talking directly to a "real" server), it's a **reverse proxy** —
   this is almost certainly the case for "a proxy in front of our API
   servers," since that phrasing describes exactly the reverse-proxy
   position (in front of servers, facing incoming client traffic). A
   **forward proxy** would instead sit between the API servers (acting as
   clients themselves, in this scenario) and some external destination
   they're calling out to, representing/hiding the API servers' identity
   from that destination — a fundamentally different position in the
   request path. The distinction matters because it determines what the
   proxy can and should be configured to do: a reverse proxy in front of
   API servers is the correct place to configure load balancing, TLS
   termination, and request routing (Sections 1-2 of this module); a
   forward proxy would instead be the place to configure things like
   outbound traffic filtering or masking the caller's identity from
   external services — conflating the two would lead to fundamentally
   misconfigured infrastructure.

2. An **L4 load balancer** operates at the TCP/UDP level and only has
   access to IP addresses and ports — it never parses the actual HTTP
   request, so it has no visibility into the URL path, headers, or any
   other application-layer content at all; from its perspective, a
   request to `/api/orders` and one to `/api/users` are indistinguishable
   TCP connections carrying opaque bytes. An **L7 load balancer**
   operates at the application protocol level, meaning it fully parses
   the HTTP request as part of processing it, giving it direct access to
   the URL path (and headers, cookies, etc.) — so it can inspect the path
   and make an explicit routing decision ("if path starts with
   `/api/orders`, send to the orders backend pool; if `/api/users`, send
   to the users backend pool") using data that simply doesn't exist yet,
   from the load balancer's perspective, at the L4 layer.

3. Round robin performs poorly here because it distributes *requests*
   evenly across backends, with no awareness of how *expensive* each
   request actually is to process — a backend that happens to receive
   several of the 5-second requests in a row becomes overloaded and
   develops a growing backlog, while a backend that happens to receive
   mostly 10ms requests sits comparatively idle, even though both
   received the "same" number of requests according to round robin's
   accounting. A better-suited algorithm is **least connections** (or
   least response time for an even more adaptive version) — routing new
   requests to whichever backend currently has the fewest active
   in-flight requests naturally avoids piling more work onto a backend
   that's already tied up with a long-running request, adapting to the
   actual, variable cost of requests rather than assuming they're
   uniform.

4. The concrete failure mode: if the backend instance's database
   connection pool is exhausted, real requests routed to it will fail or
   time out (since it can't actually query its database to serve them)
   — but because its health check endpoint doesn't verify this
   dependency and just returns a hardcoded/trivial 200, the load balancer
   has no way to know this instance is effectively broken, and keeps
   routing a full, normal share of traffic to it — meaning a fraction of
   all incoming requests (whatever share this instance would normally
   receive) fail or time out for end users, even though the load balancer
   believes every backend is healthy and is "correctly" distributing
   load. The fix: make the health check endpoint actually **verify real
   serviceability** — e.g., attempt a lightweight query against the
   database (or check the connection pool's own internal state) as part
   of what `/health` reports, so that a genuinely broken dependency
   causes the health check to correctly report unhealthy, prompting the
   load balancer to stop routing traffic to that instance until it
   recovers.

5. Sticky sessions pin a specific client to a specific backend instance
   (via a cookie or IP hash) for as long as that client's session/
   connection persists. When a rolling deployment needs to take an
   instance down (to replace it with a new version), any client
   currently pinned to that specific instance cannot simply be
   transparently redirected elsewhere without disruption — if the
   instance holds client-specific state only in its own memory (e.g., an
   open WebSocket connection, or session data never externalized to a
   shared store), forcibly terminating that instance means that state is
   lost and the client's connection is broken, potentially requiring the
   client to reconnect and re-authenticate or lose in-progress work,
   rather than the deployment being a seamless, invisible operation the
   way it would be for stateless backends (where any instance can simply
   be drained of new traffic, allowed to finish its current in-flight
   requests, and cycled out, with new requests simply going to a
   different, already-available instance instead).

6. In **client-side discovery**, the client itself queries the service
   registry and performs load balancing locally, then connects **directly**
   to the chosen backend instance — there is no extra network hop through
   a separate load-balancing component, but every client (and every
   language/stack used by different clients) needs its own discovery and
   load-balancing logic/library, duplicating that complexity across
   however many different services and codebases call this one. In
   **server-side discovery**, the client simply sends its request to a
   well-known load balancer, which itself queries the registry and routes
   the request — clients stay simple with zero discovery-aware code, but
   every request now pays for an **extra network hop** through the load
   balancer, and the load balancer itself becomes a component whose own
   availability now matters (a new potential bottleneck or SPOF unless
   it's made highly available in its own right). You'd prefer
   **client-side discovery** in a performance-sensitive, tightly-controlled
   internal environment (e.g., a single team owns both the calling and
   called services, and can standardize on one client library, making the
   extra-hop savings worth the added client complexity) — you'd prefer
   **server-side discovery** in a more heterogeneous environment with many
   different client types/languages, or where keeping clients simple and
   centralizing routing/policy logic in one place is more valuable than
   avoiding one extra hop.

7. A service registry needs to be **highly available and provide
   consistent-enough data to be trustworthy** — stale or incorrect entries
   (claiming a dead instance is alive, or missing a newly-started healthy
   one) directly cause real request failures, since traffic gets routed
   based on exactly this data. Module 12's coordination services
   (etcd/Consul/ZooKeeper) are specifically built, via their underlying
   consensus protocols (Raft or equivalent), to provide strongly
   consistent, highly available storage for precisely this kind of
   small-but-critical metadata — they guarantee that reads reflect
   genuinely agreed-upon, up-to-date cluster state (not stale or
   conflicting views across different callers), and they're designed
   specifically for the "small amount of data, read very frequently,
   correctness matters a lot" profile a service registry has. A
   general-purpose relational database, by contrast, isn't built around
   consensus-backed strong consistency guarantees across a cluster by
   default (Module 06's ACID guarantees are about transactions on a
   single database instance, not about coordinating agreement across
   *multiple* independent registry replicas the way Module 12's tools
   are) and would require significant additional engineering to provide
   the same reliability guarantees a purpose-built coordination service
   already provides out of the box.

</details>

---

## What's next

**Module 15 — Messaging & Streaming: Queues vs Logs, Kafka, Delivery
Semantics** moves from synchronous request-routing (this module) into
asynchronous communication between services — message queues and event
logs, the mechanism underlying Module 13's Outbox pattern and Sagas'
choreography style, covered here in full depth.
