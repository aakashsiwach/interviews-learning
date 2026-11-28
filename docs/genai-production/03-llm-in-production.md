# LLM in Production

[← GenAI Production index](README.md)

## 11. How do you reduce LLM API costs in a high-traffic system?

- **Semantic caching**: reuse answers for similar repeated questions.
- **Model routing / cascading**: send simple tasks (classification, extraction, short answers) to cheaper or smaller models, and only hard ones to the frontier model.
- **Trim tokens**: shorter system prompts, fewer and better retrieved chunks (rerank), summarize old chat history, and cap `max_tokens`.
- **Provider prompt caching** for long static prefixes (system prompt, tool definitions).
- **Batch APIs** for offline or non-urgent work (often around 50% cheaper).
- **Fine-tune or distill a small model** for narrow, high-volume tasks.
- **Measure**: cost per request or tenant dashboards so you know where the spend goes.

## 12. When would you cache LLM responses and how? What are the risks?

**When:** high-repeat queries (FAQs, support), deterministic-style tasks, and expensive prompts whose answers don't change often.

**How:**
- **Exact cache**: hash of the normalized prompt + model + params → response (Redis).
- **Semantic cache**: embed the query; if cosine similarity is above a threshold (e.g. 0.95, tuned on data), return the cached answer.
- Set a TTL, and invalidate when the source documents change.

**Risks:**
- **Cross-user/tenant leakage**: always scope the cache key by tenant/user; never cache personalized answers globally.
- **Stale answers** after data changes.
- **PII exposure**: avoid caching responses containing PII, or encrypt them.
- **False hits**: "cancel my order" vs "don't cancel my order" can look similar, so tune the threshold and exclude sensitive intents.

## 13. How do you handle LLM rate limits gracefully in a backend?

- **Retry with exponential backoff + jitter** on 429/5xx, and respect the `Retry-After` header.
- **Client-side throttling**: a token-bucket limiter based on your RPM/TPM quota, so you don't hit the limit in the first place.
- **Queue non-interactive work** and pause or slow the queue when limits are hit.
- **Spread load** across multiple keys, deployments, or regions and fallback providers.
- **Prioritize** interactive traffic over batch jobs.
- **UX**: show loading or streaming states, and return a clear "busy, retrying" or timeout message instead of hanging.

## 14. Design a fallback strategy when your primary LLM provider goes down.

1. **Provider abstraction layer** (LiteLLM, Spring AI, or your own interface) so the app calls `chat()` and not one vendor SDK.
2. **Fallback chain**: primary (e.g. Anthropic) → secondary vendor (OpenAI/Gemini, or the same model on Bedrock/Vertex) → self-hosted open model (vLLM) for degraded mode.
3. **Circuit breaker** (Resilience4j): after N failures or timeouts, open the circuit, route straight to the fallback, and probe the primary periodically.
4. **Timeouts** on every call.
5. **Per-provider prompts**: keep prompt variants tested on each fallback model, because the same prompt behaves differently.
6. **Graceful degradation**: cached answers, "search results only" mode, or queueing for later.
7. Alert on failover, and track quality metrics per provider.

## 15. How do you version prompts in production? What if a change breaks downstream behavior?

- **Treat prompts as code**: store them in Git or a prompt registry (Langfuse, PromptLayer) with semantic versions, never hard-coded strings scattered across the code.
- Every request logs the **prompt version** + model in its trace.
- **CI regression tests**: run the golden dataset against the new prompt version, compare scores (accuracy, format validity, faithfulness), and block the merge on regression.
- **Gradual rollout**: canary or A/B test the new version on a percentage of traffic.
- **If it breaks**: roll back by pointing to the previous version (config change, no redeploy), find the bad cases from traces, add them to the regression set, and fix.
- Use **structured outputs / JSON schema** so format changes don't silently break parsers downstream.

## 16. How do you stream LLM responses to the frontend efficiently?

- Call the LLM with `stream=true` and **forward tokens as they arrive** via **Server-Sent Events (SSE)** (simple, one-way, works over HTTP) or **WebSockets** (bidirectional, e.g. for voice or cancel/interrupt).
- Backend: non-blocking I/O (Spring WebFlux `Flux<ServerSentEvent>`, Node streams, FastAPI `StreamingResponse`). Disable proxy buffering (e.g. Nginx `X-Accel-Buffering: no`).
- Frontend: `EventSource` / `fetch` + `ReadableStream`; append chunks to state, and batch re-renders for performance.
- Support **cancellation** (abort controller → cancel the upstream call to save tokens).
- Send metadata events (citations, done, errors, usage) separately from token events.
- Streaming mainly improves **perceived latency** (time to first token), not total time.
