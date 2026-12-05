# Paddle Billing — merchant-of-record API reference (adapter scope)

> **Researched:** 2026-12-05 · **API version:** `Paddle-Version: 1` (OpenAPI `info.version: "1.0"`) · **Docs last updated:** not shown on pages; latest changelog entry 2026-12-01; OpenAPI spec commit 2026-10-26; SDKs node v3.13.0 / python v1.20.0 / php v1.21.0 / go v6.1.0 (all 2026-12-01) · **Confidence:** high

**Official docs:** https://developer.paddle.com/ (developer center) · https://developer.paddle.com/api-reference/overview (API reference) · https://developer.paddle.com/webhooks/about/signature-verification · https://developer.paddle.com/build/go-live-checklist/ · https://developer.paddle.com/changelog · https://sandbox-vendors.paddle.com (sandbox dashboard) · https://vendors.paddle.com (live dashboard) · https://github.com/PaddleHQ/paddle-openapi (official OpenAPI spec) · https://github.com/PaddleHQ/paddle-node-sdk (also -python-sdk, -php-sdk, -go-sdk) · https://developer.paddle.com/paddle-js/methods/paddle-checkout-open

## Overview

Paddle is a **merchant of record (MoR)**. Paddle sells to the end customer, collects and remits sales tax and VAT,
handles chargebacks, and pays you out net of fees. A Bangladesh business selling software or SaaS abroad gets
international cards, PayPal, Apple Pay and Google Pay, with no foreign merchant account.

- **Paddle Billing** is the current platform and is covered here. It has a REST API at `api.paddle.com`, Paddle.js v2,
  entities with prefixed IDs (`txn_`, `sub_`, `ctm_`, `pri_`, `adj_`, `evt_`, `ntf_`), and HMAC webhooks.
- **Paddle Classic** is the legacy platform with a different API, checkout and webhook signing. It is **not** compatible
  and not covered. If an account says "Classic", use Paddle's migration docs
  (https://developer.paddle.com/migrate/paddle-classic/learn/feature-comparison).

Source confidence: field names, enums and endpoints come from the official OpenAPI spec (PaddleHQ/paddle-openapi
`v1/openapi.yaml`) and the official docs. The BD payout details come from Paddle help pages (medium confidence).

## Onboarding, eligibility & payouts (BD sellers)

- Seller eligibility: "Paddle works with software businesses anywhere in the world" except an unsupported list.
  **Bangladesh is not on the unsupported list** (checked 2026-12-05). The list "is subject to change".
- Paddle's partner docs say only digital goods and services are supported, not physical goods. Expect domain and
  product review.
- Account verification is required before live payments (dashboard "Get started"; the `Verifications` API is
  read-only). **Each checkout domain must be approved** under My account → Settings → Website approval.
- Payouts:
  - **monthly**: created on the 1st, paid by the 15th, once the balance reaches the threshold (minimum $100)
  - methods: **bank wire or Payoneer**
  - balance currencies: USD, EUR, GBP, AUD, CAD
  - "for certain countries a $15 SWIFT fee may be applicable"
  - payout details are set in the dashboard only, not via the API
- BD customers: Paddle's supported-countries list includes Bangladesh with **USD** pricing (from a search summary of
  the supported-countries page, not deep-read).
- Inward-remittance treatment in Bangladesh (Bangladesh Bank / export proceeds, bank documentation for Payoneer or wire)
  is **not documented by Paddle**. Confirm with your bank or accountant (unverified).

## Environments / base URLs

| | Sandbox | Live |
|---|---|---|
| API | `https://sandbox-api.paddle.com` | `https://api.paddle.com` |
| Dashboard | `https://sandbox-vendors.paddle.com` | `https://vendors.paddle.com` |
| API key prefix | `pdl_sdbx_apikey_` | `pdl_live_apikey_` |
| Client-side token prefix | `test_` | `live_` |
| Paddle.js | `Paddle.Environment.set("sandbox")` | omit (live is the default) |

Sandbox and live are separate accounts with separate keys, catalogs, webhooks and secrets. Make everything config.

## Auth & headers

```
Authorization: Bearer pdl_live_apikey_...
Content-Type: application/json
Paddle-Version: 1
```
- API keys are server-side only (the API blocks browser calls). Validation regex:
  `^pdl_(live|sdbx)_apikey_[a-z\d]{26}_[a-zA-Z\d]{22}_[a-zA-Z\d]{3}$`. Legacy keys from before 2025-05-06 have no
  prefix and no permissions; replace them.
