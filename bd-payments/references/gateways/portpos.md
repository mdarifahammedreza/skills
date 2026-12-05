# PortWallet / PortPos — Payment API v2 reference

> **Researched:** 2026-12-05 · **API version:** `v2` (path segment; docs title "PortPos Developer API v2.0.0") · **Docs last updated:** not shown (docs page only shows "Copyright © 2026 PortPos"; official WooCommerce plugin stable tag 3.0.1) · **Confidence:** medium

**Official docs:** https://developer.portpos.com/documentation-v2.php (API v2 reference) · https://developer.portpos.com/ (developer portal) · https://merchant-sandbox.portpos.com (sandbox merchant panel, keys) · https://merchant.portpos.com (live merchant panel — could not fetch, HTTP 403 to automated client) · https://myaccount.portpos.com (merchant "My Account") · https://github.com/PortWallet/php-sdk and https://github.com/PortWallet/NodeJs-SDK (official SDKs, unmaintained since 2021, still on `portwallet.com` hosts) · https://wordpress.org/plugins/portpos-for-woocommerce/ (official plugin by Portonics, current reference implementation)

**PortWallet has rebranded to PortPos.** `www.portwallet.com/...` and `developer.portwallet.com/...` now 301-redirect
to `portpos.com` / `developer.portpos.com`. The official WooCommerce plugin calls itself "PortPos (formerly PortWallet)"
and is published by Portonics Limited. Build the adapter against the **PortPos** hosts. Name it `portpos`, and keep
`portwallet` as an alias only if existing config uses it.

Source confidence: the endpoints, auth formula, request fields and IPN parameters come from the official v2 docs page.
The status semantics (ACCEPTED / REJECTED / CANCELLED) and the verification pattern come from the official WooCommerce
plugin source (v3.0.1). The full status list, the error body and the redirect parameters are **not** documented. Fields
marked `(unverified)` come from SDK fixtures or third-party code only.

## Onboarding & credentials

- Merchant account with PortPos (Portonics). Generate the **App Key** and **Secret Key** in the merchant panel:
  sandbox `merchant-sandbox.portpos.com`, live `merchant.portpos.com`. The two environments have separate key pairs.
- Docs requirement: "Only TLS Version 1.2 supported."
- KYC documents and go-live approval are not documented publicly. Confirm them with PortPos sales or support (unverified).
- Products: card, mobile banking (MFS), internet banking and EMI on one hosted page. Discount codes and EMI tenures
  are request options.

## Environments / base URLs (make all configurable)

| | Sandbox | Live |
|---|---|---|
| API base | `https://api-sandbox.portpos.com/payment/v2` | `https://api.portpos.com/payment/v2` |
| Hosted payment page | `https://ppv2.portpos.com/v2/invoice/{invoice_id}` | `https://payment.portpos.com/v2/invoice/{invoice_id}` |
| Legacy (PortWallet SDKs) | `https://api-sandbox.portwallet.com/payment/v2/` | `https://api.portwallet.com/payment/v2/` |

Prefer the `action.url` returned by Create Invoice over a URL you build yourself. The docs sample returns
`action: { type: "redirect", url: "...", payload: null, method: "GET" }`. The legacy `portwallet.com` hosts are shown
only for migration. Do not use them for new work.

## Auth (every request)

```
Authorization: Bearer base64( APP_KEY + ":" + md5( SECRET_KEY + <current unix timestamp> ) )
Content-Type: application/json
Accept: application/json
```
- The PHP reference is `"Bearer " . base64_encode(APPKEY.":".md5(SECRETKEY.time()))`. The token changes every second.
  The secret is never sent.
- Server clock skew will break auth, so keep NTP in sync. The allowed skew window is not documented.
- MD5 is weak, but this is PortPos's scheme and you cannot change it. Keep the secret server-side only.

## Endpoints

| Purpose | Method + path (relative to `/payment/v2`) |
|---|---|
| Create invoice (also with discount / EMI) | `POST /invoice` |
| Retrieve invoice | `GET /invoice/{invoice_id}` |
| IPN validate (the verify API) | `GET /invoice/ipn/{invoice_id}/{amount}` |
| Refund | `POST /invoice/refund/{invoice_id}` |
| Recurring create / retrieve / cancel | `POST /recurring`, `GET /recurring/R{invoice_id}`, `PUT /recurring/cancel/R{invoice_id}` — **legacy SDK only, not in the v2 docs (unverified)** |

