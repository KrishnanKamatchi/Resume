# AI / LLM Engineering Interviews

Use this for "AI Engineer", "Applied AI", "AI Product Engineer", and "Agent Engineer" roles. These are the highest-paying remote opportunities that fit you. Most of these roles are Python-first, so **also be able to write the same pipeline in Python** (FastAPI + an OpenAI/Anthropic SDK).

## Topics to be fluent in

### Fundamentals
- Tokens, context windows, temperature and top-p, and why outputs are non-deterministic
- Embeddings, cosine similarity, vector indexes (HNSW, IVFFlat in pgvector)
- When to use fine-tuning, RAG, or prompt engineering

### RAG
- **Chunking:** by size, semantic, or structure-aware; overlap
- **Retrieval:** hybrid search (BM25 + vectors), re-ranking, metadata filters
- **Failure modes:** wrong chunk retrieved, stale index, context stuffing
- **Evaluation:** retrieval recall@k, answer faithfulness

### Agents & tool use
- The tool-calling loop, schema design (Zod / JSON Schema), validating tool arguments
- Step limits, timeouts, and a latency budget (your 20B → 120B escalation)
- Multi-agent vs single-agent with tools; when *not* to use an agent

### Structured outputs
- Constrained decoding vs validate-and-retry, and repairing invalid JSON

### Evals
- Golden sets, LLM-as-judge (and its biases), regression gates in CI, online vs offline evals

### Safety
- Prompt injection (direct and indirect), output filtering, PII handling, keeping tools at least privilege

### Cost & latency
- Caching (exact and semantic), model routing and escalation, streaming, batching, prompt caching

### Observability
- Tracing (Langfuse, OpenTelemetry), per-request cost, quality dashboards

## Questions to rehearse, with your angle

| Question | Your answer anchor |
|---|---|
| How do you reduce LLM cost? | 4-tier cache, cut more than 95%; versioned keys; model escalation |
| How do you know a change didn't make quality worse? | Golden-query harness, 90% bar, zero-regression gate |
| How do you handle prompt injection? | Block SQL, script and prompt injection **before** any cache or model call; least-privilege tools; never trust model output as code or SQL |
| How do you map free text to structured filters? | Tool-calling loop plus pg_trgm fuzzy resolution of cities, localities, and Tamil/Hindi terms against live data |
| What's your semantic cache's similarity threshold, and how did you pick it? | Prepare a real answer: how you tuned it and what false hits looked like |
| How do you keep latency in check with escalation? | Shared latency budget; escalate only on low confidence or validation failure |

## Design prompts to practise

1. **A support chatbot over company docs:** RAG, evals, handing off to humans.
2. **An LLM gateway for a company:** routing, caching, quotas per team, cost tracking, fallbacks.
3. **Natural-language search over listings:** use your Manvia architecture.
4. **An agent that books appointments using tools:** tool design, confirmation steps, idempotency.

## A take-home you could build in a weekend (portfolio)

Open-source a cut-down **"semantic-cache LLM gateway"** in TypeScript (Hono + Redis + pgvector) with an eval harness. Link it on your resume. It shows the Manvia skills without exposing employer code.