- Keys carry **permissions**, so grant the minimum. Default expiry is 90 days (max 1 year). Paddle sends
  `api_key.expiring` 7 days before expiry and `api_key.expired` after. Rotatable keys must be marked so at creation.
- Pin `Paddle-Version: 1`. Webhook destinations have their **own** version, set when the destination is created.
- The **client-side token** (frontend) can only open checkouts and preview prices and transactions.
- Response envelope: `{ "data": ..., "meta": { "request_id": "..." } }`. Log `meta.request_id`.

## Endpoints the adapter needs

| Purpose | Method + path |
|---|---|
| Create transaction | `POST /transactions` |
| Get transaction | `GET /transactions/{transaction_id}` (`?include=adjustments,adjustments_totals,customer,...`) |
| Update / cancel transaction | `PATCH /transactions/{transaction_id}` (you may set `status` to `billed` or `canceled`) |
| List transactions | `GET /transactions?id=&status=&subscription_id=&customer_id=&origin=&created_at=...` |
| Create adjustment (refund / credit) | `POST /adjustments` |
| List adjustments (refund status) | `GET /adjustments?transaction_id=&action=refund&status=&id=` |
| Get / cancel / pause / resume subscription | `GET /subscriptions/{id}`, `POST /subscriptions/{id}/cancel`, `/pause`, `/resume` |
| Update payment method | `GET /subscriptions/{id}/update-payment-method-transaction` |
| Webhook destinations / events | `GET|POST|PATCH|DELETE /notification-settings[/{id}]`, `GET /events` |
| Webhook simulator | `/simulations`, `/simulation-types` |

### Create transaction (server-side checkout)
```json
{
  "items": [ { "price_id": "pri_01...", "quantity": 1 } ],
  "customer_id": "ctm_01...", "address_id": "add_01...",
  "currency_code": "USD",
  "collection_mode": "automatic",
  "custom_data": { "order_id": "ORD123", "attempt_id": "ORD123-A2" },
  "checkout": { "url": null }
}
```
- Only `items` is required. Each item is `{price_id, quantity}`; a non-catalog item uses `price` (or a price with a
  `product`) instead.
- `checkout.url` must be an approved domain, or `null` for your default payment link.
- Response `data` contains:
  - `id` (`txn_...`), `status` (`draft` or `ready`), `custom_data`, `currency_code`, `origin`
  - `details.totals { subtotal, discount, tax, total, credit, credit_to_balance, balance, grand_total, grand_total_tax, fee, earnings, currency_code }`
  - `details.line_items[].id` (`txnitm_...`, needed for partial refunds)
  - `payments[]`
  - `checkout.url`: your payment link + `?_ptxn=txn_...`
  - `subscription_id`, `invoice_number`, `billed_at`
- To pay, open the checkout:
  - Paddle.js: `Paddle.Checkout.open({ transactionId: "txn_..." })`, or redirect to `checkout.url`
  - HTML: `data-transaction-id` on the checkout launcher
  - Alternative: the client opens a checkout with `items`, and Paddle creates the transaction. Pass `customData` and
    read `custom_data` back from the webhook.
- `payments[]` (`TransactionPaymentAttempt`) fields:
  - `payment_attempt_id`, `stored_payment_method_id`, `payment_method_id`, `amount`
  - `status`: `authorized`, `authorized_flagged`, `canceled`, `captured`, `error`, `action_required`,
    `pending_no_action_required`, `created`, `unknown`, `dropped`
  - `error_code`, `method_details`, `created_at`, `captured_at`

### Create adjustment (refund)
```json
{ "action": "refund", "type": "full", "transaction_id": "txn_01...", "reason": "customer request" }
{ "action": "refund", "type": "partial", "transaction_id": "txn_01...", "reason": "error",
  "items": [ { "item_id": "txnitm_01...", "type": "partial", "amount": "100" } ] }
```
- Required: `action`, `transaction_id`, `reason`. `type` defaults to `partial`, which requires `items`.
- Item `type`: `full` or `partial`, with `amount` for partial. Amounts include tax unless `tax_mode: "external"`.
- Response: `id` (`adj_...`), `action`, `type`, `status`, `items`, `totals { subtotal, tax, total, fee, retained_fee, earnings, currency_code }`.

