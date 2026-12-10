# System Design Guide

At SDE-2 / Senior level, expect **one 45–60 minute HLD round** and often **one LLD / machine-coding round**. Your advantage: you've actually run caching, CDN, rate limiting, and migrations in production. **Bring real numbers from your work** into every answer.

## Framework (use it every time)

1. **Requirements (5 min):** functional requirements (what the system does), non-functional ones (latency, availability, consistency, scale), and what's out of scope.
2. **Estimates (3 min):** users, QPS (read and write), storage per year, bandwidth.
3. **API (5 min):** REST endpoints or events, with request and response shapes.
4. **Data model (5 min):** entities, keys, SQL vs NoSQL, indexes.
5. **High-level design (10 min):** client, CDN, load balancer, services, cache, DB, queue.
6. **Deep dive (15 min):** the 1–2 hardest parts, such as hot keys, consistency, or fan-out.
7. **Bottlenecks & trade-offs (5 min):** failure modes, monitoring, cost.

## Numbers to remember

| Item | Value |
|---|---|
| Seconds per day | about 86,400 (use 10^5) |
| 1M requests/day | about 12 QPS average, about 50 QPS at peak |
| Redis GET | about 0.1–1 ms |
| Postgres indexed read | about 1–5 ms |
| Cross-region round trip | about 100–150 ms |
| LLM call (small model) | about 200 ms–2 s |

---

## Designs drawn from your own work

Practise these first. Each has a production story behind it.

### 1. Distributed rate limiter
- **Story:** in Manvia, a limiter race let **55 of 55** concurrent requests through.
- **Algorithms:** fixed window, sliding log, sliding window counter, token bucket. Compare memory use against accuracy.
- **Atomicity:** a Redis Lua script or `INCR` + `EXPIRE` inside `MULTI`. Explain *why* check-then-set races.
- **Layers:** per IP, per session, per user, and a global daily budget.
- **Edge:** put a first line at the CDN/WAF (Akamai or Cloudflare) and a second line at the application.
- **Failure mode:** fail-open vs fail-closed when Redis is down.

### 2. Listings site with CDN + ISR (Mandap.com, 40k listings)
- **Requirements:** SEO, fast first paint, city personalisation.
- **Story:** container memory grew from 200 MB to 2 GiB because a short Akamai TTL compounded aggressive ISR revalidation. Fixed by tuning both layers. City cookies were fragmenting the cache; fixed with cookie rules, SSG for the top 10 cities, and a generic prebuilt page for the rest. **Origin hits fell more than 75%.**
- **Discuss:** cache keys, `stale-while-revalidate`, cache-tag purges, origin shielding, thundering herd and request coalescing.

### 3. LLM gateway with a multi-tier cache (Manvia)
- **Flow:** in-process LRU, then Redis exact match, then pgvector semantic match, then the model.
- **Story:** LLM spend cut by more than 95%.
- **Discuss:**
  - Cache-key versioning (prompt and pipeline hash) for automatic invalidation
  - Similarity threshold tuning
  - Model escalation (20B to 120B) under a latency budget
  - Guardrails before the cache, evals as a gate in CI
- See [06](06-ai-llm-interview.md).

### 4. Real-time content sync to screens (Hyzign / Hydra)
- **Requirements:** thousands of screens, offline tolerance, push only what changed.
- **Design:** manifest with content hashes, delta sync, object storage + CDN for assets, WebSocket/SSE for control messages, heartbeats, reconnect with backoff.
- **Discuss:** WebSocket vs SSE vs long polling; scaling WebSockets across nodes (Redis pub/sub); idempotent commands.

### 5. Online auction / bidding (GreatCollections)
- **Discuss:**
  - Proxy bidding logic, and resolving concurrent bids (row locks or optimistic version)
  - Auction end time and anti-sniping extension
  - Notifications fan-out, payment workflow idempotency

### 6. Rule-driven underwriting engine (Aura)
- **Discuss:** rules as JSON evaluated at runtime, versioning rules, an audit trail, testing rule sets, performance (precompile rules).

### 7. Legacy-to-containers migration (SVN to ECS Fargate)
- **Discuss:**
  - Strangler pattern; preserving URLs, redirects and metadata for SEO
  - Blue/green deploys; observability before cutover
  - Rollback plan

---

## Classic designs to practise

| Design | Key points to hit |
|---|---|
| URL shortener | ID generation (base62, Snowflake), 301 vs 302 redirects, cache hot links, analytics via queue |
| Notification service | Channels (WhatsApp, email, push), templates, retries + DLQ, provider failover (your Sinch to Qikchat migration) |
| News feed | Fan-out on write vs on read, celebrity problem, ranking |
| Chat (WhatsApp-like) | WebSocket gateway, message IDs, delivery/read receipts, offline storage |
| Typeahead / search | Trie vs Postgres `pg_trgm` vs Elasticsearch, debouncing, top-K caching |
| File upload (Dropbox-like) | Chunking, presigned S3 URLs, dedup by hash, sync conflicts |
| Payment system | Idempotency keys, ledger, double-entry, reconciliation, webhooks |
| Distributed job scheduler | Leases, at-least-once delivery, idempotent jobs, cron sharding |

## Low-level design (machine coding, in TypeScript)

Practise in 60–90 minutes each, with clean classes, interfaces, and tests:
- LRU / LFU cache
- Rate limiter (token bucket) with a pluggable store
- Parking lot
- Splitwise
- Elevator
- In-memory pub-sub with topics
- Feature-flag service (relates to your trunk-based development work)
- Snake & ladder

**Watch for:** SOLID principles, strategy/observer/factory patterns, dependency injection, and testability. Your **hexagonal architecture** experience is a strong talking point here.

## Resources

- *Designing Data-Intensive Applications* (Kleppmann), chapters 1–9
- ByteByteGo / *System Design Interview* Vol 1 & 2 (Alex Xu)
- Engineering blogs: Cloudflare, Discord, Stripe, Uber, Razorpay
