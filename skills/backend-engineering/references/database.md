# Database: Queries, Schema, Indexes, Observability

Postgres-first; notes port to MySQL unless marked.

## Indexes

- **Every FK gets an index in the same migration that creates it.** Postgres indexes primary keys and unique constraints automatically — *not* foreign keys. Unindexed FKs make joins and cascading deletes table scans.
- Index columns used in `WHERE`, `JOIN`, `ORDER BY` of hot queries. Composite index column order: equality columns first, then the range/sort column. An index on `(user_id, created_at)` serves `WHERE user_id = $1 ORDER BY created_at DESC`; the reverse order does not.
- **Covering indexes** for the hottest lists: `CREATE INDEX ... ON orders (user_id, created_at DESC) INCLUDE (status, total)` lets the query resolve from the index alone (index-only scan).
- Partial indexes for skewed predicates: `CREATE INDEX ... ON jobs (created_at) WHERE status = 'pending'` — small, hot, exactly what the queue query needs.
- Don't hoard indexes: each one taxes every write. Periodically check `pg_stat_user_indexes` for `idx_scan = 0` candidates to drop.
- On non-trivial tables always `CREATE INDEX CONCURRENTLY` (must run outside a transaction) so writes aren't blocked during the build.

## Pagination

`OFFSET n` reads and discards n rows — cost grows linearly with depth. Use keyset:

```sql
-- page 1
SELECT id, status, total, created_at FROM orders
WHERE user_id = $1
ORDER BY created_at DESC, id DESC
LIMIT 20;

-- next page: client sends cursor = (created_at, id) of last row seen
SELECT id, status, total, created_at FROM orders
WHERE user_id = $1 AND (created_at, id) < ($2, $3)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

- Tie-break with `id` so the sort is total and rows are never skipped/duplicated.
- Enforce a server-side max page size regardless of client input.
- **Totals:** `COUNT(*)` on a big table often costs more than the page itself. Options: estimated count (`SELECT reltuples::bigint FROM pg_class WHERE relname = 'orders'`), a cached/materialized count, or drop "page X of Y" for "load more".

## N+1 prevention

Symptom: list of 50 items issues 51 queries. Fixes, in order of preference:

1. Join / eager load: `db.order.findMany({ include: { customer: true } })` or explicit `JOIN`.
2. Batch: collect ids, one `WHERE id IN (...)`, map in memory (DataLoader pattern).

Guardrail: in dev, log query count per request and flag anything above ~10. When reviewing code, any DB call inside a loop over query results is a finding.

## Schema conventions

- Prefer UUIDv7 (or ULID) for exposed ids: sortable like serials, non-enumerable like UUIDv4. Plain `uuid_generate_v4()` fragments index locality on huge insert-heavy tables.
- `created_at` / `updated_at` `timestamptz NOT NULL DEFAULT now()` everywhere; never naive timestamps.
- `NOT NULL` by default; nullable is an explicit decision.
- Money as `bigint` cents or `numeric` — never `float`.
- Soft delete (`deleted_at timestamptz`) only when the product needs undelete/audit; then *every* query and unique index must account for it (`WHERE deleted_at IS NULL` partial unique indexes). Otherwise hard delete + audit table is simpler.
- Enums: check constraints or lookup tables age better than Postgres native enums (which are painful to alter).

## Migrations

- Forward-only, small, reversible where cheap.
- Separate deploy steps for risky changes: add nullable column → backfill in batches → add constraint `NOT VALID` → `VALIDATE CONSTRAINT`. Never a single locking `ALTER` on a hot table.
- Set `lock_timeout = '5s'` in the migration session so a stuck migration fails fast instead of queueing behind traffic and then blocking everything behind it.

## EXPLAIN discipline

- Before merging a new hot query or index change: `EXPLAIN (ANALYZE, BUFFERS)` with **realistic parameters against production-scale data** (seeded staging or an anonymized prod copy). 500 dev rows prove nothing — plans flip with data volume and statistics.
- Red flags: `Seq Scan` on big tables in hot paths, nested loops over large row counts, sort nodes spilling to disk, row estimates off by orders of magnitude (stale statistics → run `ANALYZE`, check autovacuum).

## Observability & health

- `pg_stat_statements` enabled everywhere — it's the ranked list of where the database's time actually goes. Review top total-time queries routinely.
- Slow query log: `log_min_duration_statement = 200ms` (tune per service).
- Alert on: p95 endpoint latency, p95 query latency, connection pool saturation, replication lag if applicable.
- Bloat: heavy UPDATE/DELETE tables accumulate dead tuples; watch `pg_stat_user_tables.n_dead_tup` and tune autovacuum (lower `autovacuum_vacuum_scale_factor`) for hot tables. A bloated index is slow even when it's being used.
- Locks: when "everything is suddenly slow", check `pg_stat_activity` for `idle in transaction` sessions and `pg_locks` for waiters before blaming queries.