## Webhooks — signature verification (the only trusted async signal besides the API)

The `Paddle-Signature` header looks like `ts=1671552777;h1=eb4d0d...`. Verify it like this:
1. Split the header on `;` and then on `=`. Collect `ts` and **every** `h1`; there can be more than one during secret
   rotation.
2. Build `signed = ts + ":" + rawBody`. Use the **raw bytes**, before any JSON parsing or re-serialisation.
3. Compute `expected = hex(HMAC_SHA256(key = endpoint_secret_key, msg = signed))`. The secret is per notification
   destination and has the prefix `pdl_ntfset_`. Get it from the dashboard (Events → Notifications → Edit
   destination) or from `GET /notification-settings/{id}` → `endpoint_secret_key`.
4. Constant-time compare `expected` with each `h1`. Reject if none matches.
5. Reject if `|now - ts| > 5 s`, the SDK default. The Node SDK bounds both directions.

SDK helpers: Node `paddle.webhooks.unmarshal(...)`, Python `Verifier().verify`, PHP `Verifier`,
Go `NewWebhookVerifier`. Optional defence in depth: an IP allowlist.
- Sandbox: 34.194.127.46, 54.234.237.108, 3.208.120.145, 44.226.236.210, 44.241.183.62, 100.20.172.113
- Live: 34.232.58.13, 34.195.105.136, 34.237.3.244, 35.155.119.135, 52.11.166.252, 34.212.5.7

Payload: `{ event_id: "evt_...", event_type: "transaction.completed", occurred_at, notification_id: "ntf_...", data: {...entity} }`.

Delivery rules:
- **Return 200 within 5 s**. Ack first, process async.
- Any non-200 or timeout triggers a retry. Sandbox makes 3 attempts in about 1 minute. Live makes up to 60 attempts
  over about 2 days (backoff `60 × n^1.1` s); then the notification is `failed`.
- **No ordering guarantee**: compare `occurred_at` and the entity's `updated_at` before applying.
- **Duplicates happen**: dedupe on `event_id`.

Relevant events:
- `transaction.created`, `.ready`, `.billed`, `.paid`, `.completed`, `.canceled`, `.past_due`, `.payment_failed`,
  `.updated`, `.revised`
- `adjustment.created`, `adjustment.updated`
- `subscription.created`, `.activated`, `.updated`, `.trialing`, `.past_due`, `.paused`, `.resumed`, `.canceled`
- `payout.created`, `payout.paid`
- `api_key.expiring`

**Forgeable**: the browser-side Paddle.js events and your success-page redirect. Never fulfil from them. Fulfil only
from a **verified webhook** or from **`GET /transactions/{id}`**, then check:
- `status ∈ {paid, completed}`
- `custom_data.attempt_id` equals the expected attempt
- `currency_code` equals the expected currency
- `details.totals.grand_total` equals the expected amount (minor units, string)

## Status → adapter outcome

| Transaction `status` | Meaning | Outcome |
|---|---|---|
| `completed` | fully paid and processed (fee and earnings are set) | **SUCCEEDED** |
| `paid` | payment captured, internal processing pending; `subscription_id`, `fee` and payout totals may still be null | **SUCCEEDED** for access. Use `completed` for accounting. `paid` is not guaranteed to be emitted before `completed`. |
| `draft` / `ready` | checkout not finished | **PENDING** (abandon after a TTL, then optionally PATCH `canceled`) |
| `billed` | invoice issued (manual collection) | **PENDING** |
| `past_due` | payment failed (dunning) or invoice overdue | **FAILED** for one-off. For subscriptions, mark past_due and keep access per policy. |
| `canceled` | cancelled | **CANCELLED** |
| `transaction.payment_failed` event | one attempt declined; the customer may retry in the same checkout | stay **PENDING**; record `payments[].error_code` |
| unknown value | — | **UNKNOWN** |

Subscription `status`: `active`, `trialing`, `past_due`, `paused`, `canceled`.
Adjustment `status`: `pending_approval` → `approved` | `rejected`; `reversed` (chargeback or credit reversal).

## Errors

The error body is `{ "error": { "type": "request_error"|"api_error", "code", "detail", "documentation_url", "errors": [{field,message}] }, "meta": { "request_id" } }`.

