# aamarPay — hosted checkout API reference (JSON)

> **Researched:** 2026-12-05 · **API version:** unversioned (no version string on Initiate; Search path is `/api/v1/trxcheck/`; readme.io docs project version `3.0`) · **Docs last updated:** Initiate Payment (JSON) page 2025-07-15, Search Transaction page 2024-05-30 (readme.io `updatedAt` metadata) · **Confidence:** medium

**Official docs:** API reference https://aamarpay.readme.io/reference/overview · Initiate (JSON) https://aamarpay.readme.io/reference/initiate-payment-json · Search Transaction https://aamarpay.readme.io/reference/search-transaction · IPN https://aamarpay.readme.io/reference/instant-payment-notification · Sandbox credentials https://aamarpay.readme.io/reference/sandbox-credentials-1 · Common issues https://aamarpay.readme.io/reference/common-issues · Postman https://documenter.getpostman.com/view/24645929/2s9XxvSEFa · Official GitHub samples https://github.com/aamarpay-dev · Site https://aamarpay.com · https://aamarpay.dev (could not fetch — DNS did not resolve)

aamarPay is a Bangladesh Bank–licensed PSO aggregator (cards, MFS such as bKash/Nagad, wallets).
Model: server-to-server **initiate** → redirect the customer to `payment_url` → aamarPay **POSTs**
the result to your `success_url` / `fail_url` → you **verify server-side with Search Transaction**.
There is no token/execute step and no public refund API.

**Source confidence:** Endpoints, request fields, redirect payload, Search response and `status_code`
values come from the official readme.io docs and Postman collection (high). Error handling, refunds,
IPN signing and cancel-URL payload are **not** documented — items marked `(unverified)`.
Cross-checked against official samples (`aamarpay-dev/aamarPay-cURL-PHP`, `-laravel`, `-nodejs`,
`-Android-Library`) and two third-party adapters (OwnPay, khalequzzaman17 WHMCS module).

## Onboarding & credentials

| Credential | Notes |
|---|---|
| `store_id` | Merchant ID ("Store ID"). Sandbox: `aamarpaytest`. |
| `signature_key` | Secret authentication key. Sent **in the request body/query** on every call. Treat as a secret. |

- Live credentials: email support@aamarpay.com; integration help: integration@aamarpay.com.
- Live mode uses "live credentials associated with your new signature key" — sandbox key never works live.
- IPN listener URL is given to aamarPay technical support during onboarding (no self-serve setting documented).

## Environments (make the base URL configurable)

| Env | Base | Initiate (JSON) | Search Transaction |
|---|---|---|---|
| Sandbox | `https://sandbox.aamarpay.com` | `/jsonpost.php` | `/api/v1/trxcheck/request.php` |
| Live | `https://secure.aamarpay.com` | `/jsonpost.php` | `/api/v1/trxcheck/request.php` |

Legacy form-post initiate also exists: `POST /index.php` (same fields, form-data). Prefer JSON.
"Invalid Store ID" with correct credentials = **wrong base URL for those credentials** (official Common Issues).
Some official samples use `http://` for Search — always use `https://`. The cURL sample disables
`CURLOPT_SSL_VERIFYPEER` — never copy that.

## Auth

No token. `store_id` + `signature_key` go in the JSON body (Initiate) or the query string (Search).
Consequences: never call aamarPay from a browser/mobile client (the official Android library embeds
the key in the app — do not do that in production); **mask the Search URL in logs** (the key is in it).

## Initiate payment — `POST {base}/jsonpost.php`

Header `Content-Type: application/json`.

| Field | Req | Notes |
|---|---|---|
| `store_id`, `signature_key` | Y | credentials |
| `tran_id` | Y | Merchant's unique id per payment, **max 32 chars** |
| `amount` | Y | Decimal, digits + `.` only, no symbols/commas (e.g. `"10.00"`) |
| `currency` | Y | Uppercase, `BDT` or `USD` |
| `desc` | Y | Description |
| `cus_name`, `cus_email`, `cus_phone` | Y | Customer |
| `success_url`, `fail_url`, `cancel_url` | Y | aamarPay POSTs to success/fail; cancel returns the customer |
| `type` | Y | Always `"json"` |
| `cus_add1`, `cus_add2`, `cus_city`, `cus_state`, `cus_postcode`, `cus_country` | N | Address (`cus_postcode` appears in samples, not in the param table) |
| `opt_a` … `opt_d` | N | Echoed back in the callback payload |

Success response: `{ "result": "true", "payment_url": "https://sandbox.aamarpay.com/paynow.php?track=AAM..." }`
→ redirect the customer to `payment_url`. Anything without `result == "true"` + `payment_url` is a
failure; the error body is a JSON object of messages whose keys are not documented (official Node
sample just concatenates all values) `(unverified shape)`. The sandbox can return the plain text
`Invalid Store ID` (checked by the official Android library).

## Redirect / callback (browser-borne — forgeable)

