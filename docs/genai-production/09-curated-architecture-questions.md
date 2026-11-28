# Curated Architecture Questions

[← GenAI Production index](README.md)

> These ask about **your own** architecture. The answers below are templates; replace them with what your project actually did. Don't claim a design you didn't build.

## 42. Walk me through your multi-tenant architecture decision. Why that over schema-per-tenant or DB-per-tenant?

| Model | Pros | Cons |
|---|---|---|
| **Shared DB, shared schema + `tenant_id`** | Cheapest, simplest ops, instant onboarding, one migration | Risk of leaks if a filter is missed; noisy neighbors |
| Schema-per-tenant | Better logical isolation | Migrations × N schemas; connection/ops overhead |
| DB-per-tenant | Strongest isolation, per-tenant backup/restore, compliance | Highest cost and ops; hard to scale to hundreds of tenants |

Typical answer: *"We chose a shared database with `tenant_id` on every row and chunk because we had many small tenants. It kept operational cost low and onboarding instant. We mitigated the leak risk by enforcing the tenant filter centrally (from the JWT, in the data-access layer / row-level security) and testing for it. Enterprise tenants with compliance needs can be moved to a dedicated DB or namespace (hybrid)."*

## 43. Why BullMQ over Celery, SQS, or RabbitMQ?

Typical reasoning for a Node/TypeScript stack:
- **Redis was already in the stack**, so there was no new infrastructure to run.
- First-class **TypeScript/Node** library.
- Built-in features we needed: **job flows (parent/child)**, priorities, delayed jobs, retries with backoff, **rate limiting** per queue, progress events, and a dashboard (Bull Board).

When others fit better:
- **Celery**: Python stack.
- **SQS**: fully managed on AWS, high durability, no Redis to operate.
- **RabbitMQ**: complex routing, multiple consumers, cross-language messaging (as used in Java/Spring microservices).
- **Kafka**: event streaming and replay at high throughput.

## 44. In your RAG pipeline, how did you decide on chunk size and overlap?

- Start from a sensible baseline (e.g. ~500–800 tokens, 10–15% overlap, structure-aware splitting).
- **Benchmark several configurations** (e.g. 256 / 512 / 1024 tokens; 0 / 50 / 100 overlap) on a golden question set.
- Measure **context precision/recall, faithfulness, answer quality (RAGAS)**, plus token cost and latency.
- Pick the best balance: smaller chunks = precise matches but lost context; larger = more coherent but noisier and costlier.
- Re-evaluate when the document types or embedding model change.

*(Only quote actual numbers if you ran this benchmark.)*

## 45. How does your API Gateway handle authentication across microservices?

- The client authenticates with the identity provider (Keycloak / Cognito / Auth0) and gets a **JWT**.
- The **gateway** (Spring Cloud Gateway / Kong / AWS API Gateway) validates the signature (JWKS), expiry, audience, and scopes, and rejects bad tokens at the edge.
- It forwards **trusted identity headers** (`X-User-Id`, `X-Tenant-Id`, roles) or the token itself to internal services; it strips any such headers sent by clients.
- Internal services trust the gateway only over a private network / **mTLS**, or re-validate the JWT (zero-trust).
- Service-to-service calls use client-credentials tokens.
- Rate limiting and audit logging also happen at the gateway.

## 46. If you scaled your current architecture 10x, what breaks first?

Typical bottlenecks in a GenAI system:
1. **LLM provider limits (TPM/RPM)**: fix with higher-tier or provisioned/dedicated capacity, multi-provider routing, caching, and smaller models.
2. **Vector search latency / memory**: fix with sharding/replicas, a managed vector DB, ANN index tuning (HNSW params), and metadata partitioning.
3. **Queue workers / ingestion throughput**: fix with horizontal autoscaling and batching embeddings.
4. **Relational DB**: fix with connection pool limits, read replicas, and indexes.
5. **Cost**: at 10x, cost per query matters, so add caching and routing.

Show that you'd **load test** to find the real bottleneck rather than guess.