| Code(s) | HTTP | Category | Action |
|---|---|---|---|
| `authentication_missing`, `authentication_malformed`, `invalid_token` | 401 (unverified exact code) | credential | alert; check env/key mix-up |
| `forbidden` | 403 | config | key lacks a permission |
| `invalid_field`, `bad_request`, `invalid_json`, `transaction_price_not_found`, `transaction_*` validation | 400 | validation | fix the request |
| `transaction_default_checkout_url_not_set`, `transaction_checkout_url_domain_is_not_approved`, `transaction_checkout_not_enabled`, `paddle_billing_not_enabled`, `not_available_in_sandbox` | 4xx | config | fix the dashboard setup |
| `not_found` | 404 | validation / env mix-up | check the sandbox/live pairing |
| `conflict`, `concurrent_modification`, `transaction_immutable`, `transaction_immutable_while_processing_payment`, `transaction_invalid_status_change` | 409/4xx | state conflict | GET the entity and decide from its state |
| `adjustment_transaction_invalid_status_for_refund`, `adjustment_amount_above_remaining_allowed`, `adjustment_total_amount_above_remaining_allowed`, `adjustment_transaction_item_has_already_been_fully_adjusted`, `adjustment_transaction_without_captured_payment` | 4xx | refund rejected (validation / state) | mark the refund FAILED; re-read the adjustments |
| `adjustment_pending_refund_request` | 4xx | state conflict | an earlier refund is still `pending_approval`; wait |
| `too_many_requests` (`api_error`) | 429 | transient | honour `Retry-After`. The limit is 240 req/min per IP, with a 60 s block. |
| `internal_error`, `service_unavailable`, `temporarily_unavailable`, `bad_gateway` | 5xx | transient | exponential backoff |
| network timeout on POST | — | **ambiguous** | see the idempotency rules below |

Payment decline reasons are in `payments[].error_code`, not in the HTTP errors:
- `declined`, `declined_not_retryable`, `not_enough_balance`, `expired_card`, `blocked_card`, `fraud`
- `authentication_failed`, `invalid_payment_details`, `issuer_unavailable`, `psp_error`, `system_error`
- `canceled`, `blocked_by_policy`, `invalid_amount`, `prepaid_card_not_supported`, `transaction_not_permitted`
- `preferred_network_not_supported`, `redacted_payment_method`, `already_canceled`, `already_refunded`, `unknown`

## Refunds & subscriptions

- Refunds only apply to `completed` transactions. Live refunds are usually `pending_approval` until Paddle approves
  them. They are auto-approved if the account is verified, the amount is ≤ 400 USD-equivalent, the amount is below your
  balance, and the method is not bank transfer.
- Sandbox auto-approves refunds every 10 minutes. `approved` means money is returned to the original method (it may
  take days). `rejected` means no refund.
- Only one pending refund per transaction at a time. Adjustments are immutable.
- Credits apply only to manual-collection `billed`/`past_due` transactions. Chargebacks arrive as automatic
  `chargeback*` adjustments.
- Subscriptions are created automatically when a checkout includes recurring prices (`transaction.subscription_id`).
  Renewals create new transactions with `origin: subscription_recurring`. Manage them via the subscription endpoints.
  `management_urls` gives the customer self-service links.

## Money-safety rules (Paddle-specific)

- **Amounts are strings in the lowest denomination** ("must be a valid integer"), e.g. 10 USD = `"1000"`. Prices
  normally come from catalog `pri_` IDs, so compare the `grand_total` you receive with what you expected. Tax is
  included in `grand_total` and can vary by country, so compare against `details.totals.subtotal` or the expected
  catalog price, and log the difference.
- **There is no idempotency-key header in the OpenAPI spec.**
  - On a create-transaction timeout, an orphan `ready` transaction is harmless (nobody pays it). Create a new one, or
    `PATCH status=canceled` on the old one if you learn its ID.
  - On a refund timeout, **do not resend**. Call `GET /adjustments?transaction_id=...&action=refund` first, because a
    duplicate refund is real money.
- Bind every transaction to your attempt with `custom_data.attempt_id`, and dedupe webhooks on `event_id`.
- Keep a unique constraint on `txn_` IDs and on `adj_` IDs.
- **Renewals are new transactions**. Fulfil each `transaction.completed` by `txn_` ID, never by subscription ID alone.
- Never trust Paddle.js `checkout.completed` in the browser for fulfilment. It only tells you to show "processing" and
  poll your backend.
- Store which environment created each `txn_`. A sandbox webhook must never settle a live order; use separate secrets.

## Sandbox testing & go-live