The PortPos docs on Superhuman (third-party hosted) show IPN validate as `POST`. The official v2 docs, both SDKs and the
current official plugin all use **GET**.

### Create invoice — request
```json
{
  "order":   { "amount": 1000.00, "currency": "BDT", "redirect_url": "https://shop/pay/return?t=<token>",
               "ipn_url": "https://shop/pay/portpos/ipn", "reference": "ORD123-A2", "validity": 900 },
  "product": { "name": "Order #123", "description": "2 items" },
  "billing": { "customer": { "name": "...", "email": "...", "phone": "01XXXXXXXXX",
               "address": { "street": "...", "city": "Dhaka", "state": "Dhaka", "zipcode": "1212", "country": "BGD" } } },
  "customs": [ { "attempt_id": "..." } ],
  "discount": { "enable": 0, "codes": [] },
  "emi": { "enable": 0, "tenures": [] }
}
```
Constraints from the docs:
- `order.amount` is a decimal from 0.1 to 99999999, sent in **major units**. The official plugin serialises floats
  without exponent noise.
- `order.currency` is ISO 4217. `order.redirect_url` is required, 10–200 characters. `order.ipn_url` is optional, 10–200
  characters.
- `order.reference` is 1–100 characters. `order.validity` is in seconds, 60–31536000.
- `product.name` is 3–150 characters and `product.description` is 3–300 characters, both required.
- All `billing.customer` fields are required: `name` 2–50, `email` 3–50, `phone` 9–15, `street` 2–200, `city` 2–200,
  `state` 2–50, `zipcode` 3–8, `country` as ISO alpha-2 or alpha-3.
- `shipping.customer` is optional and has the same shape as billing. `customs` is optional, up to 10 key/value items.

**Response 201** is `{ "result": "success", "data": {...} }`. `data` contains:
- `invoice_id` (e.g. `85BE2D4A320E9009`) and `reference`
- `order`: `amount`, `currency`, `type`, `has_emi`, `has_discount`, `redirect_url`, `created_at`, `status` (`PENDING`)
- `product`, `billing`, `shipping`, `customs`
- `action`: `type`, `url`, `payload`, `method`

### Retrieve invoice / IPN validate — response 200
`{ result, data }`. `data` contains:
- `invoice_id`, `reference`
- `order`: `amount`, `currency`, `type`, `has_emi`, `discount_availed`, `redirect_url`, `created_at`, `status`
- `product`, `shipping`, `customs`
- `billing`:
  - `customer`
  - `payer`: `name`, `account`, `ip_address`, `user_agent`
  - `gateway`: `category`, `network`, `status`, `approve_code`, `reason`
  - `source`: `category`, `number`, `brand`, `issuer`
- `transactions[]`: `amount`, `currency`, `status`, `type` (`purchase`, `fee`, ...), `time`

**The decision field is `data.order.status`.** The official plugin reads `order.status` and falls back to a top-level
`status`.

### Refund — request / response
- Request: `{ "refund": { "amount": "500.00", "currency": "BDT" } }`. `amount` must not exceed the invoice amount. The
  docs list `currency` as optional. The SDKs also send `reference` (unverified in the v2 docs).
- The docs allow up to **5 partial refunds per transaction**.
- Response 202: `data.order { invoice, amount, currency, status: "REFUND_PENDING" }` and
  `data.refund { amount, status: "APPROVED" }`. The sample's `result` is uppercase `"SUCCESS"`, so compare it
  case-insensitively.
- There is **no documented refund-status endpoint.** Poll Retrieve invoice and look at `order.status` and
  `transactions[]` (unverified that refunds appear there).

## Redirect / IPN flow and what is forgeable

1. Create the invoice server-side and store `invoice_id` against the attempt. Redirect the customer to `action.url`.
2. **IPN** is a server-to-server `POST` to `ipn_url` with the parameters `invoice`, `amount`, `status`, `reference`.
   It fires for both successful and failed payments. It is **unsigned**, so anyone can POST it.
