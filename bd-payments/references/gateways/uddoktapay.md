# UddoktaPay — self-hosted payment automation API reference

> **Researched:** 2026-12-05 · **API version:** unversioned (endpoint names `checkout-v2` and legacy `checkout`; the refund OpenAPI block says `info.version: 1.0`) · **Docs last updated:** not shown (docs pages carry an empty "Updated at:" label) · **Confidence:** medium (create and verify: high; webhook: medium; refund: low)

**Official docs:** https://uddoktapay.readme.io/ (API reference: Create Charge, Verify Payment, Validate Webhook, Refund) · https://uddoktapay.readme.io/llms.txt (page index) · https://docs.uddoktapay.com/ (panel and admin docs: install, gateways, SMS Data, devices) · https://sandbox.uddoktapay.com (public sandbox) · https://my.uddoktapay.com (client area / licences) · https://github.com/uddoktapay (official modules; https://github.com/uddoktapay/whmcs is the best-maintained reference)

## What UddoktaPay is (read this first)

UddoktaPay is **not a licensed payment gateway or aggregator**. It is a **self-hosted PHP panel** (VPS, Docker, cPanel)
that you license once and run on your own server. The site says "New Hosted registrations are now closed". It creates
checkout pages and records payments made through three kinds of gateway:

1. **Non-API gateways** (bKash, Nagad, Rocket *Personal / Agent / Merchant* numbers). The customer sends money from
   their own wallet app to your number, then types the **TrxID** into the UddoktaPay checkout. The panel matches that
   TrxID against **SMS Data**: SMS messages that the **Paymently** Android app forwards from a phone holding your MFS
   SIM. A match against an `Approved` SMS record marks the payment `Completed`. With no match, the payment goes to
   `Pending` for manual admin approval (if Pending Payment is enabled) or shows an error.
2. **API gateways** (e.g. bKash and Nagad merchant APIs, PayPal, Stripe, Payeer). UddoktaPay acts as a front end for
   your own merchant credentials. How it verifies these is not documented.
3. **Bank gateways**: the customer submits a transaction ID and an uploaded proof for manual review.

The homepage states **"Personal Automation will be removed from 1 January 2027"**, so plan for the non-API path to
disappear.

## Risk model — what it means for money safety

| Risk | Why | Mitigation |
|---|---|---|
| **The verify API is only as trustworthy as your panel's database.** | `COMPLETED` means the panel decided it was paid: by SMS match, by admin approval, or by a manual status edit. The docs warn that "Changing the status manually bypasses normal verification workflows". | Harden the panel: separate host, 2FA and least-privilege staff roles, patched install. Audit-log status changes. |
| **Forged or fake SMS → a fake "payment"** | Approved SMS Data auto-completes matching TrxIDs. The docs warn "Never approve SMS Data without verification", and fraudulent records lead to unauthorised approvals. "Balance Verification" flags suspicious SMS. | Keep the auto-approve rules strict. Review `Awaiting Review` and "Balance verify mismatch" items before approving. Reconcile against the MFS statement daily. |
| **Device / SIM compromise** | Whoever holds the phone or its QR login controls what is "received". | Use a dedicated phone, one SIM per device, physical security. Never share the QR code or credentials. |
| **Device offline** | SMS is not forwarded, so the payment stays Pending or shows "Transaction not found". | Keep Pending Payment enabled. Model Pending as **PENDING**, never as paid. |
| **Admin approves the wrong Pending payment** | A human decides. | Fulfil only on `COMPLETED`. Require a second reviewer for large amounts. |
| **No chargeback or refund rails on non-API gateways** | Money sits in a personal or agent wallet. "Manual Refund" only updates the record. | Refund out-of-band (send money back) and record it. The adapter refund returns UNKNOWN/manual. |
| **Webhook auth is a plain shared key** | The IPN carries `RT-UDDOKTAPAY-API-KEY`, the **same key used for your API calls**. There is no HMAC over the body and no timestamp. | Always re-verify through the API. Use a key with only the `payment:verify` ability for IPN checks if possible. Compare in constant time. HTTPS only. |
| **MFS terms** | Collecting business payments on *personal* wallets may breach MFS provider terms (unverified, check with the provider). | Prefer merchant-API gateways for real businesses. |

