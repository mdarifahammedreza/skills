---
name: bd-payments
description: Integrate Bangladeshi and BD-relevant payment gateways (bKash, Nagad, SSLCommerz, aamarPay, ShurjoPay, PortWallet, UddoktaPay, Paddle; Rocket/Upay/Tap via aggregators) into any language or framework behind one switchable payment adapter, with financial-grade idempotency and security. Use whenever the user mentions any of these gateways, BD mobile-wallet or card payments, refunds/callbacks/IPN/webhooks, sandbox validation or go-live, switching or adding a payment gateway, or wants to accept payments in Bangladesh.
---

# Bangladesh Payment Gateway Integration

This wires money movement into production code. A mistake can double-charge a customer,
ship unpaid orders, or leak credentials, so: look first, agree on a plan, then build so that
retries, timeouts and duplicate callbacks cannot change the outcome. Language-agnostic —
map concepts onto whatever the codebase already uses.

## Gateways

Each reference starts with a version header (research date, API version, docs date,
confidence) and the official documentation links. **Read only the gateway(s) in scope.**
Full version manifest: `VERSIONS.md`.

| Gateway | Type | Reference | API version (as of 2026-12-05) | Confidence | Refund API |
|---|---|---|---|---|---|
| bKash | Direct wallet | `references/gateways/bkash/` (`api-v1.2.md` or `api-v2.md`, `error-codes.md`, `go-live-checklist.md`, `adapter-notes.md`) | Tokenized Checkout v1.2.0-beta / v2 | medium | yes |
| Nagad | Direct wallet | `references/gateways/nagad.md` | `X-KM-Api-Version: v-0.2.0` (Guide v3.3, 2021) | medium | unverified |
| SSLCommerz | Aggregator (cards, banks, bKash/Nagad/Rocket/Upay…) | `references/gateways/sslcommerz.md` | v4 | medium-high | yes |
| aamarPay | Aggregator | `references/gateways/aamarpay.md` | unversioned (search `/api/v1/`) | medium | not documented |
| ShurjoPay | Aggregator | `references/gateways/shurjopay.md` | 2.0 (Apr 2023) | medium | not documented |
| PortPos (formerly PortWallet) | Aggregator | `references/gateways/portpos.md` | v2 | medium | yes (no status API) |
| UddoktaPay | Self-hosted SMS/TrxID verification panel — weaker trust model, read its risk section | `references/gateways/uddoktapay.md` | unversioned (`checkout-v2`) | medium | low confidence |
| Paddle | International merchant-of-record (Billing) | `references/gateways/paddle.md` | `Paddle-Version: 1` | high | yes (adjustments) |
| Upay | Direct wallet, partner-only docs | `references/gateways/upay.md` | V4.1.0 (May 2024 PDF) | medium | yes (bulk) |
| Rocket (DBBL) | No public merchant API → use an aggregator | `references/gateways/rocket.md` | none public | low (tech details) | — |
| TAP (Trust And Pay) | No public merchant API → use an aggregator | `references/gateways/tap.md` | none public | low | — |

Choosing: bKash + Nagad direct cover most wallet users; one aggregator (SSLCommerz, aamarPay,
ShurjoPay or PortPos) adds cards, banks, Rocket, Upay and TAP without separate integrations.
Paddle only for selling software/subscriptions abroad.

If a reference says `(unverified)` or confidence is low, confirm that detail with the official
docs or the user before relying on it — never invent fields, endpoints or codes. If the
user's credentials email/docs show a different API version than the reference header, tell
the user and follow their docs.

## Load only what the current step needs (saves tokens)

| Step | Read |
|---|---|
| Designing the module (Phase 3) | `references/adapter-architecture.md` + the gateway file's "Adapter mapping" |
| Implementing (Phase 5) | the one file in `references/lang/` for this stack, plus the gateway reference(s) above |
| Handling gateway errors | the gateway's error section/file |
| Before handover | `references/security-production.md` |
| Credentials, sandbox, validation/UAT | the gateway's onboarding / go-live section |

## Workflow: 5 phases, 2 approval gates

Phases 1–3 write no code. Explore with targeted searches (grep/glob for names, read only
relevant files or line ranges) rather than reading whole directories.

**1. Explore codebase (read-only).** Note: language/framework/versions; architecture style
and where business logic lives; any existing payment gateway or payment interface (if one
exists, new gateways implement *that*); order/checkout flow and what "paid" triggers; available
infra (HTTP client, Redis/cache, queue, scheduler, locks, secrets/config, logger, migrations,
tests); naming/folder/DI/error conventions.
Search terms: `payment|gateway|checkout|order|invoice|transaction|callback|webhook|ipn|bkash|nagad|sslcommerz|aamarpay|shurjopay|portwallet|uddoktapay|paddle|stripe`, `.env.example`, routes, DI setup.

