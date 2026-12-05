# Upay (UCB Fintech) — merchant payment gateway reference

> **Researched:** 2026-12-05 · **API version:** V4.1.0 (title page of Upay's merchant PDF "Upay payment gateway API doc for merchant", republished by a third party; see Sources) · **Docs last updated:** 2024-05-28 (stated in that PDF; created 2020-12-09) · **Confidence:** medium

**Official links:** no official public developer docs found. Merchant / partner enquiry: https://www.upaybd.com/partner-with-us (a lead form; nothing technical) · Home: https://www.upaybd.com/ · Help: https://www.upaybd.com/need-help

## Integration availability

| Question | Answer |
|---|---|
| Direct merchant e-commerce API? | **Yes.** A hosted-checkout REST API: auth, then payment-init, then redirect, then status query. |
| Docs public? | **Partner-only.** Upay sends the PDF during merchant onboarding. upaybd.com has no developer portal. A copy of the V4.1.0 PDF is public in a third-party GitHub repo; this file is based on that copy. |
| Official SDK? | None found. |
| Community libraries | `codeboxr/upay` (Laravel, Packagist, MIT, last push 2025-11-09). Also Upay drivers in `saagoor/takaden` (Laravel), `durrbar/payment-module`, and `irrepressible007/nexopay3` (Python). All are unofficial. |
| Via aggregators | SSLCommerz (`multi_card_name` value `upay = Upay` in the v4 docs, and an Upay logo on sslcommerz.com). shurjoPay and aamarPay both list "Upay" on their homepages. PortPos (ex-PortWallet) names no wallets. |
| **Recommended route** | Go **direct** if the merchant can get a Upay MID and whitelist a production IPv4 address. Otherwise go **via SSLCommerz, shurjoPay or aamarPay**, using that aggregator's adapter. |

## Onboarding (how a merchant gets access)

- Apply through the "Partner with us" form at upaybd.com, or through a Upay account manager. Upay then issues the API PDF, sandbox credentials, and later live credentials. *Unverified detail:* the codeboxr README only says "contact with Upay for their api documentation and sandbox access".
- **Live credentials include:** `merchant_id` (MID), `merchant_key`, `merchant_code`, plus your registered name, city and mobile. The PDF says `merchant_code` is "provided with live credentials". The PDF says `merchant_category_code` is the "Same as merchant code" (**verified in the PDF**).
- **Production IP:** production calls must come from a fixed IPv4 server address. The codeboxr README says "Upay only support IPV4 for production server", and that library binds the outgoing interface to a configured `server_ip`. *Unverified:* that this means IP whitelisting. Ask Upay.
- A third-party repo's file list mentions "Parent and Child MID & keys" in a live-credentials email, so sub-merchant (child MID) setups exist. **Unverified.** Ask Upay whether your MID is a parent or a child.

## Base URLs

| Env | Base URL | Status |
|---|---|---|
| Sandbox (UAT) | `https://uat-pg.upay.systems/` | **Verified**: printed in the V4.1.0 PDF. The host resolves and responds. |
| Production | `https://pg.upaysystem.com/` | **Unverified**: not in the PDF. Three independent libraries use it (codeboxr, durrbar, nexopay3). The host resolves. Use the URL in your live-credentials email. |

Make the base URL configurable.

## Auth

`POST <BASE_URL>/payment/merchant-auth/` **(verified)**

Request: `{ "merchant_id": "...", "merchant_key": "..." }`
Success 200: `{ "code": "MAS2001", "lang": "en", "message": "Merchant Auth Success", "data": { "merchant_id": "...", "token": "<JWT>" } }`
Failure 400: `{ "code": "MNF4002", "message": "Merchant Not Found", "lang": "en" }`

All other calls send this header: `Authorization: UPAY <token>` **(verified)**.
Token lifetime and refresh are **not documented**. Libraries fetch a new token for each request or process. Cache the token briefly, and re-auth once on a 401/403.

## Endpoints (all verified from the PDF unless noted)

| Purpose | Method | Path |
|---|---|---|
| Merchant auth | POST | `/payment/merchant-auth/` |
| Payment init | POST | `/payment/merchant-payment-init/` |
| Single payment status | GET | `/payment/single-payment-status/{txn_id}/` |
| Bulk payment status | POST | `/payment/bulk-payment-status/` |
| Bulk refund | POST | `/payment/bulk/refund/` (the PDF prints it as `<BASE_URL>/ payment/bulk/refund/` with a stray space) |

There is **no** refund-status endpoint, webhook or IPN, or signature scheme in V4.1.0.

## Payment init

Required fields: `date` (YYYY-MM-DD) · `txn_id` (max 50, alphanumeric) · `invoice_id` (max 50) · `amount` (decimal, e.g. 2050.00) · `merchant_id` · `merchant_name` · `merchant_code` · `merchant_country_code` ("BD") · `merchant_city` · `merchant_category_code` · `merchant_mobile` · `transaction_currency_code` ("BDT") · `redirect_url`.
Optional fields: `additional_info` (object), `is_cashback`, `cashback_amount`, `cashback_wallet`, `seat_count` (ticketing only).

> Discrepancy: the PDF says `transaction_currency_code: "BDT"`, but `codeboxr/upay` sends `"BD"`. Follow the PDF and confirm in sandbox. The PDF's field table also prints the redirect field as `redirect _url` (with a space); its sample JSON uses `redirect_url`.

Success 200: `code: "MPIS2002"` with `data: { session_id, txn_id, trx_id, invoice_id, merchant_id, gateway_url }`. Redirect the customer to `gateway_url`.
Failure 400: `MNF4002` (merchant not found) or `DTP4003` ("Duplicate Transaction id provided").

## Callback (browser redirect)

The PDF documents only two parameters on the redirect: `status` (`success | failed | cancelled | pending | expired`) and `invoice_id`.
The PDF's sample is `http://www.rokomari.com/checkout/redirect/&status=success&invoice_id=Upay987654321`. The parameters are appended with `&` even though the URL has no `?`.

- **The redirect is not signed (verified: no signature field exists).** Treat it only as a hint. Always confirm with Single Payment Status before marking anything paid.
- **Parse defensively.** If `redirect_url` already contains a `?`, the appended `&status=` gets parsed normally. *Suggestion, unverified:* put your own attempt reference in `redirect_url`, e.g. `https://shop.example/pay/upay/return?ref=<attemptId>`. Confirm in sandbox how Upay appends parameters.

## Server-side verification

`GET /payment/single-payment-status/{txn_id}/` **(verified)**. Query by **`txn_id`**, not by `invoice_id`. `saagoor/takaden` queries by `invoice_id`, which is only correct if both values are the same.

Success 200: `code: "PS2005"` with `data: { txn_id, trx_id, invoice_id, session_id, status, amount, merchant_name, customer_wallet, date }`.
Not found: `PNF4012` "Payment Not Found".

Bulk status: `POST { "txn_id_list": ["...", "..."] }` returns `data: [ ...same objects... ]`. Use it for reconciliation sweeps.

Mark a payment SUCCEEDED only when **all** of these hold: `status == "success"`, `txn_id` and `invoice_id` match your attempt, and `amount` equals the expected amount (compare as decimals). `irrepressible007/nexopay3` also checks the amount.

## Status mapping

| Upay `status` / code | Normalised | Notes |
|---|---|---|
| `success` (and the amount and ids match) | SUCCEEDED | `trx_id` becomes `gatewayTransactionId` |
| `success` with an amount or id mismatch | UNKNOWN | Alert. Do not fulfil the order. |
| `failed` | FAILED | |
| `cancelled` | CANCELLED | |
| `expired` | FAILED (`failureCode=EXPIRED`) | The service may move the order to the EXPIRED state |
| `pending` | PENDING | Re-query with backoff, then run a reconciliation job |
| `PNF4012` shortly after init | PENDING, then UNKNOWN | The customer may not have reached the checkout yet. It does not mean FAILED. |
| HTTP 5xx / `MSE5001` / timeout | UNKNOWN | Re-query later. Never re-initiate with a new txn_id while the old one is unresolved. |
| Any other value | UNKNOWN | Manual check |

## Refunds

`POST /payment/bulk/refund/` **(verified)**. The body is a JSON **array**: `[ { "txn_id": "...", "refund_amount": "300" }, ... ]`.
The response has `code: "MPR_200"` and `data: { success_list: [txn_id...], failed_list: [ { "<txn_id>": { "en": "...", "bn": "..." } } ] }`. The summary table prints the code as `MPR 200`, but the sample uses `MPR_200`.

The PDF shows these `failed_list` messages: "This transaction is already refunded" · "Your request is under process. Please, wait for confirmation." · "Invalid amount".

- **Partial refunds:** *unverified.* `refund_amount` is per transaction, which suggests partial refunds are possible. Whether more than one partial refund is allowed is unknown. Ask Upay.
- **No refund-status endpoint.** Map "under process" to PENDING. Do **not** re-submit a refund to "check" it. Resolve it through Upay's merchant portal or settlement report, or ask Upay for a status API.
- Send **one transaction per refund call**, so a failure always maps to the one refund you sent. Persist the refund intent before the call.

## Errors (verified codes)

| Code | Meaning |
|---|---|
| MAS2001 | Merchant auth success |
| MPIS2002 | Payment init success |
| PS2005 | Payment status found |
| MPR_200 | Refund request processed (check the success and failed lists) |
| DVE4001 | Data validation error (4xx) |
| MNF4002 | Merchant not found |
| DTP4003 | Duplicate transaction id |
| PNF4012 | Payment not found |
| MSE5001 | Middleware server error (5xx) |

The PDF's error samples use `"language"` in one place and `"lang"` in others, so read both keys.

## Money-safety notes (Upay-specific)

1. `txn_id` is your idempotency key and is unique on Upay's side (`DTP4003`). Generate it once per payment attempt and persist it **before** calling init. On a timeout during init, **query status by that txn_id**; never re-init with a new id.
2. The redirect is unauthenticated and carries only `invoice_id` and `status`. Never fulfil an order from the redirect alone.
3. There is no webhook. You need a scheduled reconciler that runs bulk-payment-status over PENDING and UNKNOWN attempts older than N minutes.
4. Production egress must come from the registered IPv4 address. Behind NAT or a serverless platform, set up a fixed egress IP first.
5. Never log `merchant_key` or the token. The amount is a decimal in BDT (not minor units), so serialize it with 2 decimals.
6. Refunds are bulk-shaped and have no status API. See above.

## Adapter mapping

| Port method | Direct Upay |
|---|---|
| `name()` | `"upay"` |
| `capabilities()` | `REFUND` (and `PARTIAL_REFUND` only after you confirm it with Upay). No `WEBHOOK`, `SAVED_WALLET` or `AUTH_CAPTURE`. |
| `initiate` | auth, then `merchant-payment-init`. Returns `redirectUrl=gateway_url` and `gatewayPaymentId=txn_id`. Put `trx_id` and `session_id` in `metadata`. |
| `confirm` | No execute step exists. Same as `verify(txn_id)`. |
| `verify` | `single-payment-status/{txn_id}/`, mapped as in the table above |
| `refund` | `bulk/refund/` with a single-element array |
| `refundStatus` | Not supported by the API. Return UNKNOWN or PENDING and raise a manual or reconciliation task. |
| `parseCallback` | Reads `status`, `invoice_id` and your own `ref`. Hint only. |
| `parseWebhook` | Not supported. Throw `NotSupported`. |

**Via an aggregator:** use that aggregator's adapter (e.g. SSLCommerz) and choose Upay as the method. For SSLCommerz, `multi_card_name=upay` restricts the gateway page; the docs mark this parameter optional ("Do not Use! If you do not customize the gateway list"). Verification and refunds then follow the aggregator's rules, not Upay's.

## What to ask Upay for (to close the gaps)

The production base URL in writing · how IP whitelisting works and how many IPs are allowed · token TTL · a webhook or IPN option and its signature scheme · a refund-status API · partial and multiple refund rules · how the redirect appends parameters when `redirect_url` has a query string · the definitive `transaction_currency_code` value · settlement report format and timing · parent vs child MID semantics.

## Sources

| URL | Type | Date seen / shown |
|---|---|---|
| https://github.com/codernayeem/payment-sms-courier-api-docs/tree/main/payment-gateways/upay (PDF "Upay payment gateway API doc for merchant V4.1.0"; only the PDF and README were read, not the credential files) | Official partner doc, republished by a third party | PDF: created 2020-12-09, updated 2024-05-28. Repo commit 2026-09-16 |
| https://github.com/codeboxrcodehub/upay (README, `config/upay.php`, `src/Managers/*.php`) and Packagist `codeboxr/upay` | Library | Last push 2025-11-09 |
| https://github.com/saagoor/takaden (`config/takaden.php`, `UpayPaymentHandler.php`) | Library | Last push 2025-01-18 |
| https://github.com/irrepressible007/nexopay3 (`apps/payments/providers/upay.py`) | Library | Read 2026-12-05 |
| https://github.com/durrbar/payment-module (`Drivers/Upay/BaseApi.php`) | Library | Read 2026-12-05 |
| https://www.upaybd.com/ and https://www.upaybd.com/partner-with-us | Official | No date shown |
| https://developer.sslcommerz.com/doc/v4/ | Aggregator (official SSLCommerz) | No date shown |
| https://sslcommerz.com/ · https://shurjopay.com.bd/ · https://aamarpay.com/ · https://portpos.com/ | Aggregator homepages (official) | Footers: SSLCommerz none, aamarPay ©2015–2023, PortPos ©2026 |
