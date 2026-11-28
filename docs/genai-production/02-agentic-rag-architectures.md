# Agentic RAG Architectures

[← GenAI Production index](README.md)

## 7. What is Agentic RAG, and how does it differ from Standard (Naive) RAG?

- **Standard RAG** is a fixed **single pass**: embed query → retrieve top-k → generate. No decision-making; if retrieval is poor, the answer is poor.
- **Agentic RAG** puts an LLM in a **loop** that decides *what* to do: whether to retrieve at all, which source or tool to use, whether the results are good enough, whether to rewrite the query and retrieve again, or whether to call other tools (SQL, web search, APIs).

Trade-off: agentic RAG handles complex and multi-step questions better, but adds latency, cost, and non-determinism. Use it when simple RAG fails on your eval set, not by default.

## 8. Describe the 4 main Agentic RAG patterns and when to apply each.

| Pattern | How it works | Use when |
|---|---|---|
| **Router** | LLM classifies the query and routes it to the right source or tool (product docs vs HR policy vs SQL) | Multiple data sources or indexes |
| **Corrective RAG (CRAG)** | Grade retrieved docs; if they're irrelevant, rewrite the query or fall back to web search or another source | Retrieval is unreliable or the knowledge base is incomplete |
| **Self-RAG** | Model critiques its own retrieval need and output (is it relevant, supported, useful?) and regenerates if needed | High-accuracy domains where hallucination is costly |
| **Multi-Hop** | Break the question into sub-questions, retrieve for each step, and use one answer to drive the next retrieval | Comparisons and chained questions ("Compare policy A in 2023 vs 2025") |

## 9. How do you implement a Self-Correction loop in an Agentic RAG system?

A graph or state machine (e.g. LangGraph):

1. **Retrieve** documents for the query.
2. **Grade relevance**: an LLM or classifier labels each doc relevant/irrelevant; drop the irrelevant ones.
3. If there's not enough relevant context → **rewrite the query** (HyDE, decomposition) and retry, or **fall back to web search** or another index.
4. **Generate** the answer with citations.
5. **Verify**: check that the answer is grounded in sources (hallucination grader) and that it answers the question.
6. If verification fails → regenerate or re-retrieve.
7. **Cap retries** (e.g. 2–3) and return "I couldn't find this" instead of looping forever.

Log every step so you can see which node is failing.

## 10. When would you choose Plan-and-Execute over a simple ReAct agent?

- **ReAct** (think → act → observe, one step at a time): good for **short, step-dependent tasks** where each next action depends on the last observation. It's cheap to start, but it can drift or loop on long tasks.
- **Plan-and-Execute**: a planner LLM writes a **multi-step plan up front**, executors (possibly a cheaper model) run each step, and the planner re-plans when needed. Better for **long research or report tasks** with many sub-questions. Steps can run in parallel, it's easier to show progress or approve the plan, and it costs less because the big model plans only once.

Rule of thumb: fewer than 5 dependent steps → ReAct; a long or decomposable task → Plan-and-Execute.
