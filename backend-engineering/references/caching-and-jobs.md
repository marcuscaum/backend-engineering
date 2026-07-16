# Caching, Background Jobs, Webhooks

## When to cache

Cache when the same expensive read happens repeatedly and slight staleness is acceptable. Many "slow list" problems are one identical query running 200×/minute — a 30-second TTL removes 99% of that load. Don't cache what's cheap, rarely repeated, or must be exact (balances, stock at checkout time).

## Cache-aside (the default pattern)

```ts
async function getProduct(id: string): Promise<Product> {
  const key = `product:${id}`;
  const hit = await redis.get(key);
  if (hit) return JSON.parse(hit);

  const product = await productRepo.findById(id);
  if (!product) throw new AppError(404, 'NOT_FOUND', 'Product not found');

  await redis.set(key, JSON.stringify(product), 'EX', 300); // TTL always
  return product;
}
```

Rules:
- **Every key has a TTL.** No exceptions — TTL-less keys are how caches drift permanently from reality.
- Invalidate on write: after a successful update, `DEL` the key (delete, don't try to write-through-update — simpler and race-safer). Accept that TTL is the backstop for missed invalidations.
- Key naming: `entity:id` / `entity:id:relation`, versioned prefix (`v2:product:...`) when the cached shape changes.
- Place caching in the repository layer so services stay oblivious.
- Cache stampede on hot keys: on miss, take a short Redis lock (`SET key:lock NX EX 10`) so one process rebuilds while others briefly wait or serve stale.
- In-memory (per-process `Map` with TTL) is fine for small, hot, read-mostly data — but it multiplies by process count and can't be invalidated across processes. Redis for anything shared.

## Background jobs

Move anything slow, retryable, or non-essential to the response out of the request path: emails, media processing, syncs, webhook dispatch, report generation.

Escalation ladder:
1. **In-process, fire-and-forget with cap** — acceptable only for truly optional work; dies with the process.
2. **Postgres job table + `SKIP LOCKED` workers** (see `concurrency.md`) — durable, transactional with your data (enqueue inside the same transaction as the business write), zero new infra. Right answer surprisingly often.
3. **BullMQ + Redis** — when you need scheduling/cron, per-queue rate limits, retries with backoff, priorities, and dashboards at real volume.

Job design rules:
- **Idempotent by construction**: jobs will run twice (retries, redeliveries). Key side effects on a unique id (`INSERT ... ON CONFLICT DO NOTHING`, idempotency keys on external calls).
- Bounded retries with exponential backoff + jitter; a dead-letter state after max attempts, with alerting — silent job death is data loss on a delay.
- Store attempt count, last error, and timestamps on the job row; you will need them at 2 a.m.
- Timeout every job; a hung job must not hold a worker slot forever.

## Retry pattern (external calls)

```ts
async function withRetry<T>(fn: () => Promise<T>, attempts = 3): Promise<T> {
  for (let i = 0; ; i++) {
    try { return await fn(); }
    catch (err) {
      const retryable = isTransient(err); // 5xx, 429, network — not 400/401/404
      if (!retryable || i === attempts - 1) throw err;
      const backoff = Math.min(1000 * 2 ** i, 30_000);
      await sleep(backoff + Math.random() * backoff * 0.5); // jitter
    }
  }
}
```

Retry only idempotent operations (or ones protected by an idempotency key). Respect `Retry-After` on 429.

## Webhooks

Receiving:
- **Verify signatures** (HMAC per provider docs) before parsing anything.
- **Respond 2xx fast** (< a few seconds): validate, persist the raw event, enqueue processing, return. Providers time out and retry — slow handlers cause duplicate storms.
- **Deduplicate by event id** (unique index on `provider_event_id` + `ON CONFLICT DO NOTHING`): every provider redelivers.
- Never trust webhook payload as authorization — it's input like any other.

Sending:
- Dispatch through the job system (retries, backoff, DLQ), sign payloads, timeout requests, and record delivery attempts per endpoint.