Bottom line: treat UddoktaPay `COMPLETED` as "the merchant's own back office says paid". For high-value or regulated
use, prefer a licensed gateway (bKash PGW, SSLCommerz, PortPos) and use UddoktaPay only as a convenience channel with
daily reconciliation.

## Onboarding & credentials

- Buy a licence (one-time; tiers by number of domains) and install it on your server: see docs.uddoktapay.com
  Installation.
- API key: **Brand Settings → API Settings → New api key**. Set:
  - a name
  - abilities: `payment:checkout`, `payment:verify`, `payment:refund`
  - an optional expiry and active flag

  The key is shown **only once**. There is no regenerate: create a new key and delete the old. "Show API Endpoints" in
  the same screen lists your instance's URLs. Keys live per brand (multi-brand installs); whether a key is scoped to one
  brand is not stated.
- Configure gateways (Gateways), devices (MFS Automation → Devices, Paymently app via QR) and the Cron Job
  (System Settings).

## Environments / base URLs

| Env | Base URL |
|---|---|
| Sandbox (vendor-hosted) | `https://sandbox.uddoktapay.com` with the public sandbox key from the API Information page (shared and public, never use in prod) |
| Production | **your own install**, e.g. `https://pay.your-domain.com` |

All endpoints are `{base}/api/<name>`. The official WHMCS module normalises any configured URL to end at `/api`. Make
the base URL and the key per-environment config.

## Auth

```
Content-Type: application/json
Accept: application/json
RT-UDDOKTAPAY-API-KEY: <api key>
```
There is no signing and no token exchange. The official module uses a 30 s timeout and SSL verification on.

## Endpoints (all POST, JSON)

| Purpose | Path |
|---|---|
| Create charge (current) | `/api/checkout-v2` |
| Create charge (legacy v1) | `/api/checkout` (all fields mandatory; no `return_type`) |
| Verify payment | `/api/verify-payment` |
| Refund payment | `/api/refund-payment` |

### Create charge — `/api/checkout-v2`
Request:
- `full_name`*, `email`*, `amount`* (string), `metadata`* (object, e.g. `{"order_id":"50","attempt_id":"..."}`)
- `redirect_url`*: the docs call it the base URL from which success, failure and cancel URLs are derived
- `cancel_url`*
- `return_type` (`"POST"` default or `"GET"`): how `invoice_id` comes back to your redirect
- `webhook_url` (IPN)

`*` = required.

Response: `{ "status": true, "message": "Payment Url", "payment_url": "https://.../payment/<hash>" }`. On error:
`{ "status": false, "message": "..." }`. There is **no invoice_id in the create response**. You first learn
`invoice_id` from the redirect or the IPN, so bind your attempt via `metadata`.

### Verify payment — `/api/verify-payment`
- Request: `{ "invoice_id": "Erm9wzjM0FBwjSYT0QVb" }`. It can be called at any time.
- Response fields:
  - `full_name`, `email`
  - `amount`, `fee`, `charged_amount` (strings, e.g. "100.00")
  - `invoice_id`, `metadata` (your object echoed back)
  - `payment_method` (`bkash`, Rocket, Nagad, Upay, Bank, ...)
  - `sender_number`, `transaction_id` (the MFS TrxID)
  - `date` (`"2023-01-07 14:00:50"`, no timezone given)
  - `status`: `COMPLETED` | `PENDING` | `ERROR`
- Error: `{ "status": "ERROR", "message": "..." }`.

