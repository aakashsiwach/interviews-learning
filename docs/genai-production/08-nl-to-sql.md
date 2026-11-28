# NL-to-SQL

[← GenAI Production index](README.md)

## 38. What are the failure modes of NL-to-SQL in production?

- **Hallucinated schema**: invented tables or columns.
- **Dialect errors**: MySQL vs Postgres syntax, date functions, `LIMIT` vs `TOP`.
- **Wrong business logic**: a syntactically valid query that's semantically wrong (e.g. "active customer" means something specific in your company, revenue gross vs net, timezones, wrong join causing duplicates).
- **Ambiguity**: multiple valid interpretations.
- **Security**: injection, destructive queries (`DELETE`, `DROP`), data the user isn't allowed to see.
- **Performance**: full table scans, Cartesian joins on huge tables.

Mitigations: schema retrieval, few-shot examples, a semantic layer, validation (parse + `EXPLAIN`), and self-correction using DB error messages.

## 39. How do you handle ambiguous queries with multiple valid SQL interpretations?

- **Detect ambiguity** (the LLM flags it, or multiple candidate queries give different results).
- **Ask a clarifying question** when the difference matters ("By 'sales' do you mean order count or revenue?").
- Otherwise pick the most common interpretation and **show the assumptions** with the result ("Showing revenue for the last 30 days, excluding refunds") plus the generated SQL.
- Encode business definitions in a **semantic layer / glossary** so common terms are resolved consistently.

## 40. How do you prevent SQL injection via LLM-generated queries?

- **Read-only DB user** with access only to approved views or tables (least privilege). This is the most important control.
- **Parse the SQL** (sqlglot / JSqlParser) and allow only a **single SELECT** statement: no DML/DDL, no multiple statements, no dangerous functions.
- Enforce row-level security or tenant filters in the DB, not in the prompt.
- Add `LIMIT`, statement timeouts, and cost checks via `EXPLAIN`.
- Run against a **read replica**, and log every query for audit.

## 41. How do you give the LLM enough schema context without blowing the context window on a 200-table database?

- **Schema RAG**: create a description per table (name, purpose, columns with comments, sample values, relationships), embed it, and **retrieve only the top relevant tables** for each question.
- Then add their **foreign-key neighbors** so joins are possible.
- Use compact DDL with column descriptions; drop irrelevant columns.
- Add **few-shot examples** (question → SQL) retrieved by similarity.
- Use a two-step flow: first ask the LLM to select tables, then generate SQL with the full detail for just those tables.
- Curated views or a semantic layer reduce the surface area further.