**2. Inspect the data model.** Order/payment/transaction/refund/ledger models and migrations;
money type (flag floats), status enums, multi-tenancy; DB support for unique constraints, row
locks, transactions, JSON. Decide: extend existing tables or add new ones.

**3. Clarify, then present the plan — GATE 1.** Ask only what you couldn't find, in one
message: which gateway(s) and why (direct wallet vs aggregator); API version/credentials
status; flows needed (one-time, saved wallet/tokenized, refund, auth & capture, webhook/IPN,
subscriptions); **permission to create a separate payments module** (e.g. `payments/` with one
adapter per gateway); any risk found.
Plan contents: findings; architecture (port, adapters, service, state machine); files to
create/modify; DB migrations + unique constraints/indexes; env var names; routes + flow;
idempotency/security/failure handling; tests; open assumptions. **Stop and wait.**

**4. Revise until agreed — GATE 2.** Apply requested changes, show only what changed, repeat
until clear approval. If a change would put customer money at risk (skip server-side
verification, mark failed on timeout, secrets in frontend, trust redirect params), explain the
risk once and offer a safe alternative; keep the safe behaviour if they still insist.

**5. Implement, verify, hand over.** Order: config/secrets → migrations → port + domain types
→ gateway HTTP client (+ token manager / signer) → adapter → service + state machine → routes →
reconciler → webhook/IPN (if any) → tests. Match project conventions. Run existing
test/lint/type-check. Walk the security checklist and report each item. Hand over env vars,
migration command, sandbox test steps, what the gateway's validation/UAT will ask for. If the
plan turns out wrong mid-way, pause and tell the user before deviating materially.

**Shortcuts:** pure question → answer from references, no workflow. Debugging existing
integration → Phases 1–2, diagnose, get approval before changing payment logic. Prototype →
one compact plan message, same safety rules, list deferred production items. Choosing a
gateway → compare from the table above (direct wallet vs aggregator coverage, recurring
support, docs availability) and recommend.

## Money-safety rules (every gateway, every language)

1. **Server-side only** — gateway calls, credentials, private keys, tokens never reach browser/mobile app.
2. **Redirect/callback is a hint** — success params are forgeable; an order is paid only after a server-side verify/execute/validation call (or a signature-verified webhook followed by verify) returns success with matching amount, currency and your reference, and a transaction ID not used before.
3. **Confirm once** — atomic state transition (e.g. `REDIRECTED→EXECUTING`) before any execute/complete call.
4. **Ambiguity → verify, never blindly retry** — timeout, network error, 5xx, unknown codes → status/verify API; still unclear → `PENDING_VERIFICATION` + scheduled recheck.
5. **Idempotency at every boundary** — initiate Idempotency-Key; unique merchant reference per attempt; fulfilment once (same tx or outbox); webhook/IPN dedupe; refund status before refund retry.
6. **Exact money** — decimal/minor units, format to each gateway's string format at the boundary; amount from DB, never client.
7. **Verify signatures** — IPN hashes / webhook signatures / response signatures checked exactly as the gateway documents, with constant-time comparison.
8. **Timeouts** on every gateway call (30 s default unless the gateway specifies otherwise).
9. **Audit, don't leak** — persist masked requests/responses and state transitions; mask secrets/tokens, wallet/card → last 4.
10. **Adapter boundary** — business code depends on the payment port only, so gateways can be swapped/added without touching checkout; each attempt stores its gateway so verify/refund go to the one that took the money.

## Core flow (one-time payment, any redirect-based gateway)

```
POST /payments {orderId, gateway} + Idempotency-Key
  → attempt CREATED (amount from DB, unique reference) → adapter.initiate → REDIRECTED → return redirect URL
GET/POST callback (and/or IPN/webhook)
  → unknown reference: reject | failure/cancel: FAILED/CANCELLED (after verify if gateway says so)
  → success: REDIRECTED→EXECUTING (else return current state) → adapter.confirm (execute/validate)
      success+match → PAID → fulfilment once | declined → FAILED | ambiguous → verify → settle or PENDING_VERIFICATION
  → redirect to result page reading status from DB
Reconciler: stuck REDIRECTED/EXECUTING/PENDING_VERIFICATION → verify → settle
```

Stack not in `references/lang/`? Apply the same concepts with that ecosystem's HTTP client (timeout), exact decimal type, row-lock/conditional-update, shared cache + lock, and scheduler.