### Refund — `/api/refund-payment` (low confidence)
- Request (all required strings): `transaction_id`, `payment_method`, `amount`, `product_name`, `reason`.
- The OpenAPI spec defines **no response fields**: the 200 and 400 responses are both `{}`.
- Per the panel docs, a "Refund Through Gateway" works **only for API gateways that support refunds**. Otherwise use
  Manual Refund. Leaving the amount blank in the panel gives a full refund; the API requires an amount.

## Redirect / IPN flow

1. `initiate` → POST `checkout-v2` with `metadata.attempt_id`, then redirect to `payment_url`.
2. The customer pays (TrxID entry or an API gateway). UddoktaPay sends the browser to your redirect with `invoice_id`
   (POST body or GET query, per `return_type`). It sends `cancel_url` on cancel. **Both are forgeable.**
3. The IPN is a POST of JSON to `webhook_url`. Its body has the same fields as the verify response. Its only auth is the
   `RT-UDDOKTAPAY-API-KEY` header equal to your key; on mismatch, respond 401. Retry behaviour is **not documented**.
4. **Before marking paid**, call `verify-payment(invoice_id)` server-side. The official WHMCS module does exactly this,
   even after the header check. Then require all of:
   - `status == "COMPLETED"`
   - `metadata.attempt_id` (or order id) equals the attempt you are settling
   - `amount` ≥ the expected amount, with an exact match preferred
   - currency is implicitly BDT for MFS (there is no currency field), so reject non-BDT orders
   - **`transaction_id` never used before** (unique constraint). WHMCS checks this as "transaction already processed".
5. Respond 200 to the IPN after recording it. Handle duplicates idempotently (unique `invoice_id` and `transaction_id`).

## Status → adapter outcome

| Source | Value | Outcome |
|---|---|---|
| verify `status` | `COMPLETED` (+ all checks pass) | **SUCCEEDED** |
| verify `status` | `COMPLETED` but amount low, metadata mismatch, or TrxID reused | **UNKNOWN**: manual review, do not fulfil |
| verify `status` | `PENDING` (awaiting SMS or admin approval) | **PENDING**: re-verify on a schedule and on the IPN |
| verify `status` | `ERROR` / `status:"ERROR"` body | **UNKNOWN** if the invoice should exist; FAILED only after the reconcile window |
| redirect to `cancel_url` | — | **CANCELLED** (still verify once; a late payment can arrive) |
| panel `Initiated` (not exposed by verify) | customer has not submitted a TrxID | PENDING → EXPIRED by the reconciler |

There is no explicit FAILED or REJECTED value in the API. Admin rejection exists in the panel, but its API
representation is not documented (unverified).

## Errors

The API has no published error-code list. Map by HTTP status and body:

| Signal | Category | Action |
|---|---|---|
| create `status:false` + `message` | validation / config | log `message`, fix the request; do not loop |
| HTTP 401/403 or a key error message | credential | the key is expired, inactive or lacks an ability; alert ops |
| HTTP 5xx, connection error, timeout on create | transient | new attempt (new `metadata.attempt_id`); an orphan checkout is harmless |
| timeout or 5xx on verify | ambiguous | retry verify with backoff; never mark FAILED |
| verify `ERROR` | ambiguous | recheck; manual review |
| refund 400 `{}` | unknown | there is no detail in the API, so check the panel |

The WHMCS module's internal codes are module-side only, **not API codes**, but they are useful UX categories:
`cancelled`, `irs` (invalid response), `tau` (transaction already used), `lpa` (paid amount less than required), `pfv`
(pending verification), `sww` (something went wrong).

## Refunds & recurring

- Capabilities: `REFUND`/`PARTIAL_REFUND` only for API gateways with refund support. There is **no refund-status
  endpoint**. On non-API gateways, refunds are manual and out-of-band.
- Recurring, subscriptions and saved wallets are not supported in the API.

## Money-safety rules (UddoktaPay-specific)