aamarPay sends the customer back with an HTTP **POST** (form) to `success_url` or `fail_url`. Frameworks
with CSRF protection must exempt these routes (official Common Issues: Laravel 419), and cross-site
POST may drop `SameSite=Lax` session cookies — do not rely on the session; key off `mer_txnid`.

Documented redirect fields: `pay_status` (`Successful`/`Failed`/`Expired`), `status_code`,
`mer_txnid` (your `tran_id`), `pg_txnid` / `epw_txnid` (aamarPay id, `AAM...`), `store_id`,
`merchant_id`, `amount`, `amount_original`, `store_amount`, `currency`, `currency_merchant`,
`convertion_rate` (sic), `pay_time`, `bank_txn`, `card_type`, `card_number` (masked), `card_holder`,
`reason`, `pg_error_code_details`, `pg_card_risklevel`, `pg_service_charge_bdt`, `opt_a`–`opt_d`, …

`cancel_url` payload is not documented `(unverified)` — put your attempt reference in the
`cancel_url` path (e.g. `/pay/aamarpay/cancel/<tran_id>`) and still verify, because a customer can
pay and then hit cancel.

**Never mark paid from the POST body.** Anyone can POST `pay_status=Successful`. The docs say:
"It is preferred that in your success endpoint, you utilize our search transaction API." Do it always.

## Search Transaction (verify) — `GET {base}/api/v1/trxcheck/request.php`

Query: `request_id=<tran_id>&store_id=<id>&signature_key=<key>&type=json` (all mandatory;
`request_id` is **your** `tran_id`, not `pg_txnid`).

Response fields (official sample): `pg_txnid`, `mer_txnid`, `store_id`, `merchant_id`, `amount`,
`amount_bdt`, `amount_currency`, `currency`, `currency_merchant`, `convertion_rate`, `pay_status`,
`status_code`, `status_title`, `error_code`, `error_title`, `bank_trxid`, `approval_code`,
`payment_processor` (e.g. `bKash`), `payment_type`, `cardnumber`, `date`, `date_processed`,
`rec_amount`, `processing_ratio`, `processing_charge`, `risk_title`, `risk_level`, `cus_*`, `ship_*`,
`opt_a`–`opt_d`, `verify_status`, `checkout_status`, `call_type`, `email_send`, `doc_recived`.

Paid only if **all** hold:
1. HTTP 200 and body parses as JSON object.
2. `mer_txnid` == the `tran_id` you stored; `store_id` == your store.
3. `status_code == "2"` **and** `pay_status == "Successful"` (both checked by the official docs callout
   and by both third-party adapters).
4. `amount` equals the stored amount (compare as decimals) and `currency_merchant` == the currency you sent.
   A mismatch → `PENDING_VERIFICATION` + manual review, not auto-fail (fee/conversion configs may
   change amounts `(unverified)`).

Ignore `verify_status` / `checkout_status` / `error_code` for the paid decision — the official sample
shows `status_code "2"` alongside `verify_status "PENDING"`, `checkout_status "Not-Paid-Yet"`.
Response for an unknown `request_id` is not documented `(unverified)` → treat as `UNKNOWN`.

## Status values → adapter outcome

| `status_code` | `pay_status` | Meaning (official) | Outcome |
|---|---|---|---|
| `0` | — | Initiated | `PENDING` |
| `2` | `Successful` | Successful | `SUCCEEDED` (after the checks above) |
| `3` | `Expired` | Expired | `FAILED` (service may record `EXPIRED`) |
| `7` | `Failed` | Failed | `FAILED` |
| other / missing / non-JSON | — | — | `UNKNOWN` |

Customer cancel has no documented `status_code`; if Search still shows `0` after the cancel redirect →
`CANCELLED` once a reconcile window passes (re-check before closing).

## Error handling (no official code list published)

| Situation | Category | Action |
|---|---|---|
| Timeout / connection error / HTTP 5xx on Initiate | transient | Do not reuse blindly: abandon that `tran_id`, retry with a **new** `tran_id` (customer never got a URL, so no money moved). |
| Timeout / 5xx on Search | ambiguous | Keep `PENDING_VERIFICATION`, re-query on a backoff (30 s, 2 min, 15 min, 1 h). |
| `Invalid Store ID` | credential / config | Wrong base URL ↔ credentials pairing; alert ops, no retry loop. |
| Initiate `result` ≠ `"true"` with messages | validation | Log masked body; fix request (missing field, `tran_id` > 32 chars, bad amount/currency). |
| `status_code 7` (+ `reason`, `pg_error_code_details`, `error_title`) | declined | `FAILED`; show a generic message. |
| `status_code 3` | customer abandoned | `FAILED`/`EXPIRED`; allow a new attempt. |
| Search unparseable / unknown `request_id` | ambiguous | `UNKNOWN` → recheck; never assume failure. |

## Refunds, recurring, tokenization

