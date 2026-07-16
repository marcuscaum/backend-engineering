# API Design & Application Architecture

## REST conventions

Resource-based URLs, plural nouns, verbs come from HTTP methods:

```
GET    /api/orders           # list (paginated, filterable)
GET    /api/orders/:id       # single resource
POST   /api/orders           # create → 201 + Location header
PATCH  /api/orders/:id       # partial update
DELETE /api/orders/:id       # delete → 204
```

- Filtering/sorting via query params: `?status=active&sort=-created_at&limit=20&cursor=...`
- Nested resources max one level deep (`/api/orders/:id/items`); beyond that, flatten with filters.
- Version in the path (`/api/v1/...`) only when you actually have external consumers; internal APIs evolve with the client.
- Consistent response envelope for lists: `{ data: [...], next_cursor: "..." }`.
- Status codes carry meaning: 400 validation, 401 unauthenticated, 403 unauthorized, 404 not found, 409 conflict (optimistic lock failure lands here), 422 semantic error, 429 rate limited, 5xx = your bug.

## Layering: controller → service → repository

Thin controllers, business logic in services, data access in repositories.

```ts
// controller: HTTP in, HTTP out. Nothing else.
app.post('/api/orders', async (req, res, next) => {
  try {
    const input = CreateOrderSchema.parse(req.body);      // validate at boundary
    const order = await orderService.create(input, req.user);
    res.status(201).json({ data: order });
  } catch (err) { next(err); }
});

// service: business rules, transactions, orchestration
class OrderService {
  async create(input: CreateOrderInput, user: User) {
    // authorization, invariants, pricing rules live here
    return this.orderRepo.create({ ...input, userId: user.id });
  }
}

// repository: the ONLY layer that speaks SQL/ORM
class OrderRepository {
  create(data: NewOrder) { return db.order.create({ data }); }
}
```

Why it matters: locking strategy, caching, and query shape become swappable inside the repository without touching business logic; services stay testable without a DB.

## Input validation at the boundary

Every external input (body, query, params, headers you rely on) passes schema validation before business logic:

```ts
import { z } from 'zod';

const CreateOrderSchema = z.object({
  items: z.array(z.object({
    productId: z.string().uuid(),
    quantity: z.number().int().positive().max(1000),
  })).min(1).max(100),
  couponCode: z.string().trim().max(64).optional(),
});
```

Rules:
- Whitelist, don't blacklist — parse into a typed object, discard unknown keys.
- Enforce max lengths and max array sizes (unbounded arrays are a DoS vector and a DB fan-out bomb).
- Coerce and normalize (trim, lowercase emails) at this layer only.

## Centralized error handling

One error middleware; typed application errors; never leak internals:

```ts
class AppError extends Error {
  constructor(public status: number, public code: string, message: string) {
    super(message);
  }
}

app.use((err, req, res, next) => {
  if (err instanceof z.ZodError)
    return res.status(400).json({ error: { code: 'VALIDATION', details: err.flatten() } });
  if (err instanceof AppError)
    return res.status(err.status).json({ error: { code: err.code, message: err.message } });

  logger.error({ err, requestId: req.id }, 'unhandled error');
  res.status(500).json({ error: { code: 'INTERNAL', message: 'Internal error' } });
});
```

- 5xx responses never include stack traces, SQL, or internal messages.
- Every response carries a `requestId` echoed in logs for correlation.

## Authentication & authorization

- Deny by default: auth middleware applies to everything; public routes opt out explicitly.
- Verify JWTs with issuer/audience/expiry checks; short-lived access tokens + refresh rotation.
- Authorization is checked in the service layer against the *resource* ("is this user allowed to touch order X"), not just the route ("is this user an admin"). Route-level RBAC alone invites IDOR bugs.
- Never build SQL from user input via string concatenation — parameterized queries only, always, including in raw ORM escapes.

## Rate limiting

- Rate limit by principal (user id / API key), falling back to IP for anonymous traffic.
- Store counters in Redis when running more than one process — in-memory limiters don't survive horizontal scaling.
- Return 429 with `Retry-After`.
- Tiered limits: cheap reads get generous limits; expensive writes and auth endpoints (login, password reset) get strict ones.

## Structured logging

- JSON logs, one event per line: `logger.info({ requestId, userId, route, durationMs }, 'request completed')`.
- Log at boundaries (request in/out, external call in/out, job start/end), not every function.
- Never log secrets, tokens, passwords, or full card/document numbers.