3. **The `redirect_url` return** carries undocumented parameters. A third-party Moodle plugin reads `status`,
   `currency` and `transaction_id` from it (unverified). Treat every return parameter as forgeable.
4. **Verify before marking paid.** Call `GET /invoice/ipn/{invoice_id}/{expected_amount}`, using the amount from **your
   DB**, never the IPN's `amount`. Then require all of the following:
   - HTTP 2xx and `result` equal to `success` (case-insensitive)
   - `data.invoice_id` equal to the stored invoice ID
   - `data.order.status` equal to `ACCEPTED`
   - `data.order.currency` equal to the expected currency
   - `abs(data.order.amount - expected) < 0.01`
5. Put a random per-attempt token in `redirect_url` (the official plugin uses a 32-hex token and compares it with
   `hash_equals`). This lets you find the order without trusting a query parameter.
6. Process the IPN and the return under a per-order lock, because both can arrive at once. Whichever arrives first
   verifies. The second sees the attempt already PAID and returns.
7. Answer the IPN with 2xx once it is handled. Return 5xx on a verify-API failure so PortPos retries. The plugin returns
   502 or 503 for retry and 400 for an unknown invoice. The PortPos retry policy itself is not documented (unverified).

## Status → adapter outcome

| `order.status` | Meaning | Outcome |
|---|---|---|
| `ACCEPTED` (+ amount/currency/invoice match) | paid | **SUCCEEDED** |
| `ACCEPTED` but amount or currency mismatch | paid the wrong amount | **UNKNOWN**: manual review. Never fulfil. The plugin puts the order on-hold. |
| `REJECTED` | declined | **FAILED** |
| `CANCELLED` | customer cancelled | **CANCELLED** |
| `PENDING` | invoice created, not paid | **PENDING**. After `validity` expires, mark it EXPIRED locally (reconciler). |
| `REFUND_PENDING` | refund requested | already-paid attempt: refund **PENDING** |
| anything else / missing | — | **UNKNOWN**: recheck and alert |

REJECTED and CANCELLED come from the official plugin's comment "PortPos v2 invoice statuses: ACCEPTED, REJECTED,
CANCELLED". Only PENDING, ACCEPTED and REFUND_PENDING appear in the docs themselves. `billing.gateway.status` (e.g.
`APPROVED`) is an inner processor field and is not the decision field.

## Errors

The docs promise JSON on every error but publish no error body. Both SDKs and the plugin read
`{ "result": "...", "error": { "cause", "explanation", "property" } }` (unverified in the docs).

| HTTP | Meaning | Category | Action |
|---|---|---|---|
| 200 / 201 / 202 | OK / created / accepted (refund) | — | parse `data` |
| 400 | bad request, validation | validation | fix the payload. Log `error.explanation` and `error.property`. Never retry as-is. |
| 401 / 403 | bad key/secret or a skewed timestamp (SDK maps both to Unauthorized) | credential | check the keys and NTP, alert ops |
| 404 | invoice not found | validation, or the wrong environment's keys | check the sandbox/live mix-up |
| 500 / other 5xx | internal service error | transient | Create: retry with a new attempt reference. Verify: retry with backoff. |
| network timeout | — | ambiguous | Create: the invoice may exist but is unpaid and harmless, so create a new one and abandon the old. Refund: **do not resend**. Retrieve the invoice and reconcile manually. |

## Refunds & recurring

- Capabilities: `REFUND` and `PARTIAL_REFUND` (max 5 per transaction).
- A refund is asynchronous: the response is 202 with `REFUND_PENDING`. Keep the local refund row in REFUND_PENDING
  until it is confirmed (via the panel or Retrieve).
- The official WooCommerce plugin **does not** call the refund API. It tells merchants to refund in the PortPos panel.
  Test the API refund in sandbox before you rely on it.
- Recurring / subscriptions exist only in the 2020–21 legacy SDKs (`/recurring`). They are not in the v2 docs, so do
  not advertise a `RECURRING` capability until PortPos confirms it.

## Money-safety rules (PortPos-specific)

- There is no idempotency key. Send a unique `order.reference` per attempt (e.g. `ORD123-A2`) and keep a unique DB
  constraint on `invoice_id`.
