# Glossary

Terms are added here as they're introduced in modules. Each entry links back
to the module where it was first taught.

<!-- Format:
### Term
One-line definition. See [Module 00](modules/00-foundations.md).
-->

### Latency
Time for one request/operation to complete, start to finish; usually reported as p50/p95/p99. See [Module 00](modules/00-foundations.md).

### Throughput
Number of requests/operations a system handles per unit time. Often traded against latency via batching. See [Module 00](modules/00-foundations.md).

### Availability
The fraction of time a system successfully responds to requests — says nothing about whether the response is correct. See [Module 00](modules/00-foundations.md).

### Reliability
The system does the correct thing consistently, even under failure — distinct from availability. See [Module 00](modules/00-foundations.md).

### Durability
Once a write is acknowledged, it is not lost, even across crashes — distinct from availability (durable data can be briefly unreadable). See [Module 00](modules/00-foundations.md).

### Fault Tolerance
The system keeps working correctly when components fail, achieved via redundancy rather than failure prevention. See [Module 00](modules/00-foundations.md).

### Consistency
Overloaded term — means something different in ACID vs. CAP vs. everyday English; always state which sense you mean. See [Module 00](modules/00-foundations.md), refined in [Module 11](modules/11-cap-pacelc-consistency.md) and [Module 06](modules/06-transactions.md).

### Scalability (Vertical vs Horizontal)
Ability to handle growth by adding resources. Vertical = bigger machine (hard ceiling, SPOF). Horizontal = more machines (no ceiling, but introduces distributed coordination problems). See [Module 00](modules/00-foundations.md).

### SPOF (Single Point of Failure)
Any component whose failure takes down the whole system; a primary design goal is eliminating these via redundancy. See [Module 00](modules/00-foundations.md).

### Idempotency
An operation that can be applied multiple times without changing the result beyond the first application — critical for safe retries over unreliable networks. See [Module 00](modules/00-foundations.md).

### Stateless vs Stateful
A stateless service keeps no client-specific data between requests (easy to scale horizontally); a stateful service (e.g. a database) remembers data across requests. See [Module 00](modules/00-foundations.md).

### Cache Hit / Cache Miss
A cache hit means requested data was found in a faster memory tier (e.g. CPU cache); a miss means the CPU must fall through to a slower tier. Sequential access patterns are prefetch-friendly and hit-heavy; random access causes misses. See [Module 01](modules/01-inside-one-machine.md).

### Context Switch
The OS saving one process/thread's state and loading another's to share a CPU core; costs time directly and indirectly via cache pollution. A key reason thread-per-connection designs don't scale to huge concurrency. See [Module 01](modules/01-inside-one-machine.md).

### Virtual Memory / Paging / Swapping
Each process sees a private address space translated to physical RAM via pages; when RAM is full, the OS can swap pages to disk, causing severe (orders-of-magnitude) latency spikes. See [Module 01](modules/01-inside-one-machine.md).

### Sequential vs Random I/O
Reading/writing contiguous disk locations (sequential) is far faster than scattered locations (random) on both HDD and SSD (gap larger on HDD). Foundational to WAL, LSM-tree, and log-structured queue design. See [Module 01](modules/01-inside-one-machine.md), expanded in [Module 04](modules/04-storage-engines.md).

### fsync / Durability Mechanism
Forcing the OS to flush buffered writes to persistent storage before returning; the concrete mechanism behind "durable" claims. A write acknowledged before fsync (or replication) can be lost on crash. See [Module 01](modules/01-inside-one-machine.md).

