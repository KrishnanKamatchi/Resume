# Frontend & Full-Stack Deep Dive

Expect these in "tech depth" or "project deep-dive" rounds. Answer each in 1–2 minutes, and connect it to your work where possible.

## JavaScript / TypeScript

- Event loop: call stack, microtasks vs macrotasks. In what order do `Promise.then`, `setTimeout`, and `queueMicrotask` run?
- Closures, `this` binding, prototypes, `class` desugaring
- `==` vs `===`, hoisting, TDZ
- Implement from scratch: `debounce`, `throttle`, `Promise.all`, `Promise.allSettled`, deep clone, `EventEmitter`, `curry`, `memoize`
- TypeScript:
  - Generics, conditional types, `infer`, mapped types
  - Discriminated unions, `unknown` vs `any`, `satisfies`
  - How Zod infers types (`z.infer`)

## React / Next.js

- Reconciliation, keys, and why index keys are bad
- Hooks rules; `useEffect` pitfalls (stale closures, missing deps); `useMemo`/`useCallback` and when *not* to use them
- React 19: Actions, `use`, server components vs client components, `useOptimistic`
- Next.js App Router:
  - Rendering modes: RSC, SSG, ISR, dynamic rendering, streaming with Suspense
  - Caching layers: request memoization, data cache, full route cache, router cache
  - **Your story:** ISR revalidation interacting with the CDN TTL
- Performance:
  - Core Web Vitals (LCP, INP, CLS), image optimisation, code splitting
  - Hydration cost and how to cut it, bundle analysis
- State: server state (TanStack Query) vs client state (Zustand), and why you split them
- Hexagonal / ports-and-adapters on the frontend: how the layers are defined and why Zod sits at the boundary

## Node.js / backend

- Single thread + libuv thread pool; what blocks the event loop; worker threads; cluster mode
- Streams and backpressure
- Memory leaks: finding them with heap snapshots and Clinic.js; common causes (closures, unbounded caches)
- Hono vs Express vs NestJS: routing, middleware, edge-runtime compatibility
- WebSockets vs SSE; scaling WebSockets across instances
- Auth: JWT vs sessions, refresh-token rotation, service-to-service auth (your secret-removal story)
- Idempotency keys, retries with exponential backoff and jitter, circuit breakers

## PostgreSQL

- Index types: B-tree, GIN (pg_trgm, JSONB), GiST, HNSW/IVFFlat (pgvector)
- Reading `EXPLAIN ANALYZE`; seq scan vs index scan; composite index column order
- Transactions and isolation levels; `SELECT ... FOR UPDATE`; optimistic locking with a version column
- N+1 queries, pagination (offset vs keyset), connection pooling (PgBouncer)
- Partitioning, VACUUM and bloat (at a basic level)

## Redis

- Data types and use cases; `INCR` + `EXPIRE` atomicity; Lua scripts
- Eviction policies; cache stampede protection (locks, early refresh, jitter)
- Pub/sub vs streams

## AWS / DevOps

- ECS Fargate vs EC2 vs Lambda; ALB target groups and health checks
- Deploying from ECR, rolling vs blue/green deploys
- CDN concepts: TTL, cache key, vary headers, purge, origin shield (Akamai and Cloudflare)
- CI/CD: parallel gates, caching dependencies, feature flags with trunk-based development

## Rust (for Rust roles: Fortanix, Aerospike)

- Ownership, borrowing, lifetimes; `Box`, `Rc`, `Arc`, `RefCell`, `Mutex`
- Traits, generics vs trait objects (`dyn`), `Send` + `Sync`
- Error handling (`Result`, `?`, `thiserror`/`anyhow`)
- Async: Tokio runtime, futures, `select!`, the actor model in Actix
- **Be ready to walk through Hydra's architecture in depth**

## Security (OWASP)

- XSS (stored, reflected, DOM) and CSP; CSRF and SameSite cookies; SQL injection and parameterised queries
- SSRF, IDOR, broken access control (relate to Aura's hierarchical access control)
- Rate limiting, bot mitigation, WAF rules, secrets management
