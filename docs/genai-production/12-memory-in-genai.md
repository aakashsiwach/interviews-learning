# Memory in Gen AI

[← GenAI Production index](README.md)

## 53. Why do LLMs "forget" the beginning of a long conversation, and how do you systematically fix it?

**Why:**
- LLMs are **stateless**: they only see what's in the current request. The app re-sends history every turn.
- The **context window is finite**, so apps truncate old messages, and the beginning gets dropped.
- Even within the window, models attend less reliably to the middle of long contexts ("lost in the middle").

**Fix (a layered memory design):**
- **Short-term**: the last N turns verbatim.
- **Rolling summary**: periodically summarize older turns into a running summary kept in the system prompt.
- **Long-term semantic memory**: store important facts and past messages in a vector store; retrieve the ones relevant to the current turn.
- **Structured memory**: extract key facts (name, preferences, decisions) into a profile and always inject it.
- Put critical info at the **start or end** of the prompt, not the middle.

## 54. Design a conversational memory system for a therapy AI that must remember patient context from 6 months ago.

- **Session store**: full transcripts stored encrypted (the source of truth).
- **Post-session processing** (async): summarize each session; extract structured facts (goals, triggers, coping strategies, medications mentioned, key events, progress) into a **patient profile**.
- **Episodic memory**: embed session summaries and key moments in a vector store with `patient_id` and dates; **retrieve relevant past sessions** by semantic similarity + recency for each new turn.
- **Every turn's prompt** = system rules + **structured profile** (always) + retrieved past episodes + recent turns.
- Let clinicians **review and correct** the profile; patients can see or delete it.
- **Compliance**: HIPAA-style controls such as encryption at rest and in transit, strict per-patient access, audit logs, retention policies, and consent. Plus crisis-escalation guardrails.
- Handle **memory updates and conflicts** (newer facts supersede older ones, with timestamps).

## 55. What are the critical security risks of semantic memory in a multi-tenant chatbot, and how do you mitigate them?

**Risks:**
- **Cross-tenant / cross-user leakage**: one user's memories retrieved into another's context (the main risk).
- **Memory poisoning / prompt injection**: malicious content saved to memory that later steers the model.
- **PII and sensitive data** stored indefinitely; right-to-erasure obligations.
- Inference attacks that extract other users' data through clever questions.

**Mitigations:**
- **Hard filters at the database level** (`tenant_id` + `user_id`, namespaces, row-level security), derived from the auth token, **never enforced only through the prompt**.
- Separate namespaces or collections per tenant for sensitive customers.
- Sanitize and classify content before writing to memory; treat retrieved memory as untrusted data.
- PII redaction or encryption; TTLs and deletion APIs (GDPR).
- Audit logs, plus automated tests for cross-tenant retrieval.
