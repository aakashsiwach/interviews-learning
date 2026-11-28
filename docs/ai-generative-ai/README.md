# AI & Generative AI Interview Questions

These notes capture AI engineering topics discussed alongside the interview preparation. Treat examples as design explanations unless a project implementation is explicitly confirmed.

For 55 real-world production questions (RAG at scale, agents, multi-tenancy, NL-to-SQL, fine-tuning, and more), see [GenAI Production & Real-World Questions](../genai-production/README.md).

## 1. What is RAG?

Retrieval-Augmented Generation retrieves relevant information from an external knowledge source and supplies it as context to an LLM. A typical flow is document ingestion, extraction, chunking, embedding, vector indexing, query embedding, retrieval, optional reranking, and grounded answer generation.

## 2. What are common chunking strategies?

- Fixed-size chunking.
- Recursive chunking.
- Semantic chunking.
- Structure-aware chunking based on headings, pages, sections, or tables.
- Hierarchical chunking.

A useful starting point is structure-aware recursive chunking with modest overlap, then tune using retrieval and answer-quality evaluations.

## 3. How would you process a very large PDF?

Separate ingestion from query-time retrieval. Extract text page by page, preserve page/section metadata, use OCR for scanned pages, split into manageable chunks, generate embeddings, and index them.

For a page-specific query, filter by document ID and page number. For a whole-document summary, use hierarchical Map-Reduce summarization: summarize batches, combine section summaries, then produce the final summary. Use background jobs, bounded concurrency, retries, and checkpoints.

## 4. How do you summarize 200,000 words into 100 words?

Do not select 100 individual words. Identify the central themes, key facts, figures, decisions, conclusions, and risks. Remove repetition, create a structured intermediate summary, then write and validate a 100-word summary. For large content, summarize hierarchically by section before the final compression.

## 5. Embedding model vs LLM

An embedding model converts text into vectors for semantic search and similarity comparison. An LLM generates or reasons over text. In a RAG pipeline, use a compatible embedding model for both document chunks and user queries, retrieve relevant context, then pass that context to the LLM.

Examples of embedding model families include OpenAI text-embedding models, Sentence Transformers, BGE, E5, and Google text embedding models. Do not assume a specific model was used in QA Scanner unless verified.

## 6. How do you retrieve neighboring chunks?

Vector search finds semantically similar seed chunks, but useful supporting context may be in adjacent chunks. Store `document_id`, `chunk_index`, and section/page metadata. Retrieve top-k chunks, fetch adjacent chunks by document ID and sequence, deduplicate overlaps, optionally rerank the expanded context, then pass the relevant text to the LLM.

Similarity score is not the same as factual accuracy or confidence.

## 7. How do you evaluate AI response quality?

Evaluate:
- Accuracy: is the answer correct?
- Relevance: does it answer the question?
- Faithfulness: is it grounded in retrieved context?
- Completeness: does it cover important information?
- Latency: how long does it take?
- Cost: input and output token usage / API cost.

Use representative evaluation datasets and expected outputs. Separate quality metrics from operational metrics.

## 8. How did you use Langfuse in QA Scanner?

QA Scanner used Langfuse for LLM observability and tracing. It helped inspect model executions, latency, token consumption, and failures. Do not claim a specific verified evaluation score or exact production token average unless you can retrieve it from the recorded traces.

## 9. What was QA Scanner's average token usage per request?

I don't have a verified average figure, so I would not quote an estimate as fact. I would calculate it from Langfuse traces:

`Average tokens per request = Total input and output tokens / Total requests`

I would also segment by model and workflow type because website size, page count, prompt size, and model choice can change usage.

## 10. How was AI used in QA Scanner?

QA Scanner was an AI-powered website analysis platform using Playwright and AI agents to crawl websites, generate test cases, identify potential vulnerabilities and functional issues, and analyze SEO. The backend used Python/FastAPI and parallel model execution. The project discussions also covered RAG concepts, MCP servers, evaluations, and Langfuse observability.