- Send amounts as decimal major units with 2 dp. Store minor units internally and convert at the boundary.
- Verify with **your** expected amount in the IPN-validate path. Passing the IPN's own `amount` would let a forged IPN
  confirm a cheaper payment.
- Store which environment (sandbox or live) created each invoice, and verify with that environment's keys. Never accept
  a sandbox ACCEPTED on a live order; the official plugin flags this as `SANDBOX_IN_LIVE`.
- A customer may retry and then pay an older invoice. On return, check **all** open invoices for the order. If two are
  ACCEPTED, flag it as paid twice and refund one.
- Only the latest invoice may fail the order. An old invoice's REJECTED must not fail a newer attempt.
- Timeouts: the plugin uses 45 s for API calls and 20 s for verify. Never mark FAILED on a verify error. Leave the
  attempt PENDING_VERIFICATION and let the IPN or the reconciler settle it.

## Sandbox testing & go-live

1. Get sandbox App Key and Secret from `merchant-sandbox.portpos.com` and point at `api-sandbox.portpos.com`.
2. The docs publish no test cards or wallets. Use what the sandbox payment page offers, or ask PortPos (unverified).
3. Test each path:
   - ACCEPTED, REJECTED, CANCELLED
   - customer closes the browser (IPN-only settle)
   - IPN arrives before the return
   - forged IPN with a wrong amount
   - expired `validity`
   - refund, partial refund, and a 6th partial refund (should fail)
4. Go live:
   - Swap in the live keys and the live API host.
   - Confirm that `ipn_url` is reachable over public HTTPS with TLS 1.2.
   - Remove any sandbox-only badge.
   - Run one small real payment and refund it.

## Adapter mapping (`portpos`)

| Port method | PortPos call |
|---|---|
| `name()` | `"portpos"` |
| `capabilities()` | `{REFUND, PARTIAL_REFUND, WEBHOOK}`. Optional EMI goes in metadata. No SAVED_WALLET, AUTH_CAPTURE or RECURRING. |
| `initiate(req)` | `POST /invoice` → `{ redirectUrl: data.action.url, gatewayPaymentId: data.invoice_id }` |
| `confirm(id, params)` | No execute step. Same as `verify(id)` using the stored expected amount. |
| `verify(id)` | `GET /invoice/ipn/{id}/{expectedAmount}` (or `GET /invoice/{id}`) → map `order.status` and check amount, currency and invoice |
| `refund(req)` | `POST /invoice/refund/{invoice_id}` `{refund:{amount,currency}}` → PENDING (`REFUND_PENDING`) |
| `refundStatus(req)` | No endpoint. Use `GET /invoice/{id}` and inspect it, else UNKNOWN for manual check (unverified). |
| `parseCallback(raw)` | Resolve the attempt by your own return token. Ignore the `status` query parameter. |
| `parseWebhook(h, body)` | Accept form or JSON fields `invoice` (or `invoice_id`), `amount`, `status`, `reference`. There is no signature, so the result is an *unverified hint*. Always call `verify()`. |

## Sources

- https://developer.portpos.com/documentation-v2.php — official v2 API docs (endpoints, auth, fields, IPN, refund, HTTP codes)
- https://portpos.com/ — official site, links to the developer docs and merchant panel. www.portwallet.com/en_US/developer.html and developer.portwallet.com 301 to portpos.
- https://plugins.svn.wordpress.org/portpos-for-woocommerce/trunk/ — official plugin source: readme.txt,
  `src/Api/Client.php`, `src/Order/PaymentVerifier.php`, `src/Order/StatusUpdater.php`, `src/Handlers/IpnHandler.php`,
  `src/Handlers/ReturnHandler.php`
- https://github.com/PortWallet/php-sdk and https://github.com/PortWallet/NodeJs-SDK — official legacy SDKs (endpoints,
  refund, recurring, error shape, sample response)
- https://github.com/eLearning-BS23/moodle-paygw_portwallet — third-party; shows redirect parameters and an
  anti-pattern (it trusts the redirect `status`)
- https://docs.superhuman.com/@md-zohurul-islam/portpos-public-docs — third-party-hosted PortPos notes (shows IPN
  validate as POST, which conflicts with the official docs)
