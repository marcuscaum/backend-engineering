---
name: backend-engineering
description: "Complete backend engineering playbook for Node.js APIs with PostgreSQL — API design, layered architecture, database safety, concurrency control, caching, background jobs, auth, and observability. Use this skill WHENEVER writing or reviewing backend/server-side code — creating endpoints, writing queries or migrations, designing schemas, building job queues, adding caching, handling concurrent writes, or calling external APIs. Also trigger on mentions of slow queries, pagination, N+1, race conditions, locking, transactions, connection pools, rate limits, Redis, workers, or webhooks. Apply the Hard Rules below even when the user doesn't ask about performance or safety."
---

# Backend Engineering

Playbook for production-grade Node.js + PostgreSQL services (concepts port to MySQL). The Hard Rules in this file are non-negotiable constraints — apply them while writing code. The `references/` files carry patterns and examples; load only what the task needs:

| Task involves... | Read |
|---|---|
| Endpoints, routing, layers, validation, errors, auth, rate limiting | `references/api-design.md` |
| Queries, indexes, schema, migrations, pagination, EXPLAIN, monitoring | `references/database.md` |
| Concurrent writes, locking, transactions, job queues, calling external APIs in bulk | `references/concurrency.md` |
| Caching, background jobs, retries, webhooks | `references/caching-and-jobs.md` |

## Hard Rules

### Database
1. **Every new foreign key gets an index in the same migration.** Postgres does not create FK indexes automatically.
2. **List endpoints use keyset (cursor) pagination** — never `OFFSET` beyond trivial depths. Server-side hard cap on `LIMIT`.
3. **No `SELECT *` in list queries.** Explicit columns only.
4. **No naive `COUNT(*)`** over large tables just to render pagination totals.
5. **Query count per request is O(1), never O(n).** Eager-load or batch; a query-per-row loop is a bug (N+1).
6. Index changes on large tables use `CREATE INDEX CONCURRENTLY`.

### Concurrency & transactions
7. **Every read-modify-write on shared data declares its locking strategy** — optimistic `version` column (default), `SELECT ... FOR UPDATE` (money/stock/counters with real contention), or `FOR UPDATE SKIP LOCKED` (job queues). Choosing nothing is a race condition, not a choice.
8. **Zero external I/O inside a transaction.** No HTTP, no queue publish, no user wait while holding locks. Use the outbox pattern when a write must trigger an external effect.
9. Transactions are short: open → lock → mutate → commit. Multi-row writes that must stay consistent are always wrapped in one.
10. **Bulk calls to external APIs or the DB are concurrency-capped** (`p-limit`, `p-queue`, BullMQ) — never an unbounded `Promise.all` over a user-sized collection.

### Service hygiene (day one, not after the first incident)
11. Connection pool with explicit max; `statement_timeout`; `idle_in_transaction_session_timeout`; `lock_timeout` on migrations.
12. Every outbound HTTP call has a timeout / `AbortController`.
13. `pg_stat_statements` + slow-query logging enabled; alerts on p95 latency. You learn about slow queries from dashboards, not users.
14. Validate all external input at the boundary (schema validation, e.g. zod) before it touches business logic.
15. Secrets from environment, never in code. Auth on every non-public route — deny by default.

## Pre-merge checklist for any DB-touching change

1. New FKs and hot predicates indexed?
2. Lists: keyset pagination, explicit columns, capped LIMIT, no naive COUNT?
3. Query count O(1) per request?
4. Locking strategy chosen and justified for concurrent writes?
5. External I/O inside any transaction? (Must be none.)
6. Pool + timeouts configured?
7. Outbound fan-out bounded?
8. `EXPLAIN ANALYZE` run with production-scale data, not 500 dev rows?
