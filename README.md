# backend-engineering

A [Claude Agent Skill](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) — a complete backend playbook for Node.js + PostgreSQL APIs, built as a lean index of **hard rules** plus reference files loaded on demand (progressive disclosure).

## Why another backend skill

Existing backend skills cover REST conventions, caching, and auth well — but consistently skip the two things that actually break in production:

1. **Queries that collapse under real data volume** — missing FK indexes, `OFFSET` pagination, N+1, naive `COUNT(*)`, plans never tested beyond 500 dev rows.
2. **Race conditions on concurrent writes** — read-modify-write with no locking strategy, external I/O inside transactions holding locks, unbounded `Promise.all` fan-out.

This skill makes those first-class, non-negotiable rules, and merges the good parts of the ecosystem around them.

## Structure

```
skills/backend-engineering/
├── SKILL.md                       # 15 hard rules + pre-merge checklist + routing table
└── references/
    ├── api-design.md              # REST, layering, validation, errors, auth, rate limiting, logging
    ├── database.md                # indexes, keyset pagination, N+1, schema, migrations, EXPLAIN, pg_stat_statements
    ├── concurrency.md             # optimistic/pessimistic locking, SKIP LOCKED queues, outbox, transactions, p-limit
    └── caching-and-jobs.md        # cache-aside, invalidation, background jobs, retries, webhooks
```

Claude loads `SKILL.md` when backend work triggers, and pulls only the reference file the task needs — the full playbook never floods the context.

## Highlights

- **Explicit locking decision table**: optimistic `version` column by default; `SELECT ... FOR UPDATE` for money/stock; `FOR UPDATE SKIP LOCKED` for job queues; atomic increments when possible; deterministic lock ordering against deadlocks.
- **Outbox pattern** for external effects — zero external I/O inside transactions.
- Keyset pagination, covering/partial indexes, `CREATE INDEX CONCURRENTLY`, count-estimation strategies.
- `statement_timeout` / `idle_in_transaction_session_timeout` / `lock_timeout` and pool sizing from day one.
- Bounded outbound concurrency (`p-limit` / `p-queue` / BullMQ) with backoff + jitter and idempotency keys.
- Webhook receiving done right: verify signature → persist → enqueue → 2xx fast → dedupe by event id.

## Install

```bash
npx skills add <your-user>/backend-engineering
```

Or copy `skills/backend-engineering/` into your project's `.claude/skills/` directory.

## Credits

Inspired by and consolidating ideas from the community backend skill ecosystem, notably [everything-claude-code/backend-patterns](https://github.com/affaan-m/everything-claude-code) (API layering, caching, retry patterns) and the safety-review philosophy of [planetscale/skills](https://github.com/planetscale/skills). All content rewritten and extended; database-concurrency material original.

## License

MIT
