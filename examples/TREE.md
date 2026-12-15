# Example: what the tree looks like

A small app — accounts with credits, orders, and a payment webhook — traced end to end. This is
`.agent-memory/TREE.md` after a session that followed [`AGENTS.md`](../AGENTS.md) v2. Names are made
up; the shape is the point.

---

## 1. Flows

Two flows, each read top-down: **entry → gate → config → logic → schema → side effects**.

```text
[Flow: Create order]
 └─ POST /api/orders                       server/routes/orders.ts        (export: createOrderRoute)
     ├─ Gate    requireVerifiedUser        server/auth/middleware.ts      (JWT → user doc, 401 if unverified)
     │          rateLimit(20/min, user)    server/auth/rateLimit.ts
     ├─ Config  STRIPE_SECRET_KEY          server (never in client bundle)
     │          CORS allow app.example.com server/index.ts
     │          ORDERS_SDK_TIMEOUT_MS=10000 server/orders/create.ts
     ├─ Logic   reserveCredit(userId, amt) server/orders/reserve.ts     (throws INSUFFICIENT_CREDIT)
     │          createOrder(input)         server/orders/create.ts
     ├─ Schema  users/{uid}                read/write: creditBalance, status
     │          orders/{orderId}           write: userId, amount, status, createdAt
     └─ Effects sendReceiptMail()          server/mail/receipt.ts         (queued, non-blocking)

[Flow: Payment webhook]
 └─ POST /webhooks/pg                      server/routes/webhooks.ts      (export: pgWebhook)
     ├─ Gate    verifyPgSignature(rawBody) server/payments/signature.ts    (HMAC-SHA256, 400 on mismatch)
     │          — no user session: identity comes from the order, not a JWT
     ├─ Config  PG_WEBHOOK_SECRET          server only; signing scheme PG v2
     │          raw body preserved (no json() before verify)  server/routes/webhooks.ts
     ├─ Logic   settleOrder(orderId)       server/orders/settle.ts        (idempotent on eventId)
     ├─ Schema  orders/{orderId}           write: status → paid, paidAt
     │          users/{uid}                write: creditBalance (+/-), lastOrderId
     │          payments/{eventId}         write: raw payload, processedAt
     └─ Effects sendReceiptMail() · emit `order.paid` to server/events/bus.ts
```

Why it earns its keep: the webhook path looks like it needs `requireVerifiedUser` and does not — its
identity is the signed payload, and its body must stay raw until the signature is checked. Both facts
are exactly what an agent gets wrong from code alone, and two lines in the tree prevent it.

## 2. File index (excerpt)

```text
server/routes/orders.ts     POST /api/orders, GET /api/orders/:id  → orders/*, auth/*
server/routes/webhooks.ts   POST /webhooks/pg                      → payments/signature, orders/settle
server/orders/reserve.ts    reserveCredit(userId, amt) → { ok, balance } | throws
server/orders/settle.ts     settleOrder(orderId, eventId) → idempotent settlement
server/auth/middleware.ts   requireVerifiedUser, attachUser       (used by routes/orders, routes/me)
server/mail/receipt.ts      sendReceiptMail(order) → queued job   (called by create.ts, settle.ts)
```

## 3. Config, secrets & external contracts (index 4)

The index that catches "the code is right, the key name is wrong".

```text
STRIPE_SECRET_KEY        server only            server/orders/create.ts      client bundle: absent (checked)
STRIPE_PUBLISHABLE_KEY   client, public         web/checkout.ts             safe to expose
CORS_ALLOWED_ORIGINS     app.example.com        server/index.ts             no wildcard
PG_WEBHOOK_SECRET        server only            server/payments/signature.ts
PG_WEBHOOK_PATH          /webhooks/pg           PG console registration     must match exactly
ORDERS_SDK_TIMEOUT_MS    10000                  server/orders/create.ts     Retry-After on 429
```

## 4. HISTORY.md — active entries only

```text
2026-12-15  Renamed users.credit → users.creditBalance
            why: credits were confused with a separate marketing balance
            nodes: Flow "Create order", Flow "Payment webhook", Schema users, Config none
            cleanup: removed migration shim, old serializer key, one unused index
            supersedes: 2026-12-14 entry "credits are integers"

2026-12-11  Added PG webhook flow
            why: provider switched to server-side settlement
            nodes: Flow "Payment webhook", Config PG_WEBHOOK_SECRET, Schema payments, orders.status = paid
```

Index 6 means an entry a later change made untrue is gone in the same commit — the log never holds
two versions of the truth.

## 5. Phase 0 in a real change: the premise was wrong

> **Request:** "Add `STRIPE_API_KEY` to the client config so checkout can call the API directly."

Before editing, the tree and the code are checked:

- **Premise:** no key by that name exists — it is `STRIPE_PUBLISHABLE_KEY` (client) and
  `STRIPE_SECRET_KEY` (server). Reported instead of guessed.
- **Counter-opinion:** calling the payment API from the client exposes the secret key in the bundle and
  moves amount control to the browser. Server-side `createOrder()` is already there and is one call.
- **Blast radius:** `web/checkout.ts`, `POST /api/orders`, `orders/{orderId}` writes, the webhook's
  idempotency on `eventId`, and the receipt mailer.

Result: the client change was not made. The ask became "checkout shows the order total before the
redirect", which touched one file.

## 6. Index 7 in the same change: the leftover sweep

Rename `credit` → `creditBalance` and the sweep is part of the same commit:

| Found after the change | Check before deleting | Action |
| --- | --- | --- |
| `legacyCredit()` in `server/orders/reserve.ts` | `grep -rn "legacyCredit" .` → 0 hits outside its definition | delete |
| serializer key `credit` in `server/api/serialize.ts` | no client reads `credit` any more (checked SDK + web) | delete key |
| `CREATE INDEX users_credit_idx` in `db/migrations/` | new query plan uses `creditBalance` only | new migration drops it |
| `orders.status = 'crediting'` | no writer, no reader in code or dashboards | remove from allowed states |
| old history entry "credits are integers" | untrue after the change | archive, do not keep active |
| column `users.credit` (live data) | **stop** — destructive | list for the owner, confirm, then drop |

## 7. Phase 3 in the same change: the report

```text
[Verified Live / E2E]
- POST /api/orders with 12 credits, amount 5 → 201, users/{uid}.creditBalance 12 → 7, orders/{id}.status=pending
- Replayed webhook eventId evt_88 (2nd POST) → 200 idempotent, no second credit change
- GET /api/orders/:id on the new order → 200, serializer without `credit`

[Static / Build Only]
- tsc --noEmit clean · eslint 0 errors · unit suite 41/41 (not runtime proof)

[Unverified / Needs Your Check]
- Real PG sandbox webhook with a live signature not sent (no sandbox key in this session)
- Credit refund path on `order.refunded` not exercised
- `users_credit_idx` drop migration not run against a production-sized table
```

## 8. What saved a debugging session

- The tree said `orders.status` may only be `pending | paid | refunded`; the agent's first draft wrote
  `complete`, which no reader handles. Caught before the commit, not after the support ticket.
- `reserveCredit` is listed as throwing, not returning null; the draft's `if (!credit)` was replaced
  with a try/catch that maps `INSUFFICIENT_CREDIT` to HTTP 402.
- Index 4 said `PG_WEBHOOK_SECRET` is server-only and the raw body must survive until verification;
  the draft's `app.use(express.json())` above the webhook route would have broken every signature.
- After the change, the sweep found `attachUser` had one remaining caller — a route deleted last week —
  so the middleware went with it instead of lingering as "probably used somewhere".
