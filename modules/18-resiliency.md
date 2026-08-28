# Module 18 — Resiliency: Timeouts, Retries, Circuit Breakers, Degradation

> **TL;DR:** This module closes **Part IV** by tackling the question every
> prior module in this part has been circling: given that dependencies
> *will* fail or slow down (Module 02's unreliable network, Module 12's
> unavoidable failure detection uncertainty), how should a service that
> depends on them actually behave? The answer is a small set of
> well-known patterns — timeouts, retries with backoff, circuit breakers,
> bulkheads, and graceful degradation — that together prevent the single
> most dangerous failure mode in distributed systems: a **cascading
> failure**, where one slow or dead component drags down everything that
> calls it, then everything that calls *that*, until the whole system is
> down because of one bad dependency.

---

## 1. Timeouts: the first, non-negotiable line of defense

Every network call (Module 02) must have a **timeout** — a maximum time
to wait for a response before giving up and treating the call as failed.
This sounds obvious, but its absence is one of the most common root
causes of production incidents.

### 1.1 Why no timeout is catastrophic

Without a timeout, a call to a slow or hung dependency **waits
indefinitely** — recall Module 01's discussion of threads and resource
exhaustion: each waiting call typically holds a thread (or a connection,
or memory) for as long as it waits. If a downstream dependency slows
down or hangs, callers pile up waiting indefinitely, exhausting the
caller's own thread pool/connection pool — meaning **the caller itself
becomes unresponsive**, not because it's slow, but purely because it's
stuck waiting on something else that is. This is the seed of a cascading
failure: the caller's own callers now experience the caller as slow/dead,
and the problem propagates outward.

### 1.2 Choosing a timeout value

- **Too short:** legitimate, merely-slightly-slow responses get
  needlessly treated as failures, wasting the work already done and
  triggering unnecessary retries (Section 2) — the exact same
  false-positive risk from Module 12's failure detection discussion,
  now applied to a single request rather than an entire node.
- **Too long:** a genuinely failed/hung dependency keeps callers waiting
  and consuming resources far longer than necessary, worsening the
  resource-exhaustion risk from Section 1.1.
