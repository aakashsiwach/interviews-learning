# GenAI Production & Real-World Interview Questions

55 real-world production GenAI questions asked in interviews, with concise, interview-ready answers, grouped by topic.

Question list source: [Ultimate GenAI Cheatsheet – Real World Production Questions](https://ultimate-genai-cheatsheet.vercel.app/21_real_world_questions.html). The answers are written for this repo.

| # | Section | Questions |
|---|---|---|
| 1 | [RAG Pipeline at Scale](01-rag-pipeline-at-scale.md) | Q1–Q6: production RAG design, re-indexing, chunking by domain, debugging, multilingual, hybrid search |
| 2 | [Agentic RAG Architectures](02-agentic-rag-architectures.md) | Q7–Q10: agentic vs naive RAG, Router/CRAG/Self-RAG/Multi-hop, self-correction, Plan-and-Execute vs ReAct |
| 3 | [LLM in Production](03-llm-in-production.md) | Q11–Q16: cost reduction, caching, rate limits, provider fallback, prompt versioning, streaming |
| 4 | [Hallucination & Reliability](04-hallucination-and-reliability.md) | Q17–Q21: hallucination detection, RAG metrics, eval pipelines, incident response, strict grounding |
| 5 | [Multi-Tenant Architecture](05-multi-tenant-architecture.md) | Q22–Q26: vector DB isolation, per-tenant rate limits, prompt customization, cost attribution, GDPR deletion |
| 6 | [Agents & Tool Use](06-agents-and-tool-use.md) | Q27–Q32: ReAct loop, agent failures, tool schemas, loop prevention, SQL + vector agent, human-in-the-loop |
| 7 | [Async & Queue Architecture](07-async-and-queue-architecture.md) | Q33–Q37: async jobs, BullMQ pipelines, priorities, resumable jobs, backpressure |
| 8 | [NL-to-SQL](08-nl-to-sql.md) | Q38–Q41: failure modes, ambiguity, SQL injection, large schemas |
| 9 | [Curated Architecture Questions](09-curated-architecture-questions.md) | Q42–Q46: multi-tenancy choice, BullMQ vs alternatives, chunk sizing, gateway auth, 10x scaling |
| 10 | [Latency & Performance](10-latency-and-performance.md) | Q47–Q49: TTFT/TPS, speculative decoding, KV cache |
| 11 | [Fine-Tuning & Hyperparameters](11-fine-tuning-and-hyperparameters.md) | Q50–Q52: loss functions, LoRA r/α/LR, catastrophic forgetting |
| 12 | [Memory in Gen AI](12-memory-in-genai.md) | Q53–Q55: long-conversation memory, therapy-AI memory design, semantic memory security |

## How to use these answers

- Lead with the **structure** (components, steps, trade-offs), then go deeper when the interviewer asks.
- For "your project" questions (Section 9), answer from what you actually built. The answers there are templates.
- Numbers such as thresholds, ranks, and learning rates are common starting points, not universal rules. Say "we tuned it on an eval set".

See also: [AI & Generative AI fundamentals](../ai-generative-ai/README.md).