- **Refund API: none documented** in the official reference. Refunds go through aamarPay
  support/merchant panel `(unverified)`. Adapter: `refund`/`refundStatus` → `UnsupportedOperation`;
  record manual refunds in your ledger with the aamarPay reference.
- **Recurring / saved cards / tokenization / auth-capture:** not documented → unsupported.

## IPN (webhook)

Configured by aamarPay support. HTTP POST to your listener, **only for successful payments**; payload
matches the Search response shape. Docs say messages are "signed by aamarPay", but the signing method
/ header is **not documented** `(unverified)` → treat IPN as an unauthenticated **trigger**: dedupe on
`mer_txnid`, then call Search and decide from that. Content-Type (JSON vs form) `(unverified)` — accept both.

## Money-safety rules (aamarPay-specific)

- `tran_id`: unique per **attempt**, ≤ 32 chars, URL-safe (e.g. `<prefix>-<attemptId>`). Never reuse a
  `tran_id` across attempts; duplicate-id behaviour is undocumented.
- Amount: format with exactly 2 decimals, `.` separator; never floats. Store the exact string sent.
- Currency: pin to `BDT` unless USD is contractually enabled; USD payments are converted
  (`convertion_rate`, `amount` vs `amount_original` differ) — verify against `currency_merchant`.
- Timeouts: none documented (official samples use `CURLOPT_TIMEOUT => 0` = infinite — don't). Use ~30 s.
- Callback handlers must be idempotent: success POST, IPN and reconciler can all arrive; use the
  conditional state transition from `adapter-architecture.md`.
- Official Laravel sample comment: 10 BDT is the minimum for the card option to show `(sample comment)`.

## Sandbox & go-live

- Sandbox (published by aamarPay): base `https://sandbox.aamarpay.com`, `store_id=aamarpaytest`,
  `signature_key=dbb74894e82415a2f7ff0ec3a97e4183`. No test card/wallet numbers are published.
- Go-live: get live `store_id` + new `signature_key` from support@aamarpay.com → switch base URL to
  `https://secure.aamarpay.com` (both Initiate and Search) → register IPN URL with support → run a
  small live payment end-to-end, verify via Search, reconcile with the merchant panel.
- Checklist: HTTPS callbacks; CSRF exemption only on the three callback routes; signature key only in
  secret store; Search URL masked in logs; reconciler for `PENDING_VERIFICATION`/`0` statuses.

## Adapter mapping (port → aamarPay)

| Port method | aamarPay |
|---|---|
| `name()` | `"aamarpay"` |
| `capabilities()` | `{WEBHOOK}` (IPN as verify-trigger only). No `REFUND`, `PARTIAL_REFUND`, `SAVED_WALLET`, `AUTH_CAPTURE`. |
| `initiate` | `POST /jsonpost.php` → `redirectUrl = payment_url`; `gatewayPaymentId = tran_id` (`pg_txnid` is only known after callback/Search). |
| `confirm` | No execute step: `confirm = verify(tran_id)`; store `pg_txnid`, `bank_trxid` as `gatewayTransactionId`/metadata. |
| `verify` | `GET /api/v1/trxcheck/request.php?request_id=<tran_id>…&type=json` → status table above. |
| `refund` / `refundStatus` | `UnsupportedOperation` (manual refunds). |
| `parseCallback` | Parse form POST: `mer_txnid` (required, ≤ 32), `pg_txnid`, `pay_status`, `status_code`, `amount`, `currency`; result is a **hint** only; cancel route takes `tran_id` from the path. |
| `parseWebhook` | Parse IPN body → `{tran_id: mer_txnid}` event; cannot verify signature (undocumented) → always followed by `verify()`. |

Gateway extras in `metadata`: `pg_txnid`, `bank_trxid`, `payment_processor`, `payment_type`, `card_type`, `opt_a`–`opt_d`.

## Sources

- Official: https://aamarpay.readme.io/llms.txt (index), and pages `overview`, `initiate-payment-json`,
  `initiate-payment-form-data`, `search-transaction`, `instant-payment-notification`, `common-issues`,
  `sandbox-credentials-1`, `security-and-compliance`, `sample-code` under https://aamarpay.readme.io/reference/ (read as `.md`)
- Official: Postman collection https://documenter.getpostman.com/view/24645929/2s9XxvSEFa
- Official samples: https://github.com/aamarpay-dev/aamarPay-cURL-PHP (`process.php`, `success.php`),
  https://github.com/aamarpay-dev/aamarPay-laravel (`paymentController.php`),
  https://github.com/aamarpay-dev/aamarPay-nodejs (`server.js`),
  https://github.com/aamarpay-dev/aamarPay-Android-Library (`AamarPay.java`, `PgwHome.java`, `Retrofit/*`)
- Library (third-party): https://github.com/own-pay/OwnPay `modules/gateways/aamarpay/AamarpayGateway.php`;
  https://github.com/khalequzzaman17/aamarpay (WHMCS callback verification logic)
- Could not fetch: https://aamarpay.dev (DNS failure). No refund API found in official docs or web search.