- Sandbox cards (any future expiry, any name):
  - `4242 4242 4242 4242`: success, no 3DS
  - `4000 0038 0000 0446`: success with 3DS
  - `4000 0566 5566 5556`: Visa debit success
  - `4000 0000 0000 0002`: declined
  - `4000 0027 6000 3184`: first succeeds, later declines (dunning)
- Use the webhook **simulator** (`/simulations`) to test signature verification and subscription lifecycles.
- Go-live (official checklist):
  1. Complete account verification.
  2. Get domain approval.
  3. Set a default payment link on your domain with Paddle.js.
  4. Create a live API key with minimal permissions, and switch the server to `api.paddle.com`.
  5. Create a live client-side token (`live_`).
  6. Create **one** live notification destination with the right events, and use its new secret.
  7. Remove `Paddle.Environment.set("sandbox")`.
  8. Add payout details.
  9. Make a small real purchase, then refund it.

## Adapter mapping (`paddle`)

| Port method | Paddle call |
|---|---|
| `name()` | `"paddle"` |
| `capabilities()` | `{REFUND, PARTIAL_REFUND, WEBHOOK, RECURRING (subscriptions)}` (saved cards exist for subscriptions; map to SAVED_WALLET only if your port treats it generically). No AUTH_CAPTURE. Paddle is the MoR, so tax is handled. |
| `initiate(req)` | `POST /transactions {items, custom_data:{attempt_id}, customer_id?}` → `gatewayPaymentId = data.id`, `redirectUrl = data.checkout.url` (or return `transactionId` for Paddle.js) |
| `confirm(id, params)` | No execute step. Same as `verify(id)`. The success page only triggers a verify or poll. |
| `verify(id)` | `GET /transactions/{id}` → map status, check `custom_data`, `currency_code` and `details.totals` |
| `refund(req)` | `POST /adjustments {action:"refund", type, transaction_id, reason, items?}` → PENDING (`pending_approval`) or SUCCEEDED (`approved`) |
| `refundStatus(req)` | `GET /adjustments?id=adj_...` (or `transaction_id=`) → `approved`→SUCCEEDED, `rejected`→FAILED, `pending_approval`→PENDING, `reversed`→UNKNOWN (review) |
| `parseCallback(raw)` | Read `_ptxn` or your own return token. Treat it as a hint only. |
| `parseWebhook(h, body)` | Verify `Paddle-Signature` (HMAC-SHA256, raw body, 5 s tolerance; throw if invalid). Map `event_type` plus `data` to a WebhookEvent `{eventId: event_id, occurredAt, entityId: data.id, status}`. Re-fetch the entity if order matters. |

## Sources

- https://github.com/PaddleHQ/paddle-openapi (`v1/openapi.yaml`, commit 2026-10-26) — official; endpoints, enums,
  schemas, servers, refund rules
- https://developer.paddle.com/webhooks/about/signature-verification — official
- https://developer.paddle.com/webhooks/about/respond-to-webhooks — official (retries, IPs, ordering)
- https://developer.paddle.com/api-reference/about/versioning — official
- https://developer.paddle.com/api-reference/about/authentication — official
- https://developer.paddle.com/api-reference/about/errors and https://developer.paddle.com/errors/overview — official
- https://developer.paddle.com/api-reference/about/rate-limiting — official
- https://developer.paddle.com/api-reference/transactions/overview, https://developer.paddle.com/api-reference/adjustments/overview — official
- https://developer.paddle.com/build/transactions/create-transaction-adjustments — official (refund approval rules)
- https://developer.paddle.com/build/transactions/pass-transaction-checkout — official
- https://developer.paddle.com/webhooks/transactions/transaction-paid/ — official (paid vs completed)
- https://developer.paddle.com/concepts/payment-methods/credit-debit-card — official (test cards)
- https://developer.paddle.com/build/go-live-checklist/ — official
- https://developer.paddle.com/changelog — official (latest entry 2026-12-01)
- https://www.paddle.com/help/start/intro-to-paddle/which-countries-are-supported-by-paddle — official help (seller eligibility)
- https://www.paddle.com/help/manage/get-paid/when-and-how-do-i-get-paid — official help (payouts; summarised via search, not deep-read)
- https://github.com/PaddleHQ/paddle-node-sdk `src/notifications/helpers/webhooks-validator.ts` — official SDK (5 s tolerance, constant-time compare)
