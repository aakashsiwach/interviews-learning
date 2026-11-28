# Multi-Tenant Architecture

[← GenAI Production index](README.md)

## 22. You're building a GenAI SaaS with 500 tenants. How do you isolate their data in a shared vector DB?

- **Tag every chunk** with `tenant_id` (plus `user_id` / ACL groups if needed) at ingestion.
- **Mandatory pre-filter** on every search: `WHERE tenant_id = :tenant` is applied in the data-access layer from the **authenticated token**, never from user input or the prompt.
- Use the DB's native isolation where available: **namespaces/partitions** (Pinecone namespaces, Qdrant payload index / multitenancy, Weaviate tenants, pgvector + Postgres row-level security).
- Pre-filter (not post-filter), so top-k isn't empty and nothing leaks.
- Large or regulated tenants can get a **dedicated collection or index** (hybrid model).
- Write **tests that try cross-tenant access**, and audit-log queries.

## 23. How do you implement per-tenant rate limiting for LLM API calls?

- Define **tier limits** (requests/min, tokens/min, monthly token budget) per plan.
- Use **Redis counters** keyed by `tenant:{id}:tpm:{window}`, with a sliding window or token bucket (atomic Lua script or `INCRBY` + `EXPIRE`).
- Check **before** the call using estimated tokens, then reconcile with the actual usage from the response.
- Over the limit → **HTTP 429** with `Retry-After`, or queue/degrade to a cheaper model.
- Enforce at the API gateway or LLM proxy layer so every service is covered.
- Alert tenants at 80% of their budget.

## 24. How do you handle per-tenant prompt customization without managing 500 different prompts?

- **One core prompt template**, versioned and tested, holds the safety rules, grounding, and format.
- Per-tenant **configuration** stored in a DB: tone, brand name, language, allowed topics, extra instructions, few-shot examples.
- **Compose at runtime**: `core_template + tenant_overrides` (via template variables or an appended "tenant instructions" section with lower priority than the core rules).
- Validate tenant overrides (length limits, no instructions that override the safety rules).
- Cache the composed prompts. Only core changes go through full regression tests; tenant config changes get lightweight checks.

## 25. Design cost attribution: how do you know which tenant is consuming how many tokens?

1. Every LLM call carries `tenant_id`, `user_id`, `feature`, and `model` in context (MDC/trace attributes).
2. Read **`usage`** (input/output/cached tokens) from each API response; for streams, take the usage from the final event.
3. **Price it** with a model price table (input vs output rates, cached discounts).
4. Emit a usage event → Kafka/queue → **analytics store** (ClickHouse, BigQuery, Postgres).
5. Aggregate per tenant / feature / day for dashboards, billing, quotas, and anomaly alerts.
6. Include embedding and reranker costs too, not just chat completions.

## 26. A tenant's data must be deleted immediately (GDPR). How do you handle this in a vector DB?

- Keep a **system of record** in a relational DB mapping `tenant_id → documents → chunk/vector IDs`.
- On request: mark the tenant as deleted (block access immediately), then **batch-delete by metadata filter** (`tenant_id = X`) or by the stored IDs; if the tenant has its own namespace, drop the whole namespace.
- Also purge **derived copies**: semantic cache, conversation memory, logs/traces containing content, object storage (raw files), backups (via retention/TTL policy), and any fine-tuning datasets.
- Note that some vector indexes soft-delete and compact later; confirm the DB's compaction behavior.
- Verify with a search that returns nothing, and record an **audit log** of the deletion.