- A reasonable starting point is based on the dependency's own observed
  latency distribution (Module 19's percentiles) — e.g., set a timeout
  somewhat above the p99 latency under normal conditions, so it rarely
  triggers on legitimate slow-but-fine responses, but still bounds the
  worst case to something the caller can tolerate.

> **⚠️ Trap:** A common, subtle failure: service A calls B with a 5-second
> timeout, B calls C with a 10-second timeout. If C is slow (taking 8
> seconds), B will wait the full 8 seconds trying to get C's answer, but
> A gave up on B after 5 seconds — A has already moved on (perhaps
> retrying, Section 2), while B and C are still doing now-wasted work that
> nothing is waiting for anymore. **Timeout budgets should generally
> decrease as you go deeper into a call chain**, not increase — an
> upstream service's timeout should account for, and generally be longer
> than, the sum of what it allows its downstream dependencies to take, not
> shorter.

---

## 2. Retries: turning transient failures into successes, carefully

A timed-out or failed call is often **transient** (a momentary network
blip, a brief spike in downstream load) — retrying can succeed where the
original attempt failed. But retries done carelessly can make things
dramatically worse.

### 2.1 Exponential backoff and jitter

- **Exponential backoff:** each successive retry waits longer than the
  last (e.g., 1s, 2s, 4s, 8s...) rather than retrying immediately or at a
  fixed interval — giving a struggling downstream dependency increasing
  room to recover, rather than continuing to hammer it at the same rate
  that may have contributed to its trouble in the first place.
- **Jitter:** add randomness to the backoff delay (rather than every
  client backing off to *exactly* 1s, 2s, 4s...) — without jitter, many
  clients that failed at roughly the same time (e.g., because a shared
  dependency had a brief blip affecting all of them simultaneously) will
  all retry at the *exact same* synchronized moments, recreating **the
  cache stampede/thundering herd problem from Module 08**, just now
  applied to retry timing instead of cache expiration timing — jitter
  spreads retries out over a window instead of a single synchronized
  instant, directly avoiding this.

### 2.2 Retry budgets and giving up

Retrying indefinitely is not resilience — it's a way of guaranteeing that
a struggling dependency stays overwhelmed indefinitely, since retried
traffic adds to (rather than relieves) its load. A **retry budget** caps
the total retries allowed (e.g., "retry at most 3 times" or "spend no
more than 30% of a service's request volume on retries at any given
time"), after which the caller gives up and surfaces a failure (or falls
back — Section 5) rather than continuing to add load to an already-struggling
system.

### 2.3 The idempotency requirement, revisited

This is the direct, practical payoff of Module 00, Module 03, and Module
13's repeated idempotency discussion: **retries are only safe for
idempotent operations**, or operations made idempotent via an idempotency
key. Retrying a non-idempotent operation blindly (Module 00's `x += 1`
example, or Module 03's `POST /orders` without an idempotency key) risks
duplicating the very side effect the retry was meant to safely repeat.

> **🎤 Interview Angle:** "We added retries with exponential backoff" is
> an incomplete answer without also addressing: (1) jitter, to avoid
> synchronized retry storms, (2) a retry budget/cap, to avoid
> indefinitely piling load onto a struggling dependency, and (3) whether
> the operation being retried is actually safe to retry at all. All three
> are commonly-probed follow-ups, and this module's structure is
> literally the checklist.

---

## 3. Circuit breakers: failing fast instead of failing slow

Retries and timeouts handle *individual* failed calls, but if a
dependency is **persistently** down (not just transiently blipping),
continuing to time out and retry against it on every single request is
wasteful and slow for every caller — a **circuit breaker** addresses this
by tracking a dependency's recent failure rate and, once it crosses a
threshold, **stops calling it entirely for a while**, failing immediately
instead (Module 12's failure detection concept, now applied
per-dependency at the calling service, rather than cluster-wide).

### 3.1 The three states

- **Closed** (normal operation): calls pass through to the dependency
  normally; failures are tracked.
- **Open:** once failures exceed a threshold, the circuit "trips" open —
  calls **fail immediately** without even attempting to reach the
  dependency, for a configured cooldown period. This is the "fail fast"
  behavior: rather than every caller separately waiting out a full
  timeout against a dependency that's very likely to fail anyway, the
  circuit breaker short-circuits that wasted wait, immediately returning
  a failure (or triggering Section 5's fallback).
- **Half-open:** after the cooldown period, the circuit allows a **small
  number of test calls** through — if they succeed, the circuit closes
  again (resuming normal operation); if they fail, it reopens (extending
  the cooldown) — this avoids the extremes of either "keep hammering a
  dead dependency forever" or "never try it again even after it's
  recovered."

> **📐 Numbers:** Without a circuit breaker, if a downstream dependency is
> fully down and every caller uses a 5-second timeout, every single
> request touching that dependency takes the full 5 seconds to fail —
> at high request volume, this alone can exhaust the caller's own thread/
> connection pool (Section 1.1's resource exhaustion risk) purely from
> requests all waiting out their timeout simultaneously. With a circuit
> breaker in the open state, those same requests fail in milliseconds
> instead, freeing up resources immediately rather than tying them up for
> the full timeout duration — this difference alone is often what
> separates "one dependency degrades" from "one dependency's failure
> cascades into a full outage."

---

## 4. Bulkheads: isolating failure domains

Named after a ship's watertight compartments (a hull breach floods one
compartment without sinking the whole ship), a **bulkhead** isolates
resources (thread pools, connection pools) **per dependency**, so that
one slow/failing dependency exhausting *its own* allocated resources
doesn't also starve calls to *other*, healthy dependencies that happen to
share the same calling service.

- **Without bulkheads:** if a service calls both dependency A and
  dependency B using one shared thread pool, and A becomes slow (Section
  1.1's resource exhaustion), all threads can end up stuck waiting on A —
  leaving none available to handle calls to B, even though B is
  completely healthy. B's calls fail not because B is broken, but purely
  because A's problem consumed the shared resource pool.
- **With bulkheads:** A and B each get their own, separate, bounded
  resource pool (e.g., a dedicated thread pool per dependency) — A
  becoming slow can exhaust *its own* pool, but B's calls continue
  succeeding normally using B's separate, unaffected pool.

> **🎤 Interview Angle:** Bulkheads and circuit breakers solve related but
> distinct problems, and conflating them is a common gap: a circuit
> breaker decides *whether to keep calling a specific dependency at all*;
> a bulkhead decides *how much shared resource any single dependency can
> consume*, limiting the blast radius even before a circuit breaker would
> trip. A strong answer to "how do you prevent one dependency's failure
> from taking down the whole service" names both, and explains what each
> specifically contributes.

---

## 5. Graceful degradation: staying useful when you can't be perfect

Sometimes the right response to a failing dependency isn't "fail the
whole request" — it's "serve a reduced, but still useful, experience."

- **Fallback values / cached stale data:** if a recommendation service is
  down, show a generic/cached "popular items" list instead of a
  personalized one, rather than showing an error or breaking the whole
  page — directly connecting to Module 08's caching (serving a
  known-stale cached value on-purpose, as a deliberate fallback, rather
  than only as an optimization).
- **Feature flags to disable non-critical features under load:**
  proactively (or automatically, triggered by monitoring) turning off
  expensive, non-essential functionality (e.g., "related products"
  widgets, detailed analytics) during a load spike or partial outage, to
  preserve capacity for the truly critical path (e.g., checkout) —
  directly connecting to Module 17's priority-based admission control,
  applied at the feature level rather than the request level.
- **Partial results:** returning what *can* be successfully gathered
  (e.g., 4 out of 5 widgets on a dashboard loaded successfully) rather
  than failing the entire page because one component's data source is
  unavailable.

> **🤖 AI/ML Callout:** Graceful degradation is a first-class design
> concern in production LLM applications: if a primary, more capable (but
> slower/more expensive/rate-limited, Module 17) model is unavailable or
> overloaded, a resilient system falls back to a smaller, faster, cheaper
> model to keep serving *some* answer rather than failing the request
> entirely — the exact same "serve a reduced but still useful experience"
> principle as the generic-recommendations fallback above, just with
> model tier as the thing being degraded instead of personalization.
> Similarly, if a RAG system's vector search (Module 26) is unavailable,
> falling back to the LLM's own parametric knowledge (accepting reduced
> accuracy/freshness) rather than failing the whole request outright is
> the same pattern again.

---

## 6. Cascading failures: why all of this matters together

A **cascading failure** is what happens when these protections are
*absent*: one dependency (D) becomes slow → callers of D (C) lack
timeouts, so they hang waiting → C's own resource pool gets exhausted
(Section 1.1) → C becomes slow/unresponsive to *its* callers (B), even
though C's own logic was never actually broken → B experiences the same
resource exhaustion → this propagates outward, and what started as one
slow, non-critical dependency ends up taking down services that have no
direct relationship to it at all, purely through resource exhaustion
propagating backward through the call graph.

Every mechanism in this module is a specific circuit-breaker-like
interruption of this propagation chain:

- **Timeouts** bound how long any single hop can hold resources.
- **Circuit breakers** stop *repeatedly* hitting the same failing
  dependency once its failure is well-established, avoiding wasted
  timeout-waiting entirely.
- **Bulkheads** ensure one dependency's resource exhaustion can't spill
  over into calls to unrelated, healthy dependencies.
- **Retries with backoff/jitter/budgets** avoid a naive retry strategy
  itself becoming the thing that overwhelms an already-struggling
  dependency further.
- **Graceful degradation** ensures that even when a dependency genuinely
  can't be reached, the caller has a defined, tested path to still return
  something useful rather than failing outright (or worse, hanging and
  contributing to the cascade).

> **🎤 Interview Angle:** "Design a resilient system" or "what happens if
> service X goes down" questions are ultimately testing whether you
> understand cascading failure as the *mechanism*, and this module's five
> patterns as the *specific, complementary defenses* against it — not as
> five disconnected buzzwords to list. A strong answer explains the
> propagation chain explicitly (as above) and then names which specific
> pattern interrupts which specific link in that chain, which is exactly
> the level of connective, mechanism-level understanding this entire
> curriculum has been building toward since Module 00.

---

## Cheat Sheet (for fast revision)

- Timeouts are non-negotiable on every network call — without one, a
  hung dependency causes callers to wait indefinitely, exhausting their
  own resources (threads/connections) and becoming unresponsive
  themselves, seeding a cascading failure. Timeout budgets should shrink
  going deeper into a call chain, not grow.
- Retries handle transient failures, but need: exponential backoff (give
  the dependency room to recover), jitter (avoid synchronized retry
  storms — Module 08's stampede problem, replayed), and a retry budget
  (stop adding load to an already-struggling dependency indefinitely).
  Retries are only safe for idempotent operations (Module 00/03/13).
- Circuit breakers track failure rate and "fail fast" once a dependency
  is persistently failing — Closed (normal) → Open (fail immediately, no
  wasted timeout-waiting) → Half-open (test a few calls, then close or
  reopen based on the result).
- Bulkheads isolate resource pools per dependency, so one dependency's
  resource exhaustion can't starve calls to other, healthy dependencies
  sharing the same caller. Distinct from circuit breakers: bulkheads
  limit blast radius; circuit breakers decide whether to keep calling a
  dependency at all.
- Graceful degradation serves a reduced-but-useful experience (cached
  stale fallback data, disabling non-critical features under load,
  partial results) instead of failing outright — connects to Module 08's
  caching and Module 17's priority-based admission, applied at the
  feature/response level.
- Cascading failure is the mechanism all five patterns defend against:
  one slow dependency → callers hang (no timeout) → callers' own
  resources exhausted → callers become slow/unresponsive to *their*
  callers → propagates outward. Each pattern interrupts a specific link
  in this chain.

---

## Quiz

1. Explain precisely how the absence of a timeout on a network call can
   turn one slow dependency into an unresponsive caller, even though the
   caller's own logic was never broken.
2. Service A (5s timeout) calls Service B (10s timeout), which calls
   Service C. C is slow, taking 8 seconds to respond. Explain what
   happens across all three services, and state the general principle
   about how timeout budgets should be structured across a call chain.
3. Explain precisely why retrying without jitter can recreate Module 08's
   cache stampede problem, using a concrete scenario.
4. Why is "retries are only safe for idempotent operations" not just a
   restatement of an earlier module's point, but a specific, practical
   consequence of it? Name the earlier modules this connects to.
5. Explain the difference between what a circuit breaker protects against
   and what a bulkhead protects against, using a scenario where a service
   calls two independent dependencies, A and B, and A becomes slow.
6. A recommendation service goes down entirely. Describe two different
   graceful degradation strategies a product page depending on it could
   use, and explain why "show an error and stop loading the page" is the
   worse option by comparison.
7. Walk through the full cascading failure chain from a single slow
   dependency to a multi-service outage, and for each link in that chain,
   name the specific pattern from this module that would have interrupted
   it.

<details>
<summary><b>Answers — click to expand</b></summary>

1. Without a timeout, a call to a slow dependency **waits indefinitely**
   for a response. Each such waiting call typically holds onto a
   resource on the caller's side — a thread, a connection from a
   connection pool, allocated memory — for the entire duration of the
   wait. If many requests to this slow dependency arrive concurrently
   (which is likely, especially under normal or elevated traffic), each
   one ties up its own slice of the caller's limited resource pool
   (Module 01's finite thread/connection resources) — once enough of
   these accumulate, the caller's *entire* resource pool can become
   exhausted, meaning the caller has no resources left to handle *any*
   other request, including ones completely unrelated to the slow
   dependency. The caller is now effectively unresponsive — not because
   any of its own code is broken or slow, but purely because it's
   holding all its available capacity hostage waiting on something else
   entirely.

2. When A calls B, A will wait at most 5 seconds before giving up (timing
   out) on B, per A's own configured timeout. Meanwhile, B has called C
   with a 10-second timeout, and C takes 8 seconds to actually respond —
   since 8 seconds is within B's 10-second timeout for C, B will
   genuinely wait the full 8 seconds for C's answer. But A already gave
   up on B after 5 seconds — A has moved on (perhaps retrying, or
   returning an error/fallback to whatever called it), while B is still
   sitting there for 3 more seconds waiting on C's response that, once it
   finally arrives, will be sent back to A — except A is no longer
   listening or waiting for it at all, so that work (B's wait, C's
   processing) was entirely wasted. The general principle: **timeout
   budgets should generally shrink, not grow, as you go deeper into a
   call chain** — an upstream service's timeout should be set with full
   awareness of (and generally exceed) what it allows its own downstream
   calls to take, not be shorter than a downstream dependency's own
   timeout, which is exactly the misconfiguration in this scenario (A's
   5s < B's 10s, when it should have been the reverse or at least
   accounted for it).

3. Concrete scenario: a shared downstream dependency experiences a brief,
   momentary blip (e.g., a few seconds of elevated latency or errors),
   causing a large number of concurrent callers to fail or time out at
   roughly the same real-world moment. If every one of those callers uses
   the *exact same* backoff schedule with no randomness (e.g., every
   single one waits precisely 2 seconds and then retries), all of them
   will retry at almost exactly the same instant, 2 seconds later —
   recreating a large, synchronized burst of traffic hitting the
   dependency all at once, structurally identical to Module 08's cache
   stampede (where many concurrent cache misses for the same expired key
   all hit the database simultaneously). The dependency, which may have
   only just started recovering from its original blip, now gets hit
   with this synchronized retry burst, potentially causing it to fail
   again — and if every caller's retry schedule remains synchronized,
   this pattern can repeat on every subsequent retry attempt as well.
   Jitter (adding randomness to each caller's actual backoff delay)
   spreads these retries out over a window of time instead of a single
   synchronized instant, directly avoiding this self-inflicted, repeated
   burst pattern.

4. It's a specific, practical consequence — not just a restatement —
   because it applies the *general* idempotency principle (first
   introduced in **Module 00**, formalized for API design in **Module
   03**, and made central to correctness in **Module 13**'s distributed
   transaction handling) to a very specific, concrete operational
   decision: *should this particular failed call be automatically
   retried by this particular resiliency mechanism, right now?* The
   general principle establishes *why* idempotency matters (safe retry
   under uncertainty about whether a prior attempt succeeded); this
   module's retry logic is the actual place in a running system where
   that abstract principle gets checked and acted on — if a service
   implements automatic retries (Section 2) without verifying the
   underlying operation is idempotent (or has been made idempotent via
   an idempotency key), it will, in practice, occasionally duplicate
   non-idempotent side effects (like Module 00's `x += 1` example, or a
   `POST /orders` without an idempotency key from Module 03) — turning a
   resiliency feature meant to *improve* correctness into a source of
   real, concrete data-correctness bugs.

5. In this scenario, dependency A becomes slow. A **circuit breaker**
   specifically protects against **continuing to call A itself** once
   it's clear A is persistently failing/slow — once A's failure rate
   crosses a threshold, the circuit breaker for A trips open, and further
   calls to A fail immediately rather than each one separately waiting
   out a timeout against a dependency very likely to fail anyway; this
   is entirely about the calling service's relationship *to A
   specifically*, and doesn't inherently affect calls to B. A **bulkhead**
   specifically protects **calls to B from being affected by A's
   slowness at all** — if A and B share the same underlying resource pool
   (e.g., one shared thread pool for all outbound calls), A's slowness
   causing many threads to get stuck waiting on A (absent other
   protections) could exhaust that shared pool entirely, leaving no
   threads available to make calls to B even though B is completely
   healthy; a bulkhead gives A and B *separate*, isolated resource pools,
   so A monopolizing/exhausting *its own* pool has no effect on B's
   separate pool and B's calls continue succeeding normally. The
   distinction: circuit breaker = "should I keep trying to reach this
   specific troubled dependency," bulkhead = "can this dependency's
   trouble spill over and affect my calls to completely different,
   healthy dependencies."

6. Two graceful degradation strategies: **(a)** show a **cached/fallback
   generic "popular items" list** instead of the personalized
   recommendations that would normally come from the now-unavailable
   recommendation service — the page still shows *something* relevant and
   useful in that section, just not personalized. **(b)** Use a **feature
   flag to hide the recommendations widget/section entirely** for the
   duration of the outage, letting the rest of the page (product details,
   pricing, add-to-cart, etc. — the actually critical functionality) load
   and function completely normally, simply omitting the one non-critical
   section that depends on the down service. "Show an error and stop
   loading the page" is worse because it makes a **single, non-critical**
   component's failure (recommendations) block access to the **entire
   page**, including all the critical functionality (viewing the product,
   purchasing it) that has no actual dependency on the failed
   recommendation service at all — the user loses access to everything
   because of a failure in something they may not have even needed or
   noticed was missing, which is a strictly worse outcome than either
   degradation strategy above for the vast majority of users.

7. The chain: **(1)** A dependency (D) becomes slow. **(2)** Callers of D
   have no timeout, so they wait indefinitely for D's response — this
   link would be interrupted by a **timeout**, bounding how long any
   caller waits before giving up. **(3)** Even with a timeout, if callers
   keep retrying D on every failed/timed-out call without limit, they
   keep adding load to D and keep tying up their own resources waiting
   out each attempt's timeout — this link is interrupted by a **circuit
   breaker** (stops calling D altogether once its failure is
   well-established, failing fast instead of repeatedly waiting out
   timeouts) and by **retry budgets/backoff/jitter** (bounding how much
   retry traffic D receives, and avoiding synchronized retry storms).
   **(4)** Callers' resource pools (threads/connections) get exhausted
   from all the (timed-out or retried) calls to D piling up — this link
   is interrupted by **bulkheads**, which would have isolated D's calls
   into their own resource pool, preventing D's trouble from exhausting
   resources shared with calls to *other*, healthy dependencies.
   **(5)** Even so, calls that genuinely depend on D still can't succeed
   — this link is interrupted by **graceful degradation**, providing a
   defined fallback (cached data, a disabled feature, a partial result)
   so the caller can still return something useful instead of failing
   outright or (absent a fallback) propagating the failure further
   outward to *its own* callers, which is exactly how the cascade would
   otherwise continue spreading to services with no direct relationship
   to D at all.

</details>

---

## What's next

This closes **Part IV — Scale and Traffic**. **Module 19 —
Observability: Metrics, Logs, Traces, SLI/SLO/Error Budgets** opens
**Part V — Running It in Production**, covering how you actually *know*
whether any of Part IV's mechanisms (load balancing, rate limiting,
circuit breakers, timeouts) are working correctly in a live system,
rather than just trusting they're configured right.
