# Concurrency: Locking, Transactions, Queues, Fan-out

## Choosing a locking strategy

Any read-modify-write on data that two requests can touch simultaneously needs an explicit strategy. Decision table:

| Situation | Strategy |
|---|---|
| Ordinary CRUD, conflicts rare | Optimistic (`version` column) |
| Money, stock, seats — contention real, retry costly | Pessimistic (`FOR UPDATE`) |
| Workers pulling from a job table | `FOR UPDATE SKIP LOCKED` |
| Pure counter/accumulator | Atomic `SET x = x + 1` (no lock needed) |
| Cross-table invariant, high contention | Pessimistic, locks acquired in deterministic order |

### Optimistic locking (default)

```sql
ALTER TABLE orders ADD COLUMN version integer NOT NULL DEFAULT 1;

UPDATE orders
SET status = $1, version = version + 1
WHERE id = $2 AND version = $3;
-- rowCount 0 → someone else won: reload, re-apply, retry (bounded), or return 409
```

No locks held, scales best. The retry/conflict path must actually exist in code — an unchecked rowCount is silent data loss.

### Pessimistic locking

```sql
BEGIN;
SELECT balance FROM accounts WHERE id = $1 FOR UPDATE;  -- blocks competing writers
UPDATE accounts SET balance = balance - $2 WHERE id = $1;
COMMIT;
```

- Variants: `NOWAIT` (error immediately instead of queueing), `FOR SHARE` (block writers, allow readers).
- **Deadlock prevention:** when locking multiple rows, always acquire in a deterministic order (e.g., `ORDER BY id`). Still catch deadlock errors (Postgres `40P01`) and retry the whole transaction.
- The lock lives until COMMIT/ROLLBACK — which is why transaction hygiene below is inseparable from this.

### Job queue in Postgres

```sql
UPDATE jobs SET status = 'running', locked_at = now()
WHERE id = (
  SELECT id FROM jobs
  WHERE status = 'pending' AND run_at <= now()
  ORDER BY priority DESC, created_at
  LIMIT 1
  FOR UPDATE SKIP LOCKED
)
RETURNING *;
```

`SKIP LOCKED` is what prevents two workers from grabbing the same job without serializing all workers behind one lock. Pair with the partial index `ON jobs (priority DESC, created_at) WHERE status = 'pending'`.

## Transaction hygiene

- **No external I/O inside a transaction.** No HTTP calls, queue publishes, emails, or user waits while holding locks. The failure mode: a 3-second API call inside a `FOR UPDATE` transaction turns every competing request into a 3-second queue — this is how one slow provider takes down your whole endpoint.
- When a write must trigger an external effect, use the **outbox pattern**: inside the transaction, insert a row into `outbox` (same commit = atomic with the business write); a separate worker polls the outbox (with `SKIP LOCKED`) and performs the external call, marking rows done. Crash-safe, retryable, no locks held during I/O.
- Keep transactions short and code-visible: open → read/lock → mutate → commit within one function. A transaction passed through many layers is a lock-leak waiting to happen.
- Multi-row writes that must be consistent always share one transaction — two sequential `await db.update()` calls without one is a partial-write bug.
- Safety nets (set per-connection or in the pool config): `statement_timeout`, `idle_in_transaction_session_timeout` (kills forgotten open transactions holding locks), `lock_timeout`.

## Isolation levels (know when READ COMMITTED isn't enough)

Postgres default `READ COMMITTED` allows non-repeatable reads within a transaction. For invariants checked-then-written across rows (e.g., "sum of allocations ≤ budget"), either lock the parent row (`FOR UPDATE` on the budget row serializes the check) or use `SERIALIZABLE` and retry serialization failures (`40001`). Locking the parent is usually simpler and more predictable.

## Bounded outbound fan-out

Node's event loop makes firing 5,000 concurrent requests trivial — and taking down your DB pool, hitting provider rate limits, or exhausting sockets equally trivial.

```js
// in-process cap
import pLimit from 'p-limit';
const limit = pLimit(10);
await Promise.all(items.map(item => limit(() => sendMessage(item))));
```

- `Promise.allSettled` when partial failure is acceptable and must be reported per-item.
- Rate-limited providers (WhatsApp/Meta APIs and similar): `p-queue` with `intervalCap` for in-process throughput shaping; **BullMQ + Redis** when jobs must survive restarts, need retries with backoff, scheduling, or cross-process workers.
- Every outbound call carries a timeout via `AbortController`:

```js
const signal = AbortSignal.timeout(10_000);
const res = await fetch(url, { signal });
```

- Retries: exponential backoff **with jitter**, retry only idempotent or idempotency-keyed operations, cap attempts, and treat 4xx (except 408/429) as non-retryable.

## CPU-bound work

The event loop shares one thread with your handlers: heavy parsing, crypto, image/media processing blocks *every* request and webhook. Offload to `worker_threads` (use `piscina` for pooling) or an external process. I/O-bound work never needs threads; CPU-bound work always does.
