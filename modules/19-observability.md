# Module 19 — Observability: Metrics, Logs, Traces, SLI/SLO/Error Budgets

> **TL;DR:** Every mechanism in Parts III and IV — replication, circuit
> breakers, rate limiting, timeouts — is only as good as your ability to
> verify it's actually working correctly in production, right now. This
> module opens **Part V — Running It in Production** with observability:
> the three complementary data types (metrics, logs, traces) that let you
> answer "what is my system actually doing?", and the framework (SLIs,
> SLOs, error budgets) that turns raw observability data into an actual
> decision-making tool, rather than just a wall of dashboards nobody acts
> on.

---

## 1. The three pillars, and what each is actually for

These are frequently listed together as if interchangeable — they're not;
each answers a different question, and conflating them leads to using the
wrong tool for a given debugging task.

- **Metrics:** numeric measurements aggregated over time (request count,
  error rate, latency). Answer **"how much / how often / how fast, in
  aggregate?"** — cheap to store and query even at huge scale (since
  they're pre-aggregated numbers, not raw individual events), and the
  natural fit for dashboards, alerting, and trend detection.
- **Logs:** discrete, timestamped records of specific events, usually with
  rich contextual detail (an error message, a stack trace, a specific
  request's parameters). Answer **"what exactly happened, for this
  specific instance?"** — much more expensive to store at scale than
  metrics (every event, not an aggregate), but essential for diagnosing
  *why* something happened once you already know *that* it happened.
- **Traces:** the path a single request took across multiple services,
  broken into **spans** representing each hop/operation and how long it
  took. Answer **"where, specifically, in a multi-service call chain, did
  this particular request spend its time or fail?"** — the only one of
  the three that's inherently about a request's journey *across service
  boundaries*, rather than about one service in isolation.

> **🎤 Interview Angle:** "How would you debug a spike in p99 latency
> across your microservices?" is a question about correctly sequencing
> these three tools: **metrics** first tell you *that* p99 latency spiked
> and roughly *when* (aggregate trend detection); **traces** then show you
> *which specific service* in the call chain is actually contributing the
> extra latency for affected requests (Module 18's cascading failure
> discussion made concrete and diagnosable); **logs** from that specific
> service, for a specific slow trace's time window, then tell you *why*
> (an error, a slow query, a specific input triggering pathological
> behavior). Using logs to search for a latency spike across dozens of
> services with no tracing, or using traces to try to understand an
> aggregate trend, are both examples of reaching for the wrong pillar.

---

## 2. Metrics: percentiles over averages, and push vs. pull

### 2.1 Why percentiles, not just averages

Recall Module 00's original point: an average latency of 50ms can hide a
distribution where 99% of requests take 10ms and 1% take 4 seconds — the
average looks fine, but a meaningful fraction of real users are having a
terrible experience. **Percentiles (p50, p95, p99, sometimes p999)**
directly answer "what latency does the slowest X% of requests
experience?" — p99 specifically is the standard way to talk about
**tail latency**, and it's disproportionately important because at high
request volume, "1% of requests" can still be a very large absolute
number of genuinely bad experiences.

> **⚠️ Trap:** Averaging percentiles across multiple instances/time
> windows is mathematically invalid — you cannot average several
> machines' individual p99 values and get a meaningful cluster-wide p99;
> percentiles must be computed from the full underlying distribution of
> raw data points, not averaged after the fact from other percentiles.
> This is a common, subtle metrics-pipeline mistake worth knowing to
> avoid.

### 2.2 Metric types

- **Counter:** a value that only increases (e.g., total requests served)
  — useful for computing *rates* (requests/sec) by looking at the rate of
  change over time, not the raw cumulative value itself.
- **Gauge:** a value that can go up or down (e.g., current memory usage,
  current number of active connections) — represents an instantaneous
  state, not a cumulative count.
- **Histogram:** buckets observations into ranges (e.g., "how many
  requests took 0-10ms, 10-50ms, 50-100ms..."), which is what enables
  percentile calculation after the fact from the raw distribution.

### 2.3 Push vs. pull metric collection

- **Push:** each service actively sends its metrics to a central
  collector on its own schedule.
- **Pull:** a central system (e.g., Prometheus) periodically **scrapes**
  (requests) metrics from each service's exposed metrics endpoint.
- Pull has a notable advantage directly connected to Module 14's health
  checks: **a service that fails to respond to a scrape is immediately,
  implicitly detected as down or unreachable** — the absence of data *is*
  a signal — whereas with push, a dead service simply stops sending
  data, which can be harder to distinguish from "this service just has
  nothing to report right now" without additional, separate liveness
  detection.

---

## 3. Logs: structure and correlation

### 3.1 Structured logging

Modern logging favors **structured logs** (e.g., JSON objects with named
fields: `timestamp`, `level`, `service`, `user_id`, `message`) over
unstructured free-text lines — structured logs can be efficiently
queried, filtered, and aggregated (e.g., "show me all `ERROR`-level logs
for `user_id=42` in the last hour"), while free-text logs require fragile
text-parsing/regex to extract the same information reliably at scale.

### 3.2 Correlation IDs: connecting logs across services

In a microservices architecture (Module 22 will cover this
architecture pattern directly), a single user-facing request can trigger
calls across many services — without a shared identifier, correlating
"which log lines, across which services, all relate to this one specific
request" is nearly impossible. A **correlation ID** (or **request ID**,
or **trace ID** — Section 4 formalizes this) is generated once at the
entry point of a request and passed along (typically via an HTTP header)
to every downstream service call, with every service including it in
every log line it emits for that request — letting you query "give me
every log line, from every service, for correlation ID X" and reconstruct
the full picture of one request's journey.

> **⚠️ Trap:** Logging sensitive data (passwords, full credit card
> numbers, personal identifying information) in plaintext is a real,
> common security/compliance failure (connects forward to Module 21's
> security discussion) — structured logging makes this risk *easier* to
> accidentally introduce at scale (a field innocuously named `payload`
> that happens to contain a full request body including sensitive fields)
> and correspondingly easier to systematically prevent (via automated
> redaction/scrubbing rules applied consistently to known-sensitive field
> names before logs are ever written or shipped).

---

## 4. Distributed tracing: following one request across service boundaries

A **trace** represents one end-to-end request; it's composed of multiple
**spans**, each representing one unit of work (a single service call, a
single database query) within that request, with parent-child
relationships showing which span triggered which (e.g., Service A's span
is the parent of the span representing its call to Service B).

### 4.1 Trace context propagation

For spans across different services to be correctly assembled into one
coherent trace, a **trace context** (containing the trace ID and the
current span ID) must be **propagated** from each service to the next,
typically via HTTP headers on every outbound call — this is precisely the
correlation ID concept from Section 3.2, now formalized with a standard
structure (trace ID + span ID + parent span ID) specifically designed to
reconstruct the full call graph and per-hop timing, not just to group
related log lines.

### 4.2 Why this matters for exactly the problems Module 18 introduced

A trace visualized as a timeline (a common visualization: a horizontal bar
per span, showing start time and duration, nested to show parent-child
relationships) makes Module 18's cascading-failure and timeout-budget
problems **directly visible**: you can literally see that Service A's
span (5s) ended before Service B's downstream span (8s) completed,
confirming the exact call-chain-timeout-budget misconfiguration from
Module 18's Question 2 — without tracing, this same diagnosis would
require painstakingly correlating separate logs and timestamps across
multiple services' independent logging systems by hand.

> **🤖 AI/ML Callout:** Tracing an LLM application's request (Module 27)
> is directly analogous to tracing a microservices call chain, just with
> different span types: a single user request might have spans for
> "retrieve context from vector DB" (Module 26), "construct prompt,"
> "call LLM API" (often the dominant latency contributor, given
> generation time), and "post-process/validate response" — visualizing
> this as a trace immediately reveals whether a slow response is due to
> retrieval latency, the LLM call itself, or something else entirely,
> exactly the same diagnostic value tracing provides for any other
> multi-hop distributed system.

---

## 5. SLIs, SLOs, and SLAs: from raw data to a decision framework

This section formalizes Module 00's "availability" discussion into a
concrete, usable operational framework.

- **SLI (Service Level Indicator):** a specific, measured metric that
  reflects user-facing quality (e.g., "the percentage of requests that
  complete successfully within 200ms," or "the percentage of requests
  returning a non-5xx status code"). This is what you actually *measure*.
- **SLO (Service Level Objective):** an internal *target* for an SLI
  (e.g., "99.9% of requests should succeed within 200ms, measured over a
  rolling 30-day window"). This is the goal you hold the system/team
  accountable to.
- **SLA (Service Level Agreement):** an external, often *contractual*
  commitment to customers, typically with defined consequences (credits,
  refunds) for missing it — usually set *looser* than the internal SLO,
  so the team has margin to detect and respond to SLO violations before
  they ever become customer-facing SLA breaches.

> **⚠️ Trap:** SLIs must be chosen to reflect **actual user experience**,
> not just whatever happens to be easiest to measure — a classic mistake
> is measuring "server-side average response time" as an SLI, which can
> look fine while actual users experience slow page loads due to
> client-side rendering, network conditions between the user and the
> server (Module 02), or CDN cache misses (Module 08) that never show up
> in a purely server-side metric at all.

### 5.1 Error budgets: the practical mechanism SLOs actually enable

An **error budget** is the direct, actionable consequence of setting an
SLO: if your SLO is 99.9% success over 30 days, your error budget is the
*allowed* 0.1% of requests that can fail without violating the SLO — a
concrete, spendable quantity, not just an abstract target.

- **If the error budget is being consumed responsibly** (well within the
  allowance), the team has room to take calculated risks: ship new
  features faster, run experiments, deploy more frequently.
- **If the error budget is nearly or fully exhausted**, this becomes an
  explicit, pre-agreed trigger to **halt new feature work and prioritize
  reliability** — fixing the underlying causes of the failures consuming
  the budget — until the budget recovers.

This turns the abstract "reliability vs. velocity" tension every
engineering organization faces into a **concrete, pre-negotiated,
numeric decision rule**, rather than an ongoing subjective argument
re-litigated after every incident.

> **🎤 Interview Angle:** "How do you decide whether it's safe to deploy
> a risky change right now?" or "how do you balance moving fast with
> reliability?" are directly answerable via error budgets — naming this
> concept by name, and explaining that it converts a values-based tension
> into an objective, numeric decision rule everyone agreed to in advance,
> is a strong, senior-level answer that goes beyond "we try to be
> careful."

---

## 6. Alerting: on symptoms, not causes

A common, costly anti-pattern: alerting on every possible underlying
*cause* (CPU usage crossed 80%, a specific service's error log count
crossed some threshold, disk usage crossed 90%) rather than on
**user-facing symptoms** (the SLI itself degrading, e.g., "success rate
dropped below 99.5%"). The better default practice: **alert on SLO
violations (or imminent violations) directly**, and use the detailed
metrics/logs/traces from Sections 1-4 for *diagnosis* once an alert
fires, rather than generating a separate, noisy alert for every possible
individual cause that *might* eventually lead to a symptom.

- **Why this matters:** alerting on every possible cause produces
  **alert fatigue** — a flood of alerts, many of which don't actually
  correspond to real user impact (CPU at 85% might be completely fine and
  expected under current load), training engineers to ignore or
  deprioritize alerts generally, which is dangerous precisely because it
  means a *genuinely* critical alert is more likely to be dismissed
  amid the noise.
- Symptom-based alerting (tied directly to SLIs/SLOs) ensures every alert
  that fires corresponds to something that actually, measurably matters
  to users — a much higher signal-to-noise ratio, and a direct,
  practical application of this module's SLI framework rather than a
  separate, disconnected alerting philosophy.

---

## Cheat Sheet (for fast revision)

- Three pillars, different questions: metrics (how much/how often, in
  aggregate — cheap, good for dashboards/alerting/trends), logs (what
  exactly happened, for one instance — rich detail, more expensive at
  scale), traces (where in a multi-service call chain did time/failure
  occur — the only pillar inherently about cross-service request
  journeys). Standard debugging sequence: metrics detect → traces
  localize → logs explain.
- Percentiles (p50/p95/p99) reveal tail latency an average hides
  (Module 00); never average percentiles across instances — recompute
  from raw distributions. Counter (only increases), gauge (up or down),
  histogram (buckets enabling percentile computation).
- Pull-based metrics (Prometheus-style scraping) get free liveness
  detection (a non-responding scrape target is implicitly down) that
  push-based collection doesn't provide as directly.
- Structured logs (queryable fields) + correlation/trace IDs (propagated
  across every service call) let you reconstruct one request's full
  journey across a distributed system — essential in microservices.
  Watch for accidental sensitive-data logging.
- Distributed tracing = spans (one unit of work) + parent-child
  relationships, assembled via propagated trace context; makes Module
  18's cascading-failure/timeout-budget problems directly visible as a
  timeline, rather than requiring manual cross-service log correlation.
- SLI (what you measure, reflecting real user experience) → SLO
  (internal target) → SLA (looser, external/contractual commitment,
  giving margin before customer-facing breach).
- Error budget = the allowed failure rate implied by an SLO, turned into
  a concrete, spendable decision rule: budget healthy → ship faster;
  budget exhausted → halt features, prioritize reliability. Converts the
  velocity-vs-reliability tension into an objective, pre-agreed rule.
- Alert on symptoms (SLI/SLO violations) directly, not on every possible
  underlying cause — cause-based alerting produces alert fatigue, which
  makes genuinely critical alerts more likely to be missed.

---

## Quiz

1. A service reports an average response time of 80ms, well within
   target, but a significant number of real users are complaining about
   slow page loads. Explain what metric this team should be looking at
   instead, and why the average can look fine while this is happening.
2. Explain precisely why "averaging the p99 latency of 10 individual
   servers" doesn't give you a valid cluster-wide p99, and what the
   correct approach is instead.
3. Walk through the correct sequence of using metrics, traces, and logs
   to debug a reported latency spike in a system with a dozen
   microservices — explain what question each pillar answers in that
   sequence, and why using them in the wrong order would be inefficient.
4. Explain what a correlation/trace ID actually solves, using a concrete
   scenario of a request that touches 4 different services and fails in
   the third one.
5. A team sets an SLO of "99.95% of requests succeed" but chooses to
   measure this using server-side processing success only, ignoring
   client-side and network-level failures. Explain what's wrong with this
   choice of SLI, using a concrete scenario where it would mask real user
   pain.
6. Explain precisely what an error budget is, and how it functions as a
   decision-making tool rather than just a reporting metric — give a
   concrete example of a decision it would drive.
7. Explain why alerting on "CPU usage > 80%" for every service is
   considered a weaker practice than alerting on "success rate dropped
   below the SLO threshold," and name the specific downstream risk of the
   weaker approach.

<details>
<summary><b>Answers — click to expand</b></summary>

1. The team should be looking at **tail latency percentiles**,
   specifically **p95 or p99**, rather than the average. An average of
   80ms is entirely consistent with a distribution where the vast
   majority of requests are genuinely fast (say, 95% of requests
   complete in 20ms) while a meaningful minority — the exact users who
   are complaining — experience dramatically slower responses (say, the
   remaining 5% take 800ms-2s or more); the average blends these together
   into a single number that looks healthy, even though a real,
   non-trivial fraction of actual users are having a bad experience. This
   is exactly Module 00's original point about why percentiles, not
   averages, are the standard way to characterize latency — averages can
   hide exactly this kind of "mostly fine, but a meaningful chunk of
   users are having a genuinely bad time" pattern.

2. Percentiles are computed from the shape of an entire underlying
   distribution of individual data points — you cannot mathematically
   derive a valid aggregate percentile by averaging several *already-
   computed* percentile values from different sources, because averaging
   discards the actual shape/spread of each individual distribution that
   the percentile calculation depends on (e.g., one server's p99 might be
   driven by a handful of genuine outliers, while another's p99 reflects
   a more uniformly elevated latency — averaging these two numbers
   produces a value that doesn't correspond to any real, meaningful point
   in the *combined* distribution of all requests across both servers).
   The correct approach is to combine the **raw underlying distributions**
   (e.g., histogram buckets, Section 2.2) from all the individual servers
   into one unified distribution first, and *then* compute the desired
   percentile (p99, etc.) from that single, correctly-combined dataset —
   most metrics systems designed for this (e.g., using histogram-based
   aggregation) are built specifically to support this correct
   combination method, rather than naively averaging pre-computed
   percentile values.

3. **Metrics first**: aggregate latency metrics (e.g., p99 latency
   dashboards) reveal *that* a latency spike occurred and roughly *when*
   it started — this is the cheap, always-on trend-detection layer that
   first surfaces the problem exists at all, typically via an alert
   (Section 6) tied to an SLO. **Traces next**: for requests occurring
   during the identified time window, distributed traces reveal *which
   specific service(s)*, among the dozen involved, are actually
   contributing the extra latency — visualized as a timeline of spans,
   showing precisely which hop in the call chain is slow. **Logs last**:
   once the specific problematic service (and roughly the specific
   requests/time window) is identified via tracing, that service's logs
   for that specific window provide the detailed *why* — an error
   message, a slow query being logged, an unusual input triggering
   pathological behavior. Using them in a different order would be
   inefficient because logs alone, searched across a dozen services with
   no tracing to narrow down *which* service to even look at, would
   require manually correlating timestamps and guessing at which service
   is responsible — traces exist specifically to eliminate that manual,
   inefficient correlation step by directly showing the call graph and
   per-hop timing.

4. A correlation/trace ID solves the problem of **reconstructing which
   log lines, across multiple independent services, all belong to one
   specific user request**, given that each service logs independently
   and has no inherent way to know it's handling "the same" request as
   some other service. Concrete scenario: a request passes through
   Service 1 → Service 2 → Service 3 → Service 4, and fails inside
   Service 3. Without a correlation ID, diagnosing this would require
   guessing which log lines in Service 3's (likely high-volume, shared
   across many concurrent requests) logs correspond to *this specific*
   failed request, and separately guessing which log lines in Services 1
   and 2 represent the earlier steps of that same request that led up to
   the failure — extremely difficult at any real production traffic
   volume, where many requests are being processed concurrently across
   all four services simultaneously. With a correlation ID generated at
   Service 1 and propagated through every subsequent call to Services 2,
   3, and 4 (with every service including it in every log line for this
   request), you can query "show me every log line, from every one of
   these four services, tagged with this specific correlation ID" and
   immediately get the complete, correctly-ordered picture of this one
   request's journey and exactly where/why it failed in Service 3.

5. The problem: an SLI measuring only **server-side processing success**
   completely ignores failure modes that occur **outside the server's own
   processing** but still constitute a genuinely bad experience for real
   users — the SLI can show 99.95% success (looking perfectly healthy)
   while masking real pain. Concrete scenario: a CDN (Module 08)
   experiences degraded performance, or a significant fraction of users
   are on poor network connections (Module 02) experiencing high latency
   or dropped connections before their request ever successfully reaches
   the server at all — from the server's own perspective, every request
   it *did* receive was processed successfully (hence a great SLI
   number), but a meaningful population of real users never got a
   successful response at all, or experienced significant additional
   delay the server-side metric has no visibility into whatsoever. The
   SLI should instead be chosen to reflect the actual **end-to-end user
   experience** as closely as possible (e.g., measured from the client
   side, or at minimum including network/CDN-layer signals), not just
   whichever layer of the system happens to be easiest to instrument from
   the server's own internal perspective.

6. An error budget is the **concrete, spendable allowance of failures**
   implied by an SLO — if the SLO is "99.9% success over 30 days," the
   error budget is literally the 0.1% of requests during that period that
   are allowed to fail without the SLO being violated. It functions as a
   decision-making tool, rather than just a reporting metric, because it
   converts the abstract, often subjectively-argued tension between
   "ship features faster" and "prioritize reliability" into an objective,
   pre-agreed numeric trigger: teams check the *current remaining error
   budget* before making a judgment call, rather than debating reliability
   vs. velocity from scratch each time. Concrete example of a decision it
   would drive: if a team has already consumed 95% of this month's error
   budget (due to a recent series of incidents) with two weeks still
   remaining in the measurement window, the pre-agreed error-budget policy
   might dictate that the team **halts risky feature deployments** and
   instead dedicates engineering time specifically to fixing the root
   causes behind the recent failures, resuming normal feature velocity
   only once the budget has recovered — a decision made objectively based
   on the numeric budget status, not a fresh, potentially contentious
   argument about whether "now" is a safe time to deploy something risky.

7. Alerting on "CPU usage > 80%" alerts on a **potential cause** that may
   or may not actually correspond to any real user-facing problem at
   all — a service running at 85% CPU under expected, provisioned peak
   load might be completely healthy and successfully serving every
   request within its SLO, making this alert a **false alarm** in terms
   of actual user impact, even though the underlying number crossed the
   configured threshold. Alerting on "success rate dropped below the SLO
   threshold" instead alerts directly on a **symptom that, by
   construction, always corresponds to genuinely degraded user
   experience** (since the SLI/SLO framework, Section 5, was specifically
   designed to reflect real user-facing quality) — every time this alert
   fires, something that actually matters to users has genuinely gone
   wrong. The specific downstream risk of the weaker, cause-based
   approach is **alert fatigue**: a flood of alerts that frequently don't
   correspond to real problems trains engineers to routinely ignore or
   quickly dismiss incoming alerts as noise, which is dangerous
   specifically because it means a rare, *genuinely* critical alert is
   now more likely to be overlooked or deprioritized amid a backdrop of
   habitually-ignored noise, rather than receiving the urgent attention
   it actually warrants.

</details>

---

## What's next

**Module 20 — Deployment & Infrastructure: Containers, K8s, Canary,
Multi-Region, DR** covers how systems are actually packaged, deployed,
and kept running across regions — including how deployment strategies
(canary releases, blue-green deployments) use exactly this module's
observability signals (SLIs, error rates) to safely detect and roll back
a bad release before it consumes too much of the error budget just
introduced.
