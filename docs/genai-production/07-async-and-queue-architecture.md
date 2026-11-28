# Async & Queue Architecture for LLMs

[← GenAI Production index](README.md)

## 33. Why use an async job queue for LLM tasks instead of a synchronous API call?

- LLM calls are **slow** (seconds to minutes for long docs or agents) and HTTP requests **time out** (gateways often cut off at ~30–60 s).
- Providers have **rate limits**, and a queue smooths bursts.
- **Retries** happen without the client resending.
- Workers **scale independently** from the API.

Pattern: `POST /jobs` → validate → enqueue → return **202 Accepted** with `job_id` → workers process → the client polls `GET /jobs/{id}`, or gets notified via **webhook / SSE / WebSocket**. Interactive chat stays synchronous with streaming; heavy work (ingestion, reports, batch eval) goes async.

## 34. Design a BullMQ pipeline to process 1,000 document ingestion jobs with retry and progress tracking.

- Use a **BullMQ Flow**: one **parent job** ("ingest batch X") with **1,000 child jobs** (one per document).
- Each child: download → parse → chunk → embed → upsert. Mark it idempotent with `jobId = docId + hash` so retries don't duplicate data.
- `attempts: 5, backoff: { type: 'exponential', delay: 2000 }`; after the final failure, the job goes to the failed set / **dead-letter** for review.
- **Worker concurrency** tuned to embedding API limits, plus the queue-level **rate limiter** (`limiter: { max, duration }`).
- **Progress**: each child calls `job.updateProgress()`; the parent's progress = completed children / total, stored in Redis or DB and pushed to the UI via SSE/WebSocket.
- The parent runs when all children finish, to finalize the batch (mark the index version active, send a notification).
- Monitor with Bull Board, and alert on failure rate.

*(Java equivalent: Spring + RabbitMQ/SQS with a batch table tracking per-document status.)*

## 35. How do you prioritize urgent LLM jobs over batch jobs in the same queue?

- BullMQ supports **numeric job priority** (lower number = higher priority): interactive/user-facing jobs get `priority: 1`, batch jobs get `priority: 10`.
- Alternatives: **separate queues** with dedicated workers (most robust; batch work can't starve urgent work), weighted consumption, or reserved concurrency for the urgent queue.
- Make sure batch jobs still progress (avoid starvation) and that urgent jobs get rate-limit headroom.

## 36. A long-running LLM job fails midway. How do you implement resumable processing?

- Split the work into **steps or chunks** (e.g. per page or per section).
- **Checkpoint** after each step in a DB/Redis: `job_id, step, status, partial_output`.
- Make each step **idempotent** (deterministic IDs, upserts) so re-running is safe.
- On retry, the worker **reads the checkpoint and skips completed steps**, resuming from the last saved point.
- Store intermediate results (e.g. per-section summaries in Map-Reduce) so you don't pay for the tokens again.
- Use workflow engines (Temporal, Step Functions, LangGraph checkpointers) for complex multi-step flows.

## 37. How do you handle backpressure when LLM rate limits are hit mid-queue?

- On a **429**, read `Retry-After` (or the rate-limit headers) and **pause the queue / rate-limit the worker** for that duration (BullMQ: `worker.rateLimit(ms)` + throw `Worker.RateLimitError()`), instead of letting every job fail and retry.
- Use **proactive throttling** with the queue limiter set below the provider TPM/RPM.
- Reduce concurrency dynamically (adaptive), and spill over to a fallback model or provider.
- Upstream: return 202/queued status, and shed or defer low-priority work if the queue grows too long.
- Monitor queue depth and wait time, and alert on growth.
