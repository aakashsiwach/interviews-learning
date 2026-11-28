# RAG Pipeline at Scale

[← GenAI Production index](README.md)

## 1. Design a production RAG system that handles 10,000 queries/day. Walk me through every component.

**Size for peak, not average.** 10,000/day is about 0.12 QPS on average, but traffic is bursty; plan for 10–20x at peak (~2–5 QPS), plus headroom for LLM latency of 2–10 s per request.

**Query path:**
1. **API Gateway**: auth (JWT), per-user/tenant rate limiting, request IDs.
2. **Backend service** (Spring Boot / FastAPI): orchestration, input validation, prompt assembly.
3. **Semantic cache** (Redis + embeddings): return a cached answer if a near-identical question was answered recently (scoped per tenant).
4. **Query router / rewriter**: classify intent (FAQ, search, chit-chat, out-of-scope), rewrite or expand the query.
5. **Retrieval**: hybrid search, vector DB (pgvector, Pinecone, Qdrant, OpenSearch) plus BM25, with metadata filters (tenant, doc type, date).
6. **Reranker**: a cross-encoder narrows the top 50 to the top 5.
7. **LLM generation**: grounded prompt with citations, streamed to the client over SSE.
8. **Guardrails**: PII redaction, prompt-injection checks, output validation.
9. **Telemetry**: traces (Langfuse/OpenTelemetry), tokens, cost, latency per stage, user feedback.

**Ingestion path (async):** source connectors → queue → parse/OCR → chunk → embed (batched) → upsert into the vector DB with metadata and version.

**Ops:** autoscaling workers, provider fallback, offline eval set run in CI, dashboards for p95 latency and cost per query.

## 2. How do you handle document updates? How do you re-index without downtime?

- **Detect changes** with a content hash (SHA-256) per document and per chunk; only changed docs are reprocessed.
- **Version every chunk**: `doc_id`, `version`, `chunk_index`, `content_hash`.
- **Re-embed asynchronously** in a background job and write the new version alongside the old one.
- **Atomic switch**: once all new chunks are indexed, flip the "active version" pointer (or filter `version = current`), then delete the old version.
- For a **full re-index** (e.g. new embedding model): build a new index or collection in parallel, dual-read or shadow-test it, then swap the alias (blue/green indexing).
- Deletions upstream become tombstones that remove chunks by `doc_id`.

## 3. How would you chunk legal/medical documents vs a general FAQ?

| Domain | Strategy | Why |
|---|---|---|
| FAQ | One Q&A pair per chunk, or small fixed-size chunks | Each answer is self-contained and short |
| Legal | Structure-aware chunking by clause, section, or article, keeping headings and numbering in metadata | Meaning depends on clause boundaries and cross-references; splitting mid-clause loses obligations and exceptions |
| Medical records | Parent-child (small-to-big) retrieval: embed small chunks, return the parent section or encounter | Context such as dates, medications, and history spans pages; small chunks match precisely, parents give full context |

Always keep metadata (page, section, date, author), use modest overlap, and **validate chunk size with retrieval evals** rather than guessing.

## 4. Your RAG system returns irrelevant answers. How do you debug it systematically?

Open the trace for failing queries and classify the failure:

1. **Retrieval failure**: the right chunk wasn't in the top-k. Check recall@k on a labeled set. Fixes: hybrid search, query rewriting, better embeddings, metadata filters, larger k plus a reranker.
2. **Chunking failure**: the right content exists but is split badly or lacks context. Fixes: structure-aware chunks, overlap, parent-child retrieval.
3. **Generation/grounding failure**: correct context was retrieved but the LLM ignored or misread it. Fixes: stricter prompt, fewer and better-ordered chunks, a better model, citation requirements.
4. **Data failure**: the document is outdated, missing, or duplicated.

Build a **golden dataset** of failing queries, measure context recall/precision and faithfulness (RAGAS), change one variable at a time, and add each case to regression tests.

## 5. How do you handle multi-language documents in a RAG pipeline?

- Use **multilingual embeddings** (e.g. multilingual E5, BGE-M3, Cohere multilingual) so documents stay in their original language and cross-language semantic search still works.
- Store a `language` field in metadata for filtering.
- **Answer in the user's query language** by detecting it and instructing the LLM.
- BM25 is language-specific: use per-language analyzers, and translate the query into the document languages only for the keyword leg.
- Evaluate retrieval quality per language; low-resource languages often underperform.

## 6. Design a hybrid search system combining BM25 and vector search. How do you merge and rerank?

1. Run **sparse (BM25)** and **dense (vector)** retrieval **in parallel**, each returning the top ~50.
2. **Merge with Reciprocal Rank Fusion (RRF)**: `score(d) = Σ 1 / (k + rank_i(d))` with k ≈ 60. It needs no score normalization because the two systems' scores aren't comparable.
3. Deduplicate, then **rerank** the fused top ~50 with a **cross-encoder** (e.g. bge-reranker, Cohere Rerank), which reads query and document together and is more accurate but slower.
4. Send the top 5–8 to the LLM.

BM25 catches exact terms (IDs, error codes, names); vectors catch paraphrases. Alternative: a weighted sum of normalized scores (tune alpha on an eval set). OpenSearch/Elasticsearch, Weaviate, and Qdrant support hybrid search natively.
