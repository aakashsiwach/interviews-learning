# Hallucination & Reliability

[← GenAI Production index](README.md)

## 17. How do you detect and mitigate hallucinations in a production RAG system?

**Mitigation (prevent):**
- Better retrieval (hybrid + rerank), so the right facts are in context.
- A strict grounding prompt: "Answer only from the context; if it's not there, say you don't know."
- Require **citations** to chunk IDs.
- Low temperature (0–0.3).
- Structured outputs for extraction tasks.

**Detection (catch):**
- **LLM-as-judge faithfulness scoring** run asynchronously on sampled traffic (claims vs context).
- Citation validation: does the cited chunk actually contain the claim?
- User feedback (thumbs down) and **human review queues** for low-score answers.
- Dashboards of faithfulness over time; alert on drops.

For high-risk domains, run a synchronous check before the answer is shown.

## 18. Faithfulness vs answer relevance vs context recall: how do you measure each?

| Metric | Question it answers | How to measure |
|---|---|---|
| **Faithfulness** | Is every claim in the answer supported by the retrieved context? | Split the answer into claims; an LLM judge checks each one against the context. Score = supported / total |
| **Answer relevance** | Does the answer actually address the question? | LLM judge, or generate questions from the answer and compare their embeddings to the original question |
| **Context recall** | Did the retriever fetch everything needed? | Needs a **ground-truth answer**: check what fraction of its facts appear in the retrieved context |
| (Context precision) | Are the retrieved chunks relevant and ranked high? | LLM judge per chunk, rank-weighted |

Tools: **RAGAS**, DeepEval, TruLens, Langfuse evals. Faithfulness and relevance can be measured without labels; recall needs a labeled golden set.

## 19. How would you build an automated evaluation pipeline for LLM outputs?

1. **Golden dataset**: 100–500 representative questions with expected answers or criteria, including edge cases and past production failures.
2. **Metrics**: task-specific checks (exact match, JSON schema validity), RAG metrics (faithfulness, relevance, recall), LLM-as-judge rubrics, plus latency and cost.
3. **Run in CI on every PR** that changes prompts, models, chunking, or retrieval.
4. **Quality gate**: block the merge if scores drop below a threshold or regress versus main.
5. **Online evals**: sample production traces and score them asynchronously; feed failures back into the golden set.
6. Calibrate LLM judges against human labels periodically.

## 20. A customer reports the AI gave wrong information. Walk me through your incident response.

1. **Acknowledge** quickly and assess severity (harmful? widespread? regulated domain?). Mitigate if needed (disable the feature, add a guardrail).
2. **Find the trace** (request ID / Langfuse): query, retrieved chunks, prompt version, model, output.
3. **Root cause**:
   - The wrong or outdated document was retrieved → data or retrieval issue.
   - The right document was retrieved but misread → generation or prompt issue.
   - The document itself is wrong → content issue.
4. **Check the blast radius**: search for similar queries affected.
5. **Fix**: re-index or correct data, tune retrieval, or adjust the prompt or model.
6. **Add the case to the regression set** so it can't silently come back.
7. **Communicate** the fix to the customer, and write a blameless postmortem.

## 21. How do you ground responses strictly to retrieved context and prevent the use of parametric knowledge?

- **Temperature 0**.
- System prompt: "Use ONLY the provided documents. If the answer isn't in them, reply 'I don't have that information.' Don't use prior knowledge."
- Put the context in clearly delimited tags (`<documents>`), separate from instructions.
- **Quote-then-answer**: require the model to first extract the supporting quotes, then answer only from those quotes; return "not found" if there are no quotes.
- Require citations per sentence, and **validate them programmatically**.
- Post-hoc faithfulness check; refuse or regenerate if a claim is unsupported.
- Test with questions whose answers are *not* in the docs, to verify the model refuses.
