# Agents & Tool Use

[← GenAI Production index](README.md)

## 27. How does a ReAct agent work internally? What is the think-act-observe loop?

ReAct = **Reason + Act**:
1. **Think**: the LLM reasons about the goal and decides the next step.
2. **Act**: it emits a **structured tool call** (tool name + JSON arguments) using native function calling.
3. **Execute**: your code (not the LLM) runs the tool.
4. **Observe**: the tool result is appended to the conversation as a tool message.
5. **Repeat** until the model returns a final answer (no tool call) or a stop condition (max steps, timeout) is hit.

The "memory" of the loop is just the growing message list, so manage context length on long runs.

## 28. When do agents fail in production and how do you guard against it?

| Failure | Guard |
|---|---|
| Calls non-existent tools / invents tools | Native function calling with a fixed tool list; reject unknown names |
| Malformed or invalid arguments | JSON schema validation (Pydantic / Bean Validation); return the error to the model to self-correct |
| Infinite loops / repeated calls | Max-iteration cap, repeat detection, token/time budgets |
| Wrong tool choice | Clear tool descriptions, fewer tools, routing, evals |
| Prompt injection via tool output | Treat tool output as data, least-privilege tools, approval for writes |
| Cost/latency blowups | Budgets per run, cheaper models for sub-steps |
| Silent wrong answers | Tracing every step, offline evals on agent trajectories |

## 29. How do you design tool schemas for an agent on a legacy MySQL + MongoDB stack?

- **Don't expose raw SQL or Mongo queries.** Expose **narrow, typed, business-level tools**: `get_order_status(order_id)`, `search_customers(name, city, limit)`, `get_invoice_summary(customer_id, from_date, to_date)`.
- Strict **JSON schemas**: types, enums, required fields, limits, and descriptions with examples.
- The **backend service** handles the joins across MySQL and Mongo, authorization (inject the user/tenant from the session, not from LLM args), input sanitization, pagination, and response shaping (return only the needed fields, compact JSON).
- Read tools and write tools are separate; write tools need confirmation.
- Return helpful error messages ("order_id not found") so the agent can recover.

## 30. How do you prevent an agent from getting stuck in an infinite tool-calling loop?

- **Hard cap** on iterations (e.g. 10–15) and on total tokens or wall-clock time.
- **Detect repetition**: hash `(tool, args)`; if the same failing call repeats 2–3 times, intervene.
- **Inject a corrective message**: "This approach failed twice. Try a different strategy or answer with what you have."
- Return informative tool errors instead of empty results.
- When the cap is hit, **exit gracefully** with a partial answer or hand off to a human, and log it for analysis.

## 31. Design an agent that answers questions using both a SQL database and a vector store. How does it decide which tool to call?

- Expose two (or more) tools with **clear descriptions**:
  - `query_database`: structured facts, numbers, aggregates ("How many orders last month?"). Internally NL-to-SQL with a read-only role and schema retrieval.
  - `search_documents`: unstructured knowledge, policies, how-tos ("What's our refund policy?").
- The **LLM routes by intent** from the descriptions; for mixed questions ("Did customer X's refund follow policy?") it can **call both** and combine the results.
- Optionally add a lightweight **router classifier** first for speed and cost.
- Evaluate routing accuracy on a labeled set of questions.

## 32. How do you add human-in-the-loop approval for high-stakes agent actions?

- Mark tools by **risk level** (read = auto, write/delete/payment/email = needs approval).
- When the agent requests a risky tool: **pause** and persist the agent state (a LangGraph checkpoint/interrupt, or a DB row with status `PENDING_APPROVAL`).
- Show the user or approver the **exact action and arguments** in the UI ("Refund $250 to order #123?").
- On **approve** → execute and resume the loop; on **reject/edit** → feed the decision back as the tool result so the agent adapts.
- Add timeouts for unanswered approvals, an audit trail, and role-based approvers.
