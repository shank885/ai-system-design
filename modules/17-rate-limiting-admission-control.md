# Module 17 — Rate Limiting, Quotas & Admission Control

> **TL;DR:** Every mechanism so far has assumed traffic arrives at some
> manageable rate. This module covers what happens at the edge of a
> system when that assumption breaks — deliberately, defensively deciding
> how much traffic to accept in the first place, rather than accepting
> everything and hoping downstream capacity (Module 14's load balancing,
> Module 15's backpressure) can absorb it. Rate limiting is Module 08's
> cache stampede problem and Module 15's backpressure problem, generalized
> into a proactive, first-line defense applied at the system's entry
> point.

---

## 1. Why rate limit at all?

Three distinct motivations, each leading to different design choices:

- **Protect the system from being overwhelmed** — whether from a genuine
  traffic spike, a buggy client retrying too aggressively, or a malicious
  attacker — this is Module 08's cache stampede and Module 15's
  backpressure concern, but addressed *before* the request enters the
  system at all, rather than absorbing it internally.
- **Ensure fair usage across clients** — preventing one client (or one
  buggy integration) from monopolizing shared capacity that other clients
  also depend on.
- **Enforce a business/pricing model** — API tiers (free vs. paid) often
  come with explicit usage limits as a product/monetization decision, not
  purely a technical protection measure.

> **⚠️ Trap:** Rate limiting is often framed purely as "stopping abuse,"
> but a huge fraction of real-world rate-limit triggers are **legitimate
> clients during genuine traffic spikes**, not attackers. Designing rate
> limits (and their failure responses — Section 6) with this in mind,
> rather than treating every rate-limited request as necessarily
> malicious, is important for building a system that degrades gracefully
> rather than punitively.

---

## 2. Rate limiting algorithms

Each algorithm answers "how many requests has this client made recently,
and should this one be allowed?" with different accuracy, memory cost,
and burst-handling behavior.

### 2.1 Fixed Window Counter

Divide time into fixed windows (e.g., 1-minute buckets); count requests
per client per window; reject once the count exceeds the limit within
the current window.

- **Pros:** Simple, cheap (one counter per client per window).
- **Cons:** **Boundary burst problem** — a client can send the full limit
  right at the *end* of one window, then immediately send the full limit
  again at the *start* of the next window, achieving up to **2x** the
  intended rate in a short burst spanning the boundary, since each window
  is counted independently with no memory of the other.

### 2.2 Sliding Window Log

Store a timestamp for every individual request; to check a new request,
count how many stored timestamps fall within the trailing window (e.g.,
the last 60 seconds from *now*, not a fixed calendar-aligned window).

- **Pros:** Perfectly accurate — no boundary burst problem, since the
  window continuously slides with real time rather than resetting at
  fixed points.
- **Cons:** **Memory cost scales with request volume** — storing every
  individual timestamp for every client is expensive at high request
  rates or with many clients, making this impractical at large scale
  despite its accuracy.

### 2.3 Sliding Window Counter

A practical compromise: keep counts per fixed window (like Section 2.1),
but when checking a new request, compute a **weighted average** of the
current window's count and the previous window's count, weighted by how
far into the current window you currently are — approximating a true
sliding window's accuracy without storing every individual timestamp.

- **Pros:** Much cheaper than the sliding log (just two counters per
  client, not one entry per request), while substantially mitigating the
  boundary burst problem (not perfectly, but close enough for nearly all
  practical purposes).
- This is the algorithm most production rate limiters (including common
  implementations behind API gateways) actually use, as the best
  practical balance of accuracy and cost.

### 2.4 Token Bucket

Each client has a "bucket" that holds up to some maximum number of
**tokens**; tokens are added to the bucket at a steady rate (e.g., 10
tokens/second) up to the bucket's capacity; each request consumes one
token, and a request is rejected if the bucket is empty.

- **Pros:** Naturally allows **controlled bursts** — if a client has been
  quiet and accumulated a full bucket, it can burst up to the bucket's
  capacity all at once, then must slow to the steady refill rate — this
  is often exactly the desired behavior (occasional bursts are fine, as
  long as *sustained* rate stays bounded), unlike the fixed-window
  approaches which treat all requests within a window identically
  regardless of burst pattern.
- Widely used precisely because "allow reasonable bursts, but cap
  sustained rate" matches most real-world traffic patterns and business
  requirements better than a strict per-window cap.

### 2.5 Leaky Bucket

Conceptually the inverse of token bucket: requests enter a queue (the
"bucket"), and are processed ("leaked out") at a fixed, steady rate,
regardless of how bursty the incoming request pattern is; if the queue
(bucket) is full, new requests are rejected.

- **Pros:** Produces a perfectly smoothed, constant output rate — useful
  when the *downstream* system genuinely cannot handle any burst at all
  and needs traffic shaped into a steady stream (unlike token bucket,
  which allows bursts to pass through immediately, up to the bucket's
  capacity).
- **Cons:** A legitimate burst of traffic is smoothed out and delayed
  rather than allowed through immediately, even if the system could have
  handled it — a real cost in perceived responsiveness for legitimate
  bursty clients.

> **🎤 Interview Angle:** "Which rate limiting algorithm should we use?"
> reduces to a specific question: does this system need to *allow*
> reasonable bursts (favoring token bucket) or does downstream capacity
> genuinely require a smoothed, constant rate no matter what (favoring
> leaky bucket)? And separately, is the boundary burst problem (Section
> 2.1) an acceptable risk for this use case, or does it need mitigation
> (sliding window counter, or the more expensive sliding window log)?
> Naming the specific algorithm and the specific trade-off driving that
> choice, rather than saying "we'll add rate limiting," is the level of
> precision expected.

---

## 3. Where to enforce rate limits

- **Client-side (cooperative) limiting:** the client itself self-limits
  its request rate — helpful for well-behaved clients, but provides no
  actual protection against a client that ignores it (buggy or
  malicious), so it's never sufficient on its own.
- **API Gateway (Module 03, Module 14):** the most common enforcement
  point — centralizes rate limiting logic for all traffic entering the
  system, before it reaches any backend service, matching the API
  Gateway's role as the natural place for cross-cutting concerns
  (Module 03).
- **Per-service:** individual services enforce their own limits,
  independent of any gateway — useful for protecting a specific
  resource-constrained internal service from being overwhelmed by
  *internal* callers (other services), a scenario an edge-only gateway
  limit wouldn't cover at all, since internal service-to-service traffic
  never passes through the external gateway.

---

## 4. Distributed rate limiting: the hard part at scale

A rate limiter running as multiple independent instances (behind Module
14's load balancing, for its own scalability) faces a genuine distributed
systems problem: **if each instance tracks counts only in its own local
memory, a client hitting different instances across different requests
can exceed the intended global limit** — e.g., a limit of "100
requests/minute" enforced by 5 independent rate limiter instances, each
unaware of the others, could allow up to 500 requests/minute in the worst
case if a client's requests happen to spread evenly across all five.

- **Centralized shared state (e.g., Redis):** all rate limiter instances
  check/update counts in a shared store (Module 08's Redis, again) rather
  than local memory — solves the accuracy problem, but introduces the
  shared store as a new dependency every single request must now hit,
  adding latency and a potential bottleneck/SPOF unless that store is
  itself made highly available (Module 09's replication).
- **Approximate, eventually-consistent counting:** instances periodically
  sync/gossip their local counts to each other (Module 12's gossip
  protocols, applied here) rather than checking a shared store
  synchronously on every request — trades perfect accuracy (a brief
  window where the true global count could be temporarily exceeded) for
  much lower latency and no single shared-store dependency, a direct,
  concrete instance of Module 11's PACELC latency-vs-consistency
  trade-off, now applied specifically to rate limit accuracy.

> **🎤 Interview Angle:** "How would you implement a global rate limit
> across a horizontally-scaled fleet of API servers?" is a direct test of
> whether you recognize this as a distributed systems problem at all,
> not just an algorithm question. Naming the shared-state-vs-approximate
> trade-off explicitly (and being honest that perfect global accuracy at
> low latency and high availability simultaneously isn't free, per every
> trade-off this curriculum has built toward) is the strong answer.

---

## 5. Quotas: the longer-timescale sibling of rate limits

**Rate limits** control short-term burst behavior (requests per second/
minute); **quotas** control longer-term cumulative usage (requests per
day/month, often tied to a billing plan or resource allocation). Both use
overlapping mechanisms (counters, often the same algorithms from Section
2 applied at a longer window), but serve different purposes:

- A rate limit protects against *immediate* overload from any single
  client.
- A quota protects against *sustained over-consumption* relative to what
  a client has paid for or been allocated, even if their short-term rate
  never spikes (e.g., a client steadily making exactly 10 requests/second,
  every second, all month, could stay under any reasonable rate limit
  while still vastly exceeding their monthly quota).

Systems commonly enforce **both simultaneously**, since they protect
against genuinely different failure/abuse patterns.

---

## 6. Communicating limits and admission decisions to clients

- **HTTP 429 (Too Many Requests):** the standard status code for a
  rejected, rate-limited request — distinct from a 5xx server error,
  since the server is working correctly and deliberately declining the
  request, a distinction worth being precise about (Module 03's emphasis
  on correct status code usage).
- **`Retry-After` header:** tells the client how long to wait before
  retrying — directly supports well-behaved clients implementing proper
  backoff (Module 18 covers retry/backoff strategies in depth), turning
  rate limiting from a silent wall into cooperative, communicated
  throttling.
- **Rate limit headers** (commonly `X-RateLimit-Limit`,
  `X-RateLimit-Remaining`, `X-RateLimit-Reset`, though not fully
  standardized across APIs): let well-behaved clients proactively
  self-throttle *before* hitting the limit and receiving a 429 at all,
  rather than discovering the limit only by being rejected.

---

## 7. Admission control: rate limiting's more general cousin

**Admission control** generalizes rate limiting beyond simple per-client
counters — it's the broader principle of a system deciding, at the point
of entry, whether to accept a new unit of work *at all*, based on the
system's *current overall health/load*, not just a per-client quota.

- **Load shedding:** when the system is overloaded (regardless of any
  individual client exceeding their own limit), proactively reject some
  incoming requests to protect the system's ability to serve the requests
  it *does* accept — better to serve 80% of requests well than to accept
  100% and have all of them degrade or time out (a direct real-world
  instance of Module 00's "there is no universally best answer, only the
  best trade-off for the actual constraint" — here, occasionally refusing
  service is the correct choice to preserve overall system health).
- **Priority-based admission:** under load, preferentially admit
  higher-priority requests (e.g., paying customers, or critical
  operations like checkout) over lower-priority ones (e.g., background
  analytics requests) — requires the system to have a meaningful way to
  classify request priority upfront, and a deliberate policy decision
  about which traffic matters most when not everything can be served.
- **Adaptive concurrency limits:** rather than a fixed, manually-tuned
  limit, dynamically adjust how many concurrent requests a service accepts
  based on real-time observed latency/error signals (e.g., automatically
  reducing accepted concurrency the moment response times start
  degrading) — a more sophisticated relative of Module 14's health checks
  and Module 15's backpressure, now proactively controlling *admission*
  rather than only reactively routing around already-unhealthy instances.

> **🤖 AI/ML Callout:** LLM API rate limiting is a distinctive, concrete
> variant of everything in this module: providers commonly limit by
> **tokens per minute (TPM)**, not just requests per minute (RPM), because
> a request's actual cost (GPU time, memory) scales with token count, not
> request count — a single request generating 4,000 output tokens costs
> far more real compute than 40 requests each generating 10 tokens, so a
> pure requests-based limit (any algorithm from Section 2, applied naively
> to "requests" as the unit) would badly mismeasure actual system load.
> This is a direct, practical instance of choosing the *right unit* to
> rate-limit on, matching the actual scarce resource (Module 25's GPU
> memory/compute) rather than a convenient but misleading proxy (raw
> request count) — the same "measure what actually matters, not what's
> easiest to count" principle that shows up throughout capacity planning
> generally (Module 00's back-of-the-envelope estimation).

---

## Cheat Sheet (for fast revision)

- Rate limiting protects against overload (genuine spikes or abuse),
  ensures fair usage, and enforces business/pricing tiers — most
  real-world triggers are legitimate clients during spikes, not
  attackers; design failure responses accordingly.
- Algorithms: Fixed Window (simple, boundary burst risk up to 2x limit),
  Sliding Window Log (perfectly accurate, memory scales with request
  volume — impractical at scale), Sliding Window Counter (practical
  compromise, most common in production), Token Bucket (allows controlled
  bursts up to bucket capacity, then caps sustained rate — matches most
  real traffic), Leaky Bucket (smooths to a perfectly constant output
  rate, delays legitimate bursts).
- Enforcement points: client-side (cooperative only, not sufficient
  alone), API Gateway (most common, centralizes cross-cutting logic),
  per-service (needed for internal service-to-service traffic a gateway
  never sees).
- Distributed rate limiting across multiple limiter instances is a real
  distributed systems problem: local-only counters undercount the true
  global rate. Fix via shared state (Redis — adds a per-request
  dependency/latency) or approximate/gossip-based counting (Module 11's
  PACELC latency-vs-consistency trade-off, applied to rate-limit
  accuracy specifically).
- Quotas (long-term cumulative usage caps) are a different, complementary
  concern from rate limits (short-term burst control) — commonly enforced
  together, since they guard against different abuse/overload patterns.
- Communicate limits properly: HTTP 429 (not a 5xx — the server is
  working correctly), `Retry-After` header for cooperative backoff, rate
  limit headers to let clients self-throttle proactively.
- Admission control generalizes rate limiting: load shedding (reject some
  requests under overload to protect overall system health),
  priority-based admission (favor high-value traffic when not everything
  can be served), adaptive concurrency limits (dynamically tune accepted
  load based on real-time latency/error signals).
- LLM APIs rate-limit by tokens/minute, not just requests/minute, because
  token count — not request count — actually reflects real compute cost;
  a key instance of rate-limiting on the resource that actually matters.

---

## Quiz

1. Explain precisely how the Fixed Window Counter algorithm can allow a
   client to send up to 2x its intended rate limit in a short burst, with
   a concrete numeric example.
2. Contrast Token Bucket and Leaky Bucket in terms of how each handles a
   legitimate client that has been idle and then sends a sudden burst of
   requests — which one allows the burst through immediately, and which
   one smooths it out?
3. Explain why the Sliding Window Log algorithm, despite being the most
   accurate, is often impractical at large scale — what specifically
   grows with request volume?
4. A horizontally-scaled API has 5 independent rate limiter instances,
   each tracking counts only in local memory, enforcing a limit of "100
   requests/minute per client." Explain precisely how a single client
   could exceed the intended global limit, and describe the trade-off
   between the two classes of fix.
5. Explain the difference between a rate limit and a quota using a
   concrete example of a client that would violate one but not the other.
6. Why is HTTP 429 the correct status code for a rate-limited request,
   rather than a 5xx error? What does the distinction communicate to a
   well-behaved client, and what header helps that client behave
   correctly in response?
7. Explain why LLM API providers commonly rate-limit by "tokens per
   minute" rather than "requests per minute," connecting your answer to
   the general principle of choosing what to actually measure for
   capacity/admission control.

<details>
<summary><b>Answers — click to expand</b></summary>

1. Fixed Window Counter resets its count to zero at the start of every
   new fixed time window (e.g., a new window starting exactly on the
   minute), with no awareness of how many requests occurred in the
   *previous* window. Concrete example: with a limit of 100 requests per
   1-minute window, a client could send 100 requests in the final second
   of window A (e.g., at 12:00:59), immediately followed by another 100
   requests in the first second of window B (e.g., at 12:01:00) — since
   each window's counter is independent and both counts (100 in window A,
   100 in window B) individually stay within the per-window limit, the
   algorithm allows all 200 requests to succeed, even though they occurred
   within roughly a 1-second span of real time — double the intended
   sustained rate, achieved purely by exploiting the window boundary.

2. **Token Bucket** allows the burst through **immediately**: if the
   client has been idle, tokens have been accumulating in its bucket up
   to the bucket's maximum capacity, so a sudden burst of requests can
   consume all those accumulated tokens at once, processing the entire
   burst right away (up to the bucket's capacity), before the client is
   throttled back down to the steady refill rate. **Leaky Bucket** instead
   **smooths the burst out**: incoming requests are queued and released
   ("leaked") at a fixed, steady rate regardless of how they arrived, so
   a sudden burst is not processed immediately — it's spread out over
   time according to the fixed leak rate, meaning the client experiences
   delay even though the system might have had spare capacity to handle
   the burst immediately if it had chosen to.

3. Sliding Window Log requires storing an **individual timestamp entry
   for every single request** made by every client, in order to
   accurately count how many fall within the trailing time window at any
   given moment. This means its **memory usage grows directly and
   linearly with request volume** — a client (or a system with many
   clients) making a very large number of requests requires storing a
   correspondingly large number of individual timestamp entries, rather
   than the small, fixed number of counters per client that the other
   algorithms (Fixed Window, Sliding Window Counter, Token/Leaky Bucket)
   require regardless of request volume — at high scale (many clients,
   high request rates), this memory cost becomes prohibitively expensive
   compared to algorithms that only need one or two numbers per client no
   matter how many requests have actually occurred.

4. If each of the 5 rate limiter instances tracks its own local count
   completely independently, with no shared visibility into what the
   *other* instances have counted for the same client, a single client
   whose requests happen to be distributed (e.g., via Module 14's load
   balancing) across all 5 instances could send up to 100 requests to
   *each* instance within the same minute — each instance, seeing only
   its own local count of 100, correctly believes it is enforcing the
   limit — but the client has actually made up to 500 requests globally
   within that minute, 5x the intended limit, because no single instance
   ever saw the client's *total* request count across all instances
   combined. The trade-off between fixes: using a **shared, centralized
   store** (e.g., Redis) that every instance checks/updates gives
   accurate global counting, but adds a network round trip (and a
   dependency whose own availability now matters) to every single rate-
   limit check across every instance. Using **approximate/gossip-based
   counting** (instances periodically syncing local counts to each other)
   avoids that added per-request latency and shared-store dependency, but
   accepts a brief window of potential inaccuracy where the true global
   count could temporarily exceed the intended limit before instances
   have fully synced — a direct instance of Module 11's PACELC latency-
   vs-consistency trade-off, applied specifically to rate-limit accuracy.

5. Example: a client makes exactly 5 requests per second, every single
   second, all day, every day for a month — this client would very likely
   stay comfortably under almost any reasonable **rate limit** (e.g., a
   limit of "100 requests per minute" easily accommodates 5/second =
   300/minute... actually let's use a limit that fits: a rate limit of
   "10 requests per second" is never violated by this client, since they
   never exceed 5/second at any given moment) — but over a full month,
   this client's **cumulative usage** (5 × 86,400 seconds/day × 30 days ≈
   13 million requests for the month) could vastly exceed a **quota**
   tied to their subscription tier (e.g., "1 million requests per month
   included in your plan") — the client never triggers the rate limit
   (their instantaneous/short-term behavior is always well within bounds)
   but has massively over-consumed relative to what they're
   provisioned/paying for, which only a separate, longer-timescale quota
   check would catch.

6. HTTP 429 is correct because the server is functioning **entirely
   correctly** — it received the request, evaluated it, and made a
   deliberate, working decision to decline it due to rate limiting; this
   is fundamentally different from a **5xx error**, which signals that
   the server itself encountered an unexpected failure or malfunction
   while trying to handle the request. This distinction matters to a
   well-behaved client because it tells them precisely *how to respond*:
   a 429 means "you should slow down and retry later, the request itself
   was fine" — an entirely different, and entirely predictable/expected,
   condition — whereas a 5xx might indicate a genuine server-side problem
   that retrying immediately (or at all, without backoff) might not
   resolve, or might even make worse if many clients react to a 5xx by
   retrying aggressively during a real outage. The **`Retry-After`**
   header helps a well-behaved client respond correctly by explicitly
   telling it how long to wait before retrying, turning the 429 into
   cooperative, communicated throttling rather than a client having to
   guess an appropriate backoff duration on its own.

7. Rate-limiting by requests-per-minute treats every request as
   equivalent in cost, but for an LLM API, a request's **actual compute
   cost (GPU time, memory) scales with the number of tokens it processes
   and generates**, not simply with the fact that "one request" occurred
   — a single request generating a very long response (many thousands of
   output tokens) can consume dramatically more real, scarce compute
   resources than dozens of small requests generating only a few tokens
   each. Rate-limiting purely by request count would badly mismeasure
   actual system load, allowing a client sending few-but-massive requests
   to consume far more real capacity than the request-count-based limit
   was designed to protect against, while potentially over-restricting a
   client sending many small, cheap requests. This illustrates the general
   principle (also present in Module 00's back-of-the-envelope estimation
   discipline) of **rate-limiting/measuring the actual scarce resource
   that determines real cost or load**, not a convenient-but-misleading
   proxy for it — tokens (which map much more directly to actual GPU
   compute consumed) are the right unit to limit on for an LLM API,
   exactly as raw request count would be the wrong one.

</details>

---

## What's next

**Module 18 — Resiliency: Timeouts, Retries, Circuit Breakers,
Degradation** closes out **Part IV — Scale and Traffic**, covering what
happens on the *other side* of the request path from this module — not
how much traffic to admit, but how a system should behave when a
downstream dependency it already accepted a request for starts failing or
slowing down, tying together nearly every failure-handling thread from
Modules 00 through 17.
