# Behavioral Stories (STAR)

Prepare **8 stories** that between them cover every common question. Keep each answer to **2 minutes**. Spend about 70% of it on *Action* and *Result*, and say "I", not "we".

## Story → question map

| Story | Covers |
|---|---|
| A. Origin overload incident | Hardest bug, production pressure, debugging, ownership |
| B. LLM cost cut by 95% | Impact, cost awareness, innovation, data-driven decisions |
| C. Rate-limiter race (55/55) | Attention to detail, security, a time you found someone's mistake |
| D. Building Mandap from scratch | Ownership, architecture decisions, leading a project |
| E. Trunk-based development adoption | Influence without authority, changing team process |
| F. Angular 13 → 19 upgrade | Large risky change, planning, incremental delivery |
| G. Legacy SVN → AWS migration | Ambiguity, cross-team work, risk management |
| H. Committed secret removed | Security mindset, raising an uncomfortable issue |

---

### A. Origin overload that looked like a bot attack
- **S:** After the AWS migration, Mandap.com's origin was overloaded. Container memory went from about 200 MB to over 2 GiB, and the first assumption was a bot attack.
- **T:** Find the real cause fast, without hurting SEO traffic.
- **A:**
  - I correlated Akamai, ALB, Loki and CloudWatch data in Grafana.
  - Request patterns matched cache-miss revalidations, not bot signatures.
  - The root cause was a short Akamai TTL compounding aggressive Next.js ISR revalidation.
  - I retuned the TTLs and revalidation windows at both layers.
- **R:** Memory returned to baseline. I also wrote it up publicly ("We Migrated 6 Years of Legacy Code. Production Chose Violence.", dev.to).
- **Lesson:** check your own system's behaviour before blaming outside traffic. Correlate data across layers.

### B. Cutting LLM spend by more than 95%
- **S:** Manvia's natural-language venue search called a third-party LLM on every query.
- **T:** Make it affordable without hurting accuracy or latency.
- **A:**
  - I built a four-tier cache: in-process LRU, then Redis, then a pgvector semantic match, then the model.
  - Cache keys include the prompt and pipeline version, so changes invalidate automatically.
  - I added a golden-query eval harness (90% accuracy bar, zero-regression gate) so caching couldn't silently degrade quality.
- **R:** Monthly spend fell from about 20K to under 1K *(state the currency)*, with accuracy held by the eval gate.

### C. Rate-limiter race
- **S:** During testing I sent 55 concurrent requests, and all 55 passed a limiter meant to block most of them.
- **A:** I identified the check-then-increment race and replaced it with atomic per-IP, per-session and global daily limits.
- **R:** Limits now hold under concurrency, which protects LLM cost and the service from abuse.

### D. Building Mandap.com's platform from the ground up
- **Points:**
  - 40,000+ listings on Next.js + Hono + PostgreSQL.
  - Hexagonal frontend with Zod contracts, so infrastructure can change without touching UI code.
  - Capacitor for iOS and Android apps from the same codebase.
- **Result to mention:** shipping speed, and how the decoupling made later moves (such as the Next 14 → 16 upgrade) cheap.

### E. Moving the team to trunk-based development
- **Points:**
  - The pain before: long-lived branches and blocked releases.
  - What I proposed: feature flags, plus parallel lint and type-check gates in GitHub Actions.
  - How I won buy-in.
  - The outcome: continuous merges without blocking production.

### F. Angular 13 → 19 upgrade on a live insurance platform
- **Points:**
  - Went one major version at a time, with test coverage.
  - Kept feature work moving in parallel.
  - Dealt with breaking changes in dependencies.
  - Shipped with zero downtime.

### G. Legacy SVN → ECS Fargate migration
- **Points:**
  - The starting state: hand-copied releases and downtime windows.
  - The SEO risk: preserving URLs, redirects and metadata.
  - Cutover plan and rollback.
  - The result: container deployments with no downtime windows.

### H. Removing a committed fallback secret
- **Points:**
  - Found a hardcoded fallback secret in service-to-service auth.
  - Raised it, removed it, and rotated it.
  - Used it as a case for moving secrets into proper secrets management.

---

## Common questions & which story to use

| Question | Story |
|---|---|
| Tell me about yourself | 90-second pitch (below) |
| Most challenging technical problem | A |
| A time you had a big impact | B or D |
| Disagreement with a teammate or manager | E (adapt to a real disagreement) |
| A time you failed or made a mistake | A (the initial wrong assumption), or prepare a real one |
| Working with ambiguity | G |
| Prioritising under a deadline | F or G |
| Why are you leaving? | "I want deeper product and scale problems at a company where engineering is the product." Stay positive. |
| Why this company? | Write one specific line per company in the [tracker](11-application-tracker.md) |

## 90-second "Tell me about yourself"

> I'm a senior software engineer with about five years building production systems in TypeScript and Rust. Right now at Matrimony.com I own Mandap.com end to end. I built its current platform on Next.js, Hono and Postgres, led the frontend of our move from SVN to AWS ECS behind Akamai, and built Manvia, an AI natural-language search where I cut LLM spend by over 95% with a multi-tier semantic cache and eval gates. Before that I worked on an insurance platform at Impelox and on digital signage and auction systems at Shrav, including Rust services and TV apps. I'm strongest where product, performance and reliability meet, and I'm looking for a product team where I can own problems like that at bigger scale.
