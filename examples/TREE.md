# Example: what the tree looks like

A small app — accounts with credits, orders, and a payment webhook — traced end to end. This is
`.agent-memory/TREE.md` after a session that followed [`AGENTS.md`](../AGENTS.md). Names are made up;
the shape is the point.

---

## 1. Flows

Two flows, each read top-down: **entry → gate → logic → schema → side effects**.

```text
[Flow: Create order]
 └─ POST /api/orders                       server/routes/orders.ts        (export: createOrderRoute)
     ├─ Gate    requireVerifiedUser        server/auth/middleware.ts      (JWT → user doc, 401 if unverified)
     │          rateLimit(20/min, user)    server/auth/rateLimit.ts
     ├─ Logic   reserveCredit(userId, amt)`server/orders/reserve.ts      (throws INSUFFICIENT_CREDIT)
     │          createOrder(input)         server/orders/create.ts
     ├─ Schema  users/{uid}                read/write: creditBalance, status
     │          orders/{orderId}           write: userId, amount, status, createdAt
     └─ Effects sendReceiptMail()          server/mail/receipt.ts         (queued, non-blocking)

[Flow: Payment webhook]
 └─ POST /webhooks/pg                      server/routes/webhooks.ts      (export: pgWebhook)
     ├─ Gate    verifyPgSignature(rawBody) server/payments/signature.ts    (HMAC, 400 on mismatch)
     │          — no user session: identity comes from the order, not a JWT
     ├─ Logic   settleOrder(orderId)       server/orders/settle.ts        (idempotent on eventId)
     ├─ Schema  orders/{orderId}           write: status → paid, paidAt
     │          users/{uid}                write: creditBalance (+/-), lastOrderId
     │          payments/{eventId}         write: raw payload, processedAt
     └─ Effects sendReceiptMail() · emit `order.paid` to server/events/bus.ts
```

Why it earns its keep: the webhook path looks like it needs `requireVerifiedUser` and does not — its
identity is the signed payload. That difference is exactly what an agent gets wrong from code alone,
and one line in the tree prevents it.

## 2. File index (excerpt)

```text
server/routes/orders.ts     POST /api/orders, GET /api/orders/:id  → orders/*, auth/*
server/routes/webhooks.ts   POST /webhooks/pg                      → payments/signature, orders/settle
server/orders/reserve.ts    reserveCredit(userId, amt) → { ok, balance } | throws
server/orders/settle.ts     settleOrder(orderId, eventId) → idempotent settlement
server/auth/middleware.ts   requireVerifiedUser, attachUser       (used by routes/orders, routes/me)
server/mail/receipt.ts      sendReceiptMail(order) → queued job   (called by create.ts, settle.ts)
```

## 3. HISTORY.md — active entries only

```text
2026-12-14  Renamed users.credit → users.creditBalance
            why: credits were confused with a separate marketing balance
            nodes: Flow "Create order", Flow "Payment webhook", Schema users
            cleanup: removed migration shim, old serializer key, one unused index

2026-12-11  Added PG webhook flow
            why: provider switched to server-side settlement
            nodes: Flow "Payment webhook", Schema payments, orders.status = paid
```

Rule 5 means an entry that a later change made untrue is gone in the same commit — the log never
holds two versions of the truth.

## 4. Rule 5 + 6 in one change

Rename `credit` → `creditBalance` and the leftover sweep is part of the same commit:

| Found after the change | Check before deleting | Action |
| --- | --- | --- |
| `legacyCredit()` in `server/orders/reserve.ts` | `grep -rn "legacyCredit" .` → 0 hits outside its definition | delete |
| serializer key `credit` in `server/api/serialize.ts` | no client reads `credit` any more (checked SDK + web) | delete key |
| `CREATE INDEX users_credit_idx` in `db/migrations/` | new query plan uses `creditBalance` only | new migration drops it |
| `orders.status = 'crediting'` | no writer, no reader in code or dashboards | remove from allowed states |
| old history entry "credits are integers" | untrue after the change | archive, do not keep active |
| column `users.credit` (live data) | **stop** — destructive | list for the owner, confirm, then drop |

## 5. What saved a debugging session

- The tree said `orders.status` may only be `pending | paid | refunded`; the agent's first draft wrote
  `complete`, which no reader handles. Caught before the commit, not after the support ticket.
- `reserveCredit` is listed as throwing, not returning null; the draft's `if (!credit)` was replaced
  with a try/catch that maps `INSUFFICIENT_CREDIT` to HTTP 402.
- After the change, the sweep found `attachUser` had one remaining caller — a route deleted last week —
  so the middleware went with it instead of lingering as "probably used somewhere".
