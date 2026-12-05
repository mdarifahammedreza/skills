---
name: bkash-skill
description: Integrate bKash Payment Gateway (Tokenized Checkout v1.2.0-beta/v2) into any language or framework via a switchable payment adapter, with financial-grade idempotency and security. Use whenever the user mentions bKash, BD mobile-wallet payments, bKash refunds/agreements/callbacks/webhooks, sandbox validation or go-live, or wants to add a Bangladeshi payment gateway.
---

# bKash Payment Gateway Integration

This wires money movement into production code. A mistake can double-charge a customer,
ship unpaid orders, or leak credentials, so: look first, agree on a plan, then build so that
retries, timeouts and duplicate callbacks cannot change the outcome. Language-agnostic —
map concepts onto whatever the codebase already uses.

## Load only what the current step needs (saves tokens)

| Step | Read |
|---|---|
| Designing the module (Phase 3) | `references/adapter-architecture.md` |
| Implementing (Phase 5) | the one file in `references/lang/` for this stack, plus **one** of `references/api-v1.2.md` / `references/api-v2.md` |
| Handling bKash errors | `references/error-codes.md` |
| Before handover | `references/security-production.md` |
| Credentials, test wallets, bKash validation/UAT | `references/go-live-checklist.md` |

Don't preload everything. Exact API fields live at https://developer.bka.sh (blocks automated
fetch); if unsure of a field, ask the user to confirm — never invent fields.

## Workflow: 5 phases, 2 approval gates

Phases 1–3 write no code. Explore with targeted searches (grep/glob for names, read only
relevant files or line ranges) rather than reading whole directories.

**1. Explore codebase (read-only).** Note: language/framework/versions; architecture style
and where business logic lives; any existing payment gateway or payment interface (if one
exists, bKash implements *that*); order/checkout flow and what "paid" triggers; available
infra (HTTP client, Redis/cache, queue, scheduler, locks, secrets/config, logger, migrations,
tests); naming/folder/DI/error conventions.
Search terms: `payment|gateway|checkout|order|invoice|transaction|callback|webhook|sslcommerz|stripe|nagad`, `.env.example`, routes, DI setup.

**2. Inspect the data model.** Order/payment/transaction/refund/ledger models and migrations;
money type (flag floats), status enums, multi-tenancy; DB support for unique constraints, row
locks, transactions, JSON. Decide: extend existing tables or add new ones.

**3. Clarify, then present the plan — GATE 1.** Ask only what you couldn't find, in one
message: API version/credentials status (base URL shows v1.2.0-beta vs v2); flows needed
(one-time, saved wallet/agreement, refund, auth & capture, webhook); **permission to create a
separate payments module** (e.g. `payments/` with a `bkash` adapter); any risk found.
Plan contents: findings; architecture (port, adapter, service, state machine); files to
create/modify; DB migrations + unique constraints/indexes; env var names; routes + flow;
idempotency/security/failure handling; tests; open assumptions. **Stop and wait.**

**4. Revise until agreed — GATE 2.** Apply requested changes, show only what changed, repeat
until clear approval. If a change would put customer money at risk (skip Query, mark failed
on timeout, secrets in frontend), explain the risk once and offer a safe alternative; keep
the safe behaviour if they still insist.

**5. Implement, verify, hand over.** Order: config/secrets → migrations → port + domain types
→ bKash HTTP client + token manager → adapter → service + state machine → routes →
reconciler → webhook (if any) → tests. Match project conventions. Run existing
test/lint/type-check. Walk the security checklist and report each item. Hand over env vars,
migration command, sandbox test steps, what bKash validation will ask for. If the plan turns
out wrong mid-way, pause and tell the user before deviating materially.

**Shortcuts:** pure question → answer from references, no workflow. Debugging existing
integration → Phases 1–2, diagnose, get approval before changing payment logic. Prototype →
one compact plan message, same safety rules, list deferred production items.

## Money-safety rules (every language, every flow)

1. **Server-side only** — bKash calls, credentials, tokens never reach browser/mobile app.
2. **Callback is a hint** — `status=success` is forgeable; an order is paid only after Execute/Query returns `Completed` with matching amount, currency, invoice and a new trxID.
3. **Execute once per paymentID** — atomic `REDIRECTED→EXECUTING` transition (conditional update/row lock).
4. **Ambiguity → Query, never retry Execute** — timeout, network error, 5xx, codes 2062/2068/2117/9999/unknown → Query; still unclear → `PENDING_VERIFICATION` + scheduled recheck.
5. **Idempotency at every boundary** — initiate Idempotency-Key; unique `merchantInvoiceNumber` per attempt; fulfilment once (same tx or outbox); webhook dedupe; Refund Status before refund retry.
6. **Exact money** — decimal/minor units, `"500.00"` strings to bKash, `BDT`; amount from DB, never client.
7. **Token hygiene** — cache id_token (1 h) in shared store with lock, refresh ~10 min early, re-grant only when refresh token (28 d) dies or on auth error.
8. **30 s timeout** on every bKash call.
9. **Audit, don't leak** — persist masked requests/responses and state transitions; mask secrets/tokens, wallet → last 4.
10. **Adapter boundary** — business code depends on the payment port only, so gateways can be swapped/added without touching checkout.

## Core flow (one-time payment)

```
POST /payments {orderId, gateway} + Idempotency-Key
  → attempt CREATED (amount from DB, unique invoice) → adapter.initiate (Create) → REDIRECTED → return bkashURL
GET callback?paymentID&status
  → unknown paymentID: reject | failure/cancel: FAILED/CANCELLED, no Execute
  → success: REDIRECTED→EXECUTING (else return current state) → adapter.confirm (Execute)
      Completed+match → PAID → fulfilment once | declined → FAILED | ambiguous → verify (Query) → settle or PENDING_VERIFICATION
  → redirect to result page reading status from DB
Reconciler: stuck REDIRECTED/EXECUTING/PENDING_VERIFICATION → Query → settle
```

Stack not in `references/lang/`? Apply the same concepts with that ecosystem's HTTP client (30 s timeout), exact decimal type, row-lock/conditional-update, shared cache + lock, and scheduler.