### Blocking vs Non-blocking vs Async I/O
Blocking I/O suspends a thread until data is ready (thread-per-connection doesn't scale); async I/O (epoll/kqueue/IOCP) lets one thread manage many connections via OS-level multiplexing, notified only when a socket is ready. See [Module 01](modules/01-inside-one-machine.md).

### Race Condition
When correctness depends on unpredictable timing/interleaving of concurrent operations on non-atomic operations (e.g. `x += 1` is read-modify-write, not atomic). Same root cause as retry-unsafety of non-idempotent operations across a network. See [Module 01](modules/01-inside-one-machine.md).

### Concurrency vs Parallelism
Concurrency: structuring a program to make progress on multiple tasks over overlapping time, without requiring simultaneous execution (e.g. a single-core event loop). Parallelism: literally executing multiple tasks at the same physical instant, requiring multiple cores/machines. See [Module 01](modules/01-inside-one-machine.md).

### End-to-End Principle
Keep the network core (routers, IP) simple/dumb, push reliability and intelligence to the endpoints. Explains why IP is best-effort and TCP (not the network) provides reliability. See [Module 02](modules/02-networking.md).

### TCP vs UDP
TCP: reliable, ordered, connection-oriented, congestion-controlled byte stream (handshake + retransmission cost). UDP: fire-and-forget datagrams, no ordering/reliability guarantees, low overhead. Choose based on whether late-but-complete or timely-but-imperfect matters more. See [Module 02](modules/02-networking.md).

### DNS TTL
How long a DNS record is cached before resolvers re-fetch it; trades freshness for lookup cost/speed, same trade-off as application caching (Module 08). Explains delayed propagation after DNS changes. See [Module 02](modules/02-networking.md).

### TLS Handshake
Negotiates encryption and verifies server identity via certificates on top of TCP; uses asymmetric crypto briefly to bootstrap a cheap symmetric session key. Costs additional round trips (fewer in TLS 1.3, near-zero with 0-RTT resumption). See [Module 02](modules/02-networking.md).

### Head-of-Line Blocking
When one stalled/lost unit of data blocks delivery of later, already-available data behind it. Occurs per-connection in HTTP/1.1, per-TCP-connection in HTTP/2 (despite app-level multiplexing), and is eliminated per-stream in HTTP/3 (QUIC/UDP). See [Module 02](modules/02-networking.md).

### HTTP/1.1 vs HTTP/2 vs HTTP/3
1.1: one in-flight request per connection. 2: multiplexed streams over one TCP connection (still TCP-level head-of-line blocking). 3: built on QUIC/UDP, per-stream reliability, integrated TLS 1.3, survives client IP changes. See [Module 02](modules/02-networking.md).

### Idempotency Key
A client-generated unique ID attached to a non-idempotent request (e.g. `POST`) so the server can recognize and dedupe retries, converting an unsafe-to-retry operation into one safe to retry. See [Module 03](modules/03-api-design.md).

### Cursor-Based Pagination
Paginating by anchoring to a stable data reference (e.g. last-seen ID/timestamp) rather than numeric offset; stays correct under concurrent writes and stays fast at depth, unlike offset/limit pagination. See [Module 03](modules/03-api-design.md).

### gRPC
RPC framework over HTTP/2 using protobuf (compact binary, schema'd) with native streaming modes; favored for internal service-to-service traffic over REST/JSON's broader compatibility and debuggability. See [Module 03](modules/03-api-design.md).

### N+1 Query Problem
Needing one call plus one additional call per item in a result set (e.g. fetching each post's author separately). Occurs in naive REST/ORM code and reappears inside GraphQL resolvers; standard fix is batching via a dataloader pattern. See [Module 03](modules/03-api-design.md).

### Polling vs Long Polling vs SSE vs WebSockets
Increasingly capable/costly real-time techniques: short polling (wasteful repeated asks), long polling (server holds request open), SSE (one-directional server→client stream over HTTP), WebSockets (full bidirectional persistent channel). Pick the cheapest one matching the actual directionality need. See [Module 03](modules/03-api-design.md).

### Batching vs Concurrency (Fan-out)
Batching reduces the number of round trips for many similar operations (trades latency for throughput). Concurrency/fan-out doesn't reduce call count but runs independent calls in parallel, cutting wall-clock time to ~the slowest call instead of the sum. Often needed together. See [Module 03](modules/03-api-design.md).

### API Gateway vs Load Balancer
A gateway routes by request meaning across different services and handles cross-cutting concerns (auth, rate limiting); a load balancer distributes traffic across interchangeable instances of one service. Commonly deployed together. See [Module 03](modules/03-api-design.md).

### B-Tree
Balanced, page-sized-node tree with high fanout; ~3-4 disk reads to look up any row even at huge scale. Reads are fast; writes update pages in place (random writes). Powers PostgreSQL, MySQL/InnoDB, SQLite. See [Module 04](modules/04-storage-engines.md).

### LSM-Tree (Log-Structured Merge-Tree)
Writes go to an in-memory memtable + WAL, flushed to disk as immutable sorted SSTables via sequential writes; reads may check multiple SSTables. Write-optimized; powers Cassandra, RocksDB, LevelDB, HBase. See [Module 04](modules/04-storage-engines.md).

### Write-Ahead Log (WAL)
Append intended changes to a sequential log before modifying data in place; enables crash recovery and makes durability cheap (sequential write) even when the protected update is a random write. See [Module 04](modules/04-storage-engines.md).

### Bloom Filter
Compact, probabilistic structure that definitively says "key not present" (no false negatives, some false positives), letting LSM-tree reads skip SSTables that can't contain a key without touching disk. See [Module 04](modules/04-storage-engines.md).

### Compaction
Background process merging multiple SSTables into fewer, larger ones, discarding stale/overwritten entries; tunes the read/write/space amplification trade-off in LSM-tree systems. See [Module 04](modules/04-storage-engines.md).

### Erasure Coding
Splits data into k fragments + m parity fragments, reconstructable from any k of k+m; much lower storage overhead than full replication (e.g. ~1.4x vs 3x+) at the cost of read/reconstruction latency and CPU. Favored for cold/large-volume data (object stores, archival). See [Module 04](modules/04-storage-engines.md).

### Primary Key / Clustered Index
The column(s) uniquely identifying a row; most relational engines physically organize the table's B-tree around it. Prefer immutable generated IDs over mutable business fields, since changing the PK can mean relocating the row and updating every foreign key. See [Module 05](modules/05-relational-databases.md).

### Normalization (1NF/2NF/3NF) / Update Anomaly
Structuring tables so each fact is stored once, avoiding update anomalies (a duplicated fact going stale in some rows but not others). 3NF is the practical working target; normalize first, denormalize deliberately. See [Module 05](modules/05-relational-databases.md).

### Join Strategies (Nested Loop / Hash / Merge)
How a query planner physically combines rows from two tables. An indexed join column enables fast strategies (indexed nested loop, merge join); an unindexed one degrades toward near-full-table-scan cost. Check `EXPLAIN` before assuming a join is slow. See [Module 05](modules/05-relational-databases.md).

### Denormalization
Deliberate redundancy to avoid read-time joins, paid for with write-side sync complexity and reintroduced update-anomaly risk. Sync mechanisms: dual writes (risky), triggers, materialized views, async CDC. A targeted optimization for a measured hot read path, not a default. See [Module 05](modules/05-relational-databases.md).

### Training/Serving Skew
When a model's training-time feature pipeline and its real-time serving-time feature pipeline drift out of sync, so the model sees inference data that doesn't match what it learned from — the ML-specific consequence of denormalized-copy drift, silently degrading accuracy rather than raising an error. See [Module 05](modules/05-relational-databases.md), expanded in Module 24.

### ACID
Atomicity (all-or-nothing via WAL/undo logs), Consistency (constraints respected — the ACID-specific sense, distinct from CAP's or the everyday sense), Isolation (concurrent transactions act as if serial — a configurable spectrum), Durability (commit survives crash via fsync'd WAL). See [Module 06](modules/06-transactions.md).

### Isolation Levels (Read Uncommitted/Committed, Repeatable Read, Serializable)
A spectrum of how much concurrent-transaction interleaving is allowed, each level defined by which anomalies it still permits. Weakest to strongest: Read Uncommitted, Read Committed (common default, no dirty reads), Repeatable Read (MySQL default, no non-repeatable reads), Serializable (acts fully serial). See [Module 06](modules/06-transactions.md).

### Lost Update / Write Skew
Lost update: two transactions read-modify-write the same value, one overwrites the other's result — the database-layer version of Module 01's race condition. Write skew: each transaction's individual write is valid on its own, but the combination violates a cross-row invariant neither could see the other breaking. See [Module 06](modules/06-transactions.md).

### MVCC (Multi-Version Concurrency Control)
Keeps multiple versions of each row; each transaction reads from a consistent snapshot so readers never block writers and vice versa. Explains the Read Committed (fresh snapshot per statement) vs Repeatable Read (one snapshot per transaction) distinction. See [Module 06](modules/06-transactions.md).

### Pessimistic vs Optimistic Locking
Pessimistic: lock a row before touching it, others wait (safe, less concurrent, deadlock risk) — best under frequent contention. Optimistic: check a version at write time, reject and retry on conflict (no blocking) — best when conflicts are rare; wasteful under high contention. See [Module 06](modules/06-transactions.md).

### Key-Value Store
Exact-key lookups only (`get`/`put`), value treated as an opaque blob with no secondary query support. Best for caching, sessions, simple lookups (Redis, DynamoDB, etcd). See [Module 07](modules/07-nosql-landscape.md).

### Document Store (Embed vs Reference)
Stores semi-structured, field-queryable documents (MongoDB, Couchbase). Embed vs reference mirrors normalize/denormalize: embed when nested data is always read/written with its parent and not shared; reference when it's large, independently updated, or reused across parents. See [Module 07](modules/07-nosql-landscape.md).

### Wide-Column Store / Query-First Modeling
LSM-tree-based (Cassandra, HBase, Bigtable); schema is designed around specific queries via partition key + clustering columns, often creating multiple denormalized tables per query pattern rather than one normalized table plus joins. See [Module 07](modules/07-nosql-landscape.md).

### Graph Database / Index-Free Adjacency
Nodes store direct pointers to neighbors, so traversal is pointer-following rather than a join per hop — built for deep/unknown-depth relationship traversal (Neo4j, Neptune), not just "data has relationships." See [Module 07](modules/07-nosql-landscape.md).

### Time-Series Database
Optimized for high-volume timestamped writes and time-range aggregation reads via time-based partitioning, downsampling/rollups, and delta-encoded compression (InfluxDB, TimescaleDB, Prometheus). See [Module 07](modules/07-nosql-landscape.md).

### Vector Database / ANN Search
Stores embeddings and supports approximate nearest-neighbor search via specialized indexes (HNSW/IVF, Module 26) since brute-force O(n) search doesn't scale; the storage layer under RAG systems (Pinecone, Weaviate, Milvus, pgvector). See [Module 07](modules/07-nosql-landscape.md).

### Cache-Aside / Write-Through / Write-Behind / Refresh-Ahead
Cache-aside: app reads cache, falls back to DB on miss and populates cache (common default, staleness window). Write-through: writes hit cache+DB synchronously (always fresh, slower writes). Write-behind: writes hit cache first, DB async later (fast, durability risk). Refresh-ahead: proactively refresh hot keys before expiry. See [Module 08](modules/08-caching.md).

### Eviction Policy (LRU/LFU/FIFO) vs TTL
Eviction policy decides what to remove when a full cache needs space (LRU=recency, LFU=frequency, FIFO=insertion order); TTL bounds staleness independently. Used together — an unexpired item can still be evicted for capacity. See [Module 08](modules/08-caching.md).

### Cache Stampede (Thundering Herd)
Many concurrent requests miss the same expired/hot key simultaneously and all hit the database at once. Mitigated by request coalescing/single-flight (only one request recomputes, others wait and share), locking, probabilistic early expiration, or stale-while-revalidate. See [Module 08](modules/08-caching.md).

### Cache Invalidation
Keeping a cache in sync with its source of truth: TTL (simplest, bounded staleness), explicit invalidation on write (precise, easy to miss a path), event-driven via CDC (decoupled, adds delay). Centralizing cache-key construction avoids silent key-mismatch bugs across services. See [Module 08](modules/08-caching.md).

### Single-Leader / Multi-Leader / Leaderless Replication
Single-leader: all writes to one node, followers replay a streamed log (WAL shipping); simplest, no conflicts. Multi-leader: several write-accepting nodes (e.g. one per region) enable local writes but require conflict resolution (LWW, app merge, CRDTs). Leaderless: writes/reads go directly to multiple replicas, reconciled via quorums. See [Module 09](modules/09-replication.md).

### Replication Lag Anomalies
Effects of asynchronous replication: read-your-writes (can't see your own recent write on a lagging replica), monotonic reads (a later read shows older data than an earlier one from a different replica), consistent prefix (causally-ordered writes appear out of order). Each has a specific routing-based mitigation. See [Module 09](modules/09-replication.md).

### Quorum (W + R > N)
With N total replicas, W writes must ack a write and R replicas must be queried for a read; if W+R > N, the read and write sets are guaranteed to overlap (pigeonhole), so a read always sees the latest acknowledged write among contacted replicas. W/R/N are tunable per-operation to trade consistency vs availability vs latency. See [Module 09](modules/09-replication.md).

### Read Repair / Hinted Handoff
Read repair: a quorum read that finds stale replicas opportunistically writes the current version back to them, healing inconsistency as a byproduct of normal reads. Hinted handoff: a write meant for an unreachable replica is temporarily held elsewhere and delivered once that replica recovers. See [Module 09](modules/09-replication.md).

### Partitioning / Sharding
Splitting different subsets of data across machines (orthogonal to replication, which copies the same data) so storage and write throughput scale roughly linearly with node count. Usually combined with replication: each shard is itself replicated. See [Module 10](modules/10-partitioning-sharding.md).

### Range vs Hash Partitioning
Range: contiguous key ranges per partition, enables efficient range queries but risks hotspots under skewed/sequential keys (e.g. timestamps). Hash: `hash(key)` spreads keys near-uniformly, avoiding hotspots but destroying efficient range queries (scatter-gather instead). See [Module 10](modules/10-partitioning-sharding.md).

### Consistent Hashing / Virtual Nodes
Maps keys and nodes onto the same hash ring; adding/removing a node only moves the keys in its immediate ring neighborhood, not the whole dataset. Virtual nodes give each physical node many ring positions to smooth uneven spacing and rebalancing load. See [Module 10](modules/10-partitioning-sharding.md).

### Hot Key / Key Salting
A small number of keys receiving disproportionate traffic overwhelms their one partition despite spare cluster capacity (the partitioning-layer analog of a cache stampede). Key salting appends a random suffix to spread a hot key's writes across sub-keys/partitions, at the cost of needing to aggregate sub-keys on read. See [Module 10](modules/10-partitioning-sharding.md).

### Local vs Global Secondary Index (under partitioning)
Local/document-partitioned: index co-located per partition, fast writes but reads require scatter-gather across every partition. Global/term-partitioned: index partitioned by indexed value, fast targeted reads but writes may cross partitions, often async. See [Module 10](modules/10-partitioning-sharding.md).

### CAP Theorem
During a network partition, a system must choose Consistency (linearizability) or Availability — not both; partition tolerance itself isn't optional for a real distributed system. CAP says nothing about behavior when there's no partition. See [Module 11](modules/11-cap-pacelc-consistency.md).

### PACELC
Extends CAP: if Partitioned, choose Availability or Consistency (that's CAP); Else (normal operation), choose Latency or Consistency. Captures the trade-off that exists even with a healthy network — e.g. quorum W/R tuning is a PACELC knob, not a CAP knob. See [Module 11](modules/11-cap-pacelc-consistency.md).

### Consistency Model Spectrum
Strongest to weakest: Linearizable (single global real-time order) → Sequential (single order respecting per-client program order) → Causal (only causally-related ops ordered; prevents consistent-prefix violations) → Read-your-writes/Monotonic reads (session guarantees) → Eventual (no ordering guarantee, weakest/cheapest). See [Module 11](modules/11-cap-pacelc-consistency.md).

### Consensus / Raft / FLP Impossibility
Getting nodes to agree on a value (agreement, validity, termination) despite failures and network unreliability. FLP: no algorithm guarantees bounded-time consensus if even one node might fail on an async network — real systems use timeouts as a practical workaround. Raft: leader election (majority vote, randomized timeouts) + log replication (entry committed once on a majority). See [Module 12](modules/12-consensus-coordination-time.md).

### 2f+1 Quorum Sizing
A cluster of 2f+1 nodes tolerates f failures while still reaching a majority; why consensus clusters use odd sizes (3, 5, 7) — even sizes (4, 6) add cost without added fault tolerance. Majority-based election is why at most one leader can exist per term even during a partition. See [Module 12](modules/12-consensus-coordination-time.md).

### Fencing Token
A monotonically increasing token issued with each distributed lock grant; the protected resource itself rejects any operation with a stale (lower) token. Fixes the "pause of death" scenario where a lock holder wrongly believes it still holds an expired lock. See [Module 12](modules/12-consensus-coordination-time.md).

### Phi Accrual Failure Detector / Gossip Protocol
Phi-accrual: computes a continuous suspicion score from historical heartbeat inter-arrival distribution instead of a single fixed timeout, avoiding the false-positive/slow-detection trade-off of hard cutoffs. Gossip: nodes exchange failure-detection state with random peers, propagating epidemically instead of all-to-all (O(n²)) heartbeating. See [Module 12](modules/12-consensus-coordination-time.md).

### Lamport Clock / Vector Clock
Logical clocks that order events by causality instead of untrustworthy wall-clock time. Lamport: a single counter giving a causally-consistent partial order (happened-before implies smaller timestamp, not the reverse). Vector clock: one counter per node, can definitively detect before/after/concurrent — the principled alternative to LWW's timestamp guessing. See [Module 12](modules/12-consensus-coordination-time.md).

### Two-Phase Commit (2PC)
Coordinator asks all participants to prepare (phase 1), then commits or aborts everyone together (phase 2); achieves strict cross-system atomicity but is blocking — a coordinator crash after prepare leaves participants holding locks indefinitely. An extreme CP/PC choice, largely avoided at scale. See [Module 13](modules/13-distributed-transactions.md).

### Saga (Orchestration vs Choreography) / Compensating Transaction
A sequence of independent local transactions, each with a compensating transaction to run if a later step fails; gives up strict isolation (the partially-undone intermediate state is genuinely visible) to avoid 2PC's blocking cost. Orchestration: central coordinator directs steps. Choreography: services react to events with no central coordinator. See [Module 13](modules/13-distributed-transactions.md).

### Dual Write Problem / Outbox Pattern
Dual write: atomically updating a database and publishing an event to a separate system (e.g. a message broker) can fail partway, silently losing or falsely publishing events. Outbox pattern: write the event as a row in the same local DB transaction as the real change, then asynchronously/idempotently publish it via a background process (often CDC-based). See [Module 13](modules/13-distributed-transactions.md).

### At-Least-Once Delivery
The practical default for message brokers and retried calls — true exactly-once delivery is prohibitively expensive. "Exactly-once" behavior is usually achieved by combining at-least-once delivery with idempotent processing on the receiving end, not by preventing duplicates at the transport layer. See [Module 13](modules/13-distributed-transactions.md).

### Forward Proxy vs Reverse Proxy
Forward proxy acts on behalf of the client (hidden from the destination server). Reverse proxy acts on behalf of the server (hidden from the client) — a load balancer is always a reverse proxy. See [Module 14](modules/14-load-balancing-service-discovery.md).

### L4 vs L7 Load Balancing
L4 (transport): routes on IP/port only, fast, protocol-agnostic, no content-based routing possible. L7 (application): parses HTTP/gRPC content (path, headers, cookies), enables content-based routing and sticky sessions, more processing overhead. See [Module 14](modules/14-load-balancing-service-discovery.md).

### Load Balancing Algorithms
Round robin (simple, assumes uniform request cost), weighted round robin (accounts for heterogeneous backend capacity), least connections (adapts to variable request cost), IP hash/consistent hashing (Module 10 applied here), least response time (most adaptive). See [Module 14](modules/14-load-balancing-service-discovery.md).

### Active vs Passive Health Checks
Active: periodic probes to a health endpoint (inherits Module 12's false-positive/slow-detection trade-off). Passive: inferred from real traffic outcomes, no probe overhead but slower to catch untested-path failures. A health check must verify real serviceability (dependencies reachable), not just process liveness. See [Module 14](modules/14-load-balancing-service-discovery.md).

### Sticky Sessions (Session Affinity)
Pinning a client to the same backend instance (via cookie or IP hash) when that backend holds client-specific state (e.g. a WebSocket). A real operational cost — complicates rolling deployments, load rebalancing, and scaling; prefer externalizing state (Redis) to keep backends stateless where feasible. See [Module 14](modules/14-load-balancing-service-discovery.md).

### Service Discovery (Client-Side vs Server-Side)
Client-side: client queries the registry and load-balances itself, connecting directly (no extra hop, duplicated logic per client). Server-side: client hits a load balancer that queries the registry (simple clients, extra hop/potential SPOF). Registries are commonly backed by Module 12's coordination services. See [Module 14](modules/14-load-balancing-service-discovery.md).

### Message Queue vs Pub-Sub vs Event Log
Queue (RabbitMQ/SQS): point-to-point, one message → one consumer, removed once acknowledged (competing consumers for load distribution). Pub-sub: one message → every subscriber gets an independent copy. Event log (Kafka): durable, ordered, retained regardless of consumption; each consumer/group tracks its own offset, enabling replay. See [Module 15](modules/15-messaging-streaming.md).

### Kafka Partitioning & Ordering
A topic splits into partitions (Module 10's partitioning applied here), each an independently ordered, replicated (Module 09) log; ordering is guaranteed only within a partition, so ordering-sensitive keys must hash consistently to the same partition. See [Module 15](modules/15-messaging-streaming.md).

### Delivery Semantics (At-Most-Once / At-Least-Once / Exactly-Once)
At-most-once: can silently lose, never duplicates. At-least-once: the practical default, requires idempotent consumers. Exactly-once: very hard in general; Kafka's EOS covers Kafka-internal processing only — any external side effect (e.g. calling a payment API) still needs its own idempotency handling. See [Module 15](modules/15-messaging-streaming.md).

### Consumer Lag / Backpressure
The gap between the latest produced and latest processed message; unbounded growth means consumers can't keep pace with producers — fixed by more consumer capacity (up to partition count) or throttling production, depending on the actual bottleneck. Directly analogous to feature-pipeline staleness risk in ML systems. See [Module 15](modules/15-messaging-streaming.md).

### MapReduce / Spark
MapReduce: map (parallel) → shuffle (expensive) → reduce (aggregate per key); fault tolerance via re-running deterministic/idempotent tasks; data locality moves compute to data. Spark: keeps intermediate data in memory across pipeline stages instead of writing to disk per stage, tracks lineage for recompute-based fault tolerance — much faster for multi-stage/iterative pipelines. See [Module 16](modules/16-batch-stream-processing.md).

### Event Time vs Processing Time / Watermark
Event time: when something actually happened. Processing time: when the system saw it — windowing by processing time silently misattributes late/buffered/out-of-order events. A watermark is a tunable estimate of "no more late events are coming" for a window, trading completeness against latency (can never be certain, an FLP-flavored limit). See [Module 16](modules/16-batch-stream-processing.md).

### Lambda vs Kappa Architecture
Lambda: separate batch + stream pipelines merged at query time (accurate, but dual-codebase maintenance cost). Kappa: everything as a stream, reprocessing via full event-log replay — simpler, but depends on the log being durable/replayable enough to substitute for batch. See [Module 16](modules/16-batch-stream-processing.md).

### Change Data Capture (CDC) — Log-Based
Captures DB changes as an event stream. Log-based CDC (e.g. Debezium) reads the database's own WAL directly rather than relying on application code to publish events — zero app changes, structurally can't miss a write, unlike the dual-write-prone "publish on write" approach. Powers cache invalidation, the Outbox pattern, search index sync, stream ingestion. See [Module 16](modules/16-batch-stream-processing.md).

### Event Sourcing (vs CDC) / CQRS
Event Sourcing: the event sequence itself is the source of truth; current state is a derived, replayable view (genuinely different from CDC, where the current-state table remains authoritative and CDC is just a derived export). Often paired with CQRS: writes go through the event log, reads are served from a separately maintained materialized projection. See [Module 16](modules/16-batch-stream-processing.md).

### Rate Limiting Algorithms (Token Bucket, Leaky Bucket, Sliding/Fixed Window)
Fixed Window: simple, but boundary burst can allow up to 2x limit. Sliding Window Log: perfectly accurate, memory scales with request volume (impractical at scale). Sliding Window Counter: practical compromise, most common in production. Token Bucket: allows controlled bursts up to bucket capacity, then caps sustained rate. Leaky Bucket: smooths to a perfectly constant output rate, delays bursts. See [Module 17](modules/17-rate-limiting-admission-control.md).

### Distributed Rate Limiting
Multiple rate-limiter instances tracking counts only locally can let a client exceed the intended global limit by spreading requests across instances. Fixed via shared state (Redis — adds per-request latency/dependency) or approximate gossip-based counting (PACELC latency-vs-consistency trade-off applied to rate-limit accuracy). See [Module 17](modules/17-rate-limiting-admission-control.md).

### Rate Limit vs Quota
Rate limit: short-term burst control (requests/second or /minute). Quota: longer-term cumulative usage cap (requests/day or /month), often tied to billing. A client can stay under a rate limit while still massively exceeding a quota — commonly enforced together. See [Module 17](modules/17-rate-limiting-admission-control.md).

### Admission Control (Load Shedding, Priority-Based Admission)
Generalizes rate limiting: deciding whether to accept work based on current system health, not just per-client counters. Load shedding rejects some requests under overload to protect overall health; priority-based admission favors high-value traffic when not everything can be served; adaptive concurrency limits tune accepted load from real-time latency/error signals. See [Module 17](modules/17-rate-limiting-admission-control.md).

### Timeout Budget
Every network call needs a timeout, or a hung dependency causes callers to wait indefinitely, exhausting their own thread/connection resources and becoming unresponsive themselves. Timeout budgets should shrink going deeper into a call chain, not grow, to avoid wasted work when an upstream caller gives up before a downstream call completes. See [Module 18](modules/18-resiliency.md).

### Exponential Backoff / Jitter / Retry Budget
Backoff: each retry waits longer than the last, giving a struggling dependency room to recover. Jitter: randomizes retry delay to avoid synchronized retry storms (the cache-stampede problem, replayed). Retry budget: caps total retries so a struggling dependency isn't kept overwhelmed indefinitely. Retries are only safe for idempotent operations. See [Module 18](modules/18-resiliency.md).

### Circuit Breaker
Tracks a dependency's failure rate and "fails fast" once it's persistently failing, instead of every caller waiting out a timeout. States: Closed (normal) → Open (fail immediately) → Half-open (test a few calls, then close or reopen). See [Module 18](modules/18-resiliency.md).

### Bulkhead
Isolates resource pools (e.g. thread pools) per dependency, so one dependency's resource exhaustion can't starve calls to other, healthy dependencies sharing the same caller. Distinct from a circuit breaker: bulkheads limit blast radius, circuit breakers decide whether to keep calling a troubled dependency at all. See [Module 18](modules/18-resiliency.md).

### Graceful Degradation / Cascading Failure
Graceful degradation: serving a reduced-but-useful response (cached fallback data, disabled non-critical features, partial results) instead of failing outright. Cascading failure: one slow dependency causes callers to hang, exhausting their own resources and becoming unresponsive to their own callers, propagating outward — the failure mode all of this module's patterns defend against. See [Module 18](modules/18-resiliency.md).

### Metrics vs Logs vs Traces
Metrics: aggregate numeric measurements (how much/how often — cheap, good for dashboards/alerting/trends). Logs: discrete timestamped event records (what exactly happened, for one instance). Traces: a request's path across services as spans (where in a multi-service chain time/failure occurred). Standard debugging sequence: metrics detect → traces localize → logs explain. See [Module 19](modules/19-observability.md).

### Percentile vs Average (Tail Latency)
Percentiles (p50/p95/p99) reveal how the slowest X% of requests actually perform; an average can look healthy while a meaningful minority have a bad experience. Never average percentiles across instances — recompute from combined raw distributions/histograms. See [Module 19](modules/19-observability.md).

### Correlation ID / Trace Context Propagation
A shared identifier generated at a request's entry point and passed to every downstream service call (and included in every log line), letting you reconstruct one request's full journey across independently-logging services. Formalized in distributed tracing as trace ID + span ID + parent span ID. See [Module 19](modules/19-observability.md).

### SLI / SLO / SLA / Error Budget
SLI: the specific metric measured, reflecting real user experience. SLO: an internal target for that SLI. SLA: a looser, external/contractual commitment giving margin before customer-facing breach. Error budget: the allowed failure rate an SLO implies, turned into a concrete decision rule — healthy budget enables faster shipping, exhausted budget triggers a halt on risky changes to prioritize reliability. See [Module 19](modules/19-observability.md).

### Alert on Symptoms, Not Causes
Alerting directly on SLI/SLO violations (a real user-facing symptom) rather than every possible underlying cause (e.g. CPU > 80%, which may not reflect any actual problem) avoids alert fatigue — a flood of low-signal alerts that trains engineers to ignore alerts generally, making a genuinely critical one more likely to be missed. See [Module 19](modules/19-observability.md).

### Container vs VM
A container shares the host OS kernel (namespace/cgroup isolation), starting in milliseconds; a VM virtualizes hardware and boots a full separate kernel, taking much longer. Container images eliminate environment drift. Fast container startup is what makes canary deployments and autoscaling practical. See [Module 20](modules/20-deployment-infrastructure.md).

### Kubernetes (Pod, Deployment, Service, Liveness/Readiness)
Pod: smallest deployable unit. Deployment: desired state Kubernetes continuously reconciles (self-healing). Service: stable network identity for churning pods (built-in service discovery). Liveness probe: is the process alive (restart if not)? Readiness probe: is it ready for traffic right now (withhold traffic without restarting if not)? See [Module 20](modules/20-deployment-infrastructure.md).

### Rolling / Blue-Green / Canary Deployment
Rolling: gradual instance replacement, but old/new versions coexist and serve traffic simultaneously (requires backward-compatible changes, Module 03). Blue-Green: two full environments, atomic traffic switch, no mixed-version risk, 2x infra cost during transition. Canary: small % of real traffic to the new version, compared against Module 19's SLIs before full rollout — caps blast radius to that traffic percentage. See [Module 20](modules/20-deployment-infrastructure.md).

### Active-Active vs Active-Passive (Multi-Region)
The same single-leader-vs-multi-leader trade-off (Module 09) applied at region scale. Active-passive: one region live, others standby (simpler, idle capacity, failover risk). Active-active: multiple regions live simultaneously (no idle capacity, lower latency, but inherits multi-leader write-conflict resolution). See [Module 20](modules/20-deployment-infrastructure.md).

### RTO / RPO
RTO (Recovery Time Objective): how long the system may stay down after a disaster. RPO (Recovery Point Objective): how much recent data may be lost. Low RPO requires synchronous cross-region replication (costly, adds latency to every write); a looser RPO allows cheaper async replication or periodic backups. See [Module 20](modules/20-deployment-infrastructure.md).

### Authentication vs Authorization (401 vs 403)
Authentication (AuthN): verifying who is making a request — failure is `401 Unauthorized` (really "unauthenticated"). Authorization (AuthZ): whether that identity may perform this action on this specific resource — failure is `403 Forbidden`. Authorization is checked per action and per resource, not once at login. See [Module 21](modules/21-security.md).

### IDOR (Insecure Direct Object Reference)
An endpoint that authenticates the caller but never checks they own or may access the specific resource requested (e.g. any logged-in user can read `/invoices/1043`). Fixed by a per-resource permission check, not by obscuring IDs. See [Module 21](modules/21-security.md).

### Zero Trust / mTLS
Zero trust: treat the internal network as hostile, so every service authenticates every caller and authorizes independently, rather than trusting anything inside a perimeter. mTLS (mutual TLS): both sides of a TLS connection present certificates, giving cryptographic service-to-service identity. See [Module 21](modules/21-security.md).

### Session vs JWT
Server-side session: a random ID mapped to state in a store — instant revocation, but a lookup per request. JWT: signed (not encrypted) claims verified locally with no lookup, but not revocable before expiry. Usual compromise: short-lived access tokens plus revocable refresh tokens; token lifetime trades the stolen-token window against refresh load. See [Module 21](modules/21-security.md).

### OAuth 2.0 / OIDC
OAuth 2.0: a delegation protocol granting an app scoped, revocable access to a user's resources without sharing their password (authorization code flow + PKCE for user apps; client credentials for service-to-service). It is authorization, not authentication. OIDC adds authentication via a signed ID token (with `iss`/`aud`/`sub`) that tells the client who logged in. See [Module 21](modules/21-security.md).

### Encoding vs Encryption vs Hashing vs Tokenization
Encoding (Base64): reversible by anyone, not security. Encryption: reversible with the key. Hashing: one-way fingerprint (HMAC adds a secret key so only key holders can produce it). Tokenization: replaces a value with a random surrogate mappable back only via a protected vault, shrinking compliance scope. See [Module 21](modules/21-security.md).

### Envelope Encryption / KMS
Data is encrypted locally with a data encryption key (DEK); the DEK is encrypted by a key-encryption key (KEK) that never leaves the KMS. One KMS call per key rather than per byte, cheap rotation, and per-tenant keys enable crypto-shredding (delete the key to make data unreadable). See [Module 21](modules/21-security.md).

### Password Hashing (Salt, Argon2/bcrypt)
Passwords are stored with a unique per-user salt and a deliberately slow, tunable, memory-hard hash (Argon2, scrypt, bcrypt) — never plaintext, encryption, or a fast hash like SHA-256. Salts defeat precomputed tables and cross-user batching; the slow hash makes brute force ~10^7x more expensive. See [Module 21](modules/21-security.md).

### Multi-Tenancy (Silo / Bridge / Pool, Noisy Neighbor)
Silo: dedicated database per tenant (strongest isolation, highest cost). Bridge: schema per tenant. Pool: shared tables keyed by `tenant_id` (cheapest, isolation enforced in software — take the tenant from the verified token, use row-level security). Noisy neighbor: one tenant's load degrading others, contained with per-tenant quotas and queues. See [Module 21](modules/21-security.md).

### Monolith / Modular Monolith
Monolith: a system built and deployed as one unit — in-memory calls, real ACID transactions, simple debugging; its problems are deployment, scaling, and failure coupling as teams grow, not raw traffic. Modular monolith: one deployment with enforced internal module boundaries and per-module data ownership, making later service extraction cheap. See [Module 22](modules/22-monoliths-microservices-ddd-mesh.md).

### Microservices / Distributed Monolith
Microservices: independently deployable services that each own their data and talk only over the network — buying independent deployment, scaling, and fault isolation at the cost of latency, partial failure, and distributed data. Availability compounds across synchronous calls (10 serial services at 99.9% ≈ 99.0%). Distributed monolith: services split physically but still coupled (shared database, lockstep deploys) — all the costs, none of the benefits. See [Module 22](modules/22-monoliths-microservices-ddd-mesh.md).

### Conway's Law
Systems tend to mirror the communication structure of the organization that builds them; service boundaries work best when aligned with team boundaries. See [Module 22](modules/22-monoliths-microservices-ddd-mesh.md).

### Bounded Context / Ubiquitous Language
DDD concepts. Ubiquitous language: one precise shared vocabulary between engineers and domain experts within an area. Bounded context: the boundary within which one model and its language stay consistent — the same word ("Product", "Customer") means different things in different contexts. Bounded contexts are the natural candidates for service boundaries. See [Module 22](modules/22-monoliths-microservices-ddd-mesh.md).

### Aggregate / Domain Event
Aggregate: a cluster of objects changed together through one root, forming the transactional consistency boundary — one transaction modifies one aggregate. Rules spanning aggregates are kept eventually consistent through domain events (e.g. "OrderPlaced") that other aggregates react to. See [Module 22](modules/22-monoliths-microservices-ddd-mesh.md).

### Anti-Corruption Layer
A translation layer at a context boundary that converts a foreign model (legacy system, third-party API, another team's model) into your own, so its quirks and changes don't leak into your code. See [Module 22](modules/22-monoliths-microservices-ddd-mesh.md).

### Database per Service / CQRS
Database per service: no service reads or writes another's database directly — only via its API or events. Cross-service queries then use API composition (call and join at request time) or CQRS (Command Query Responsibility Segregation): a separate read model kept up to date from events — fast and independent at read time, but eventually consistent. See [Module 22](modules/22-monoliths-microservices-ddd-mesh.md).

### Strangler Fig Pattern
Migrating a monolith incrementally: put a routing layer in front, rebuild one capability at a time as a service, shift its traffic gradually, and repeat until the monolith can be retired. Data migration (kept in sync via CDC or outbox) is the hard part. See [Module 22](modules/22-monoliths-microservices-ddd-mesh.md).

### North–South vs East–West Traffic / BFF
North–south: traffic entering and leaving the system (managed by the API gateway). East–west: traffic between services inside it (managed by a service mesh). Backend for frontend (BFF): a separate thin gateway per client type (mobile, web, partner) so each can shape responses without coordinating with the others. See [Module 22](modules/22-monoliths-microservices-ddd-mesh.md).

### Service Mesh (Sidecar, Data Plane, Control Plane)
Infrastructure that moves service-to-service networking out of application code: a proxy next to each instance (data plane, often a sidecar) handles discovery, mTLS, retries, timeouts, and telemetry; a control plane distributes policy and certificates. Costs two extra proxy hops per call, per-pod resources, and operational complexity. Configure retries at one layer only — 3 layers × 3 attempts = 27× load. See [Module 22](modules/22-monoliths-microservices-ddd-mesh.md).