- `amount` is a decimal **string** in major units (BDT). Format exactly 2 dp from integer paisa.
- Idempotency: there is no gateway idempotency key. Put your `attempt_id` in `metadata`, and keep unique constraints on
  `invoice_id` and on `(payment_method, transaction_id)`.
- Never trust the redirect `invoice_id` alone. Verify, and check `metadata` binds it to *this* attempt, so an attacker
  cannot replay another order's paid invoice.
- `PENDING` can last hours (a human approves it), so do not hold stock forever. Use a reconciler with backoff
  (1 min, 5 min, 30 min, 2 h, 24 h), then manual review.
- Keep the API key out of the browser. If an IPN carries a wrong key, log it as a security event.
- Validate `base_url` at config load (HTTPS only) so a typo cannot send the key elsewhere.

## Sandbox testing & go-live

1. Sandbox: `https://sandbox.uddoktapay.com` with the published sandbox key. It is shared with everyone, so use it only
   for wiring tests.
2. Test each path:
   - COMPLETED
   - PENDING then later approved
   - cancel
   - IPN with a wrong header (expect 401)
   - IPN replay (expect idempotent)
   - reused TrxID
   - underpayment
   - verify timeout
3. Go live:
   - Install and harden your own panel. Create a production key with minimal abilities and an expiry.
   - Configure gateways and the Paymently device. Test one real small payment per MFS. Enable Pending Payment.
   - Set up a daily reconciliation of MFS statements against COMPLETED payments.
   - Plan for the removal of Personal Automation on 2027-01-01.

## Adapter mapping (`uddoktapay`)

| Port method | Call |
|---|---|
| `name()` | `"uddoktapay"` |
| `capabilities()` | `{WEBHOOK}`, plus `REFUND`/`PARTIAL_REFUND` only if configured for API gateways (flag). No SAVED_WALLET, AUTH_CAPTURE or RECURRING. |
| `initiate(req)` | POST `/api/checkout-v2` → `redirectUrl = payment_url`. `gatewayPaymentId` is unknown until the callback, so key the attempt by `metadata.attempt_id`. |
| `confirm(id, params)` | `verify(invoice_id from params)` + metadata binding |
| `verify(id)` | POST `/api/verify-payment {invoice_id}` → map the status as above |
| `refund(req)` | POST `/api/refund-payment` → PENDING/UNKNOWN (the response has no schema); confirm in the panel |
| `refundStatus(req)` | Not available → UNKNOWN (manual) |
| `parseCallback(raw)` | Read `invoice_id` from the POST or GET (per `return_type`); cancel route → CANCELLED hint |
| `parseWebhook(h, body)` | Constant-time compare `RT-UDDOKTAPAY-API-KEY` (401 if bad); parse JSON (400 if invalid). Return `invoice_id` as a hint, then `verify()`. |

## Sources

- https://uddoktapay.readme.io/reference/create-charge-api-guideline — official (checkout-v2)
- https://uddoktapay.readme.io/reference/create-charge-api-v1-guideline — official (legacy `/api/checkout`)
- https://uddoktapay.readme.io/reference/verify-payment-api-guideline — official
- https://uddoktapay.readme.io/reference/validate-webhook.md — official
- https://uddoktapay.readme.io/reference/refund-payment.md — official OpenAPI (info.version 1.0)
- https://uddoktapay.readme.io/reference/api-information.md and https://uddoktapay.readme.io/llms.txt — official
- https://docs.uddoktapay.com/ (Introduction), /sms-data, /devices, /payments, /gateways, /brand-settings/api — official panel docs
- https://uddoktapay.com — official (self-hosted licence, hosted sign-ups closed, Personal Automation removal date)
- https://github.com/uddoktapay/whmcs — official module: `UddoktaPayAPI.php`, `BasePaymentHandler.php`,
  `Enums/PaymentStatus.php`, `Enums/ErrorCode.php`
- https://github.com/uddoktapay (repo list incl. PHPLibrary, LaravelSDK) — official
