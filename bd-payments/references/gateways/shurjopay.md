# shurjoPay — REST API reference (v2)

> **Researched:** 2026-12-05 · **API version:** `2.0` ("shurjoPay Online Payment API Integration Guide, Version 2.0, April 2023"; the official Python SDK calls it "version-2.1"; URL paths are unversioned) · **Docs last updated:** RESTful API page "Mon, 17-April-2023", IPN page "Tue, 02-May-2023"; Google-Doc guide title page "April 2023" but contains examples dated 2025-11-26 · **Confidence:** medium

**Official docs:** Developer portal https://shurjopay.com.bd/frontend-developers/frontend-developers-page · REST API https://shurjopay.com.bd/frontend-developers/direct-integration-with-api · IPN https://shurjopay.com.bd/frontend-developers/ipn-setup · Sandbox / how-to https://shurjopay.com.bd/frontend-developers/integration-howto · FAQ https://shurjopay.com.bd/frontend-developers/faq · Integration guide (Google Doc) https://docs.google.com/document/d/19J4HE0j873nBJqcN-uRBYYAa_qBA3p1XSY-jy2fwvEE/edit · Postman https://documenter.getpostman.com/view/18694290/2sA35K1L55 and https://documenter.getpostman.com/view/6335853/U16dS8ig · Official SDKs https://github.com/shurjopay-plugins (e.g. `sp-plugin-php`, `sp-plugin-python`, `sp-plugin-nodejs`, `sp-plugin-typescript`)

shurjoPay (shurjoMukhi Ltd) is a Bangladeshi PSO aggregator (cards, bKash, Nagad, Rocket, banks).
Model: **get_token** → **secret-pay** (create checkout) → redirect to `checkout_url` → customer
returns to `return_url`/`cancel_url` with `?order_id=<sp_order_id>` → **verification** decides.
Only three public APIs exist: token, checkout, verification.

**Source confidence:** Endpoints, fields and `sp_code` table are from shurjoPay's own guide and
developer site (high), but the official sources contradict each other on token lifetime, prefix length,
and field spellings (noted inline). Refunds, IPN authentication and test instruments are not documented
`(unverified)`. Cross-checked against official SDKs (PHP, Python, Node, TypeScript, usage examples)
and one third-party adapter (OwnPay).

## Onboarding & credentials

| Credential | Notes |
|---|---|
| `username` / `password` | Store API credentials, emailed after onboarding. Changeable in the merchant portal. |
| `prefix` | Order-id prefix issued by shurjoPay; distinguishes a merchant's stores. Guide: ≤ 3 chars; FAQ: ≤ 5 chars — use what shurjoPay issues. Sandbox: `NOK`. |
| `store_id` | **Not configured** — returned by `get_token`; echo it into secret-pay. |

- Register via the merchant portal or a key customer manager; up to 4 stores per merchant.
- Guide lists "Merchant Domain" and "Merchant IP" among credentials → IP/domain registration may be
  required for live `(unverified)`. Live credentials: contact shurjoPay business team.

## Environments (configurable base URL)

| Env | API base | Hosted checkout host |
|---|---|---|
| Sandbox | `https://sandbox.shurjopayment.com` | `sandbox.securepay.shurjopayment.com` |
| Live | `https://engine.shurjopayment.com` | `securepay.shurjopayment.com` |

Paths: `/api/get_token`, `/api/secret-pay`, `/api/verification` (all POST). Sandbox tokens never work
on live and vice versa (FAQ). Legacy `/api/payment-status` (same body as verification) appears in the
old Postman collection and Node/Python SDKs but **not** in current docs → don't depend on it.

## Auth — token

`POST {base}/api/get_token`, JSON `{ "username": "...", "password": "..." }`.

Response: `token`, `token_type` (`Bearer`), `store_id` (int), `execute_url` (= secret-pay URL, "Obsolete"),
`sp_code` (`"200"` on success in all samples; site text says 1000), `message` (guide sample spells it
`massage`), `token_create_time` (e.g. `2023-03-06 01:21:28pm`), `expires_in`.

Lifetime: docs and FAQ say **15 minutes**; samples show `expires_in` 900 (live) and 3600 (sandbox).
Cache per environment: `ttl = min(expires_in, 900) − 60 s`; on `sp_code 1064` (Unauthorized)
invalidate and re-auth **once**. Subsequent calls send `Authorization: Bearer <token>`.

## Create payment — `POST {base}/api/secret-pay`

Headers: `Authorization: Bearer <token>`, `Content-Type: application/json` (multipart/form-data also accepted).

| Field | Req | Notes |
|---|---|---|
| `token` | M | Same token, also in body |
| `store_id` | M | From token response |
| `prefix` | M | Issued prefix |
| `return_url`, `cancel_url` | M | See callback section; SDKs set both to the same URL |
| `amount` | M | float |
| `order_id` | M | **Your** unique order id (comes back as `customer_order_id`) |
| `currency` | M | `BDT` or `USD` only |
| `customer_name` (≤200), `customer_phone` (≥ 9 digits), `customer_address` (≤250), `customer_city` (≤15) | M | Customer |
| `client_ip` | M | Guide: "Merchant Server IP"; site: customer IP. SDKs differ — send the customer IP if you have it `(unverified)` |
| `customer_email` | O (site: M) | Receipt email |
| `customer_post_code` / `customer_postcode`, `customer_state`, `customer_country` | O | Both postcode spellings appear in official samples |
| `discount_amount`, `disc_percent` | O | Leave unset unless you want shurjoPay to apply discounts |
| `shipping_address`, `shipping_city`, `shipping_country`, `received_person_name`, `shipping_phone_number` | O | E-commerce extras |
| `value1`–`value4` | O | Free strings, echoed in verification |

Response: `checkout_url`, `amount`, `currency`, `sp_order_id` (shurjoPay id — **store it**),
`customer_order_id`, `customer_*`, `client_ip`, `intent` (`sale`), `transactionStatus` (`Initiated`).
No `checkout_url` ⇒ failure; error body `{ "sp_code": "...", "sp_massage"/"message": "..." }`.

## Callback / return (forgeable)

- Customer is redirected to `return_url` (or `cancel_url`) with **`order_id=<sp_order_id>`** in the query
  string (FAQ: return_url must accept **GET**; guide says "post back" — accept both GET and POST).
- No status parameter is sent → the outcome is **only** known from verification.
- shurjoPay appends `?order_id=…` naively; a `return_url` that already has a query string can yield
  `…?status=success?order_id=…` (worked around in OwnPay's adapter) → use a **query-less** return URL
  and encode your context in the path `(third-party observation)`.
- Reject callbacks whose `order_id` doesn't match an `sp_order_id` you stored; cap length (≤128).

## Verify payment — `POST {base}/api/verification`

Headers: `Authorization: Bearer <token>`, `Content-Type: application/json`. Body `{ "order_id": "<sp_order_id>" }`.
Response is a **JSON array**; use element `[0]`. Fields: `id`, `order_id` (sp), `customer_order_id`
(yours), `invoice_no`, `currency`, `amount`, `payable_amount`, `discount_amount`, `disc_percent`,
`recived_amount`/`received_amount`, `usd_amt`, `usd_rate`, `is_verify`, `bank_trx_id`, `bank_status`,
`sp_code`, `sp_message` (+ legacy `sp_massage`), `transaction_status`, `method` (e.g. `bKash`, `Nagad`),
`card_holder_name`, `card_number`, `phone_no`, `name`, `email`, `address`, `city`, `value1`–`value4`, `date_time`.

**Field drift across official samples** — parse tolerantly: `sp_message`/`sp_massage`,
`recived_amount`/`received_amount`, `discount_amount`/`discsount_amount`; amounts as `"10.0000"` strings
or numbers; `sp_code` string or int. Parse money as decimal, never float.

Paid only if **all** hold:
1. HTTP 200, array non-empty, `[0].order_id` == stored `sp_order_id`.
2. `sp_code == 1000` (string or int) — the guide says check `sp_code` (and `sp_message` `Success`) before updating your DB.
3. `customer_order_id` == your `order_id` (guide: "needs to be validated with your system database").
4. `currency` == sent currency; `amount` == sent amount (decimal compare). If you used discounts,
   also check `payable_amount`. Mismatch → `PENDING_VERIFICATION` + manual review.

Do not use `transaction_status` (null on a success sample, `Cancelled` on a cancel sample) or
`is_verify` (0 on success samples) as the primary signal.

## sp_code / HTTP codes → category → outcome (guide §6)

| Code | Meaning | Category | Outcome on verify |
|---|---|---|---|
| 1000 | Success | — | `SUCCEEDED` (after checks) |
| 1001 | Transaction failed (declined by bank) | declined | `FAILED` |
| 1002 | Cancelled by customer | customer abandoned | `CANCELLED` |
| 1003 | Credentials mismatch (card/user) | declined | `FAILED` |
| 1004 | Session expired | customer abandoned | `CANCELLED` (or `EXPIRED`) |
| 1005 | Channel unavailable | transient (channel) | `FAILED`; customer may retry with a new order |
| 1006 / 1007 | OTP / PIN mismatch | declined | `FAILED` |
| 1008 / 1009 | Insufficient balance / limit crossed | declined | `FAILED` |
| 1010 | Currency error (only BDT/USD) | validation | — (create fails) |
| 1011 | Order id / store id invalid | validation | `UNKNOWN` if you just created it; else bug |
| 1012 | EMI not available | config | — |
| 1061 | Duplicate transaction | state conflict | verify existing order; never re-create blindly |
| 1062 / 1063 | Param missing / method not found | validation / config | fix request |
| 1064 | Unauthorized (username, password, URL or token) | credential | re-auth once, then alert |
| 1065 | Channel timeout | ambiguous | `UNKNOWN` → recheck with backoff |
| 1066 | Order not initiated | ambiguous | `PENDING` within window, then `EXPIRED` after reconcile |
| 1067 | Transaction declined | declined | `FAILED` |
| 1068 | Transaction initiated | — | `PENDING` |
| HTTP 204 | Unable to process payment request | transient/ambiguous | retry create with a new `order_id` |
| HTTP 404 | Endpoint not found | config | check base URL/path |
| HTTP 406 | "Please check the amount..!" | validation | fix amount |
| other / non-JSON / timeout | — | ambiguous | `UNKNOWN` → recheck 30 s, 2 min, 15 min, 1 h |

## Refunds, recurring, tokenization

- **No refund API** in any official source (site states only 3 APIs) → refunds via merchant portal /
  support `(unverified)`. Adapter: `refund`/`refundStatus` → `UnsupportedOperation`.
- **EMI** is mentioned (request types "EMI payment", code 1012) but no request fields are documented `(unverified)`.
- Recurring / saved wallets / auth-capture: not documented → unsupported.

## IPN (webhook)

Merchant exposes an endpoint that receives a **POST containing the shurjoPay order id** (example
`https://[merchant]/payment-status-update?order_id=XXXX`); registration of the URL is via shurjoPay
`(unverified how)`. Purpose: deferred updates for pending payments / lost browser sessions. **No
signature** is documented → treat as a trigger: dedupe, look up the attempt by `sp_order_id`, call
verification, update from that response only.

## Money-safety rules (shurjoPay-specific)

- `order_id` (yours): unique per **attempt**; keep it separate from the cart/order id
  (e.g. `<orderId>-<attemptNo>`). `sp_order_id` is generated by shurjoPay (`<prefix><uniqid>`) —
  it is the only key for verification; persist it before redirecting.
- Create timeout: don't retry the same `order_id` (1061 risk); mark the attempt `FAILED`/`UNKNOWN` and
  start a new attempt — no `checkout_url` reached the customer, so no money moved.
- Amount: send 2-decimal values; responses use 4 decimals (`"10.0000"`). Don't send discount fields
  unless intended — they change `payable_amount`.
- Timeouts: none documented (SDKs use unlimited) — use ~30 s.
- Token is also inside the hosted `checkout_url` query — don't log full checkout URLs.
- Same `return_url` for success and cancel is fine — the outcome comes only from verification.

## Sandbox & go-live

- Sandbox (published on shurjopay.com.bd and in SDK samples): base `https://sandbox.shurjopayment.com`,
  username `sp_sandbox`, password `pyyk97hu&6u6`, prefix `NOK`. No test card/MFS numbers are published
  (sandbox checkout uses dummy flows `(unverified)`).
- Go-live: onboard as merchant → receive live username/password/prefix by email → switch base to
  `https://engine.shurjopayment.com` → register IPN endpoint and (possibly) server IP/domain → run a
  small live payment, verify, reconcile against merchant portal.
- Checklist: token cache per env; credentials only in secret store; query-less return URL; callback
  handlers idempotent; reconciler for `PENDING`/`UNKNOWN` attempts.

## Adapter mapping (port → shurjoPay)

| Port method | shurjoPay |
|---|---|
| `name()` | `"shurjopay"` |
| `capabilities()` | `{WEBHOOK}` (IPN as verify-trigger only). No `REFUND`, `PARTIAL_REFUND`, `SAVED_WALLET`, `AUTH_CAPTURE`. |
| `initiate` | token (cached) → `POST /api/secret-pay` → `redirectUrl = checkout_url`, `gatewayPaymentId = sp_order_id`; metadata `customer_order_id`. |
| `confirm` | No execute step: `confirm = verify(sp_order_id)` after checking callback `order_id` matches. |
| `verify` | `POST /api/verification {order_id: sp_order_id}` → `[0]` → table above; `gatewayTransactionId = bank_trx_id`. |
| `refund` / `refundStatus` | `UnsupportedOperation` (manual). |
| `parseCallback` | Read `order_id` from query (fallback form body); no status in callback → `{gatewayPaymentId}` only. |
| `parseWebhook` | Read `order_id` from query/body → event that triggers `verify()`; no signature to check. |

Gateway extras in `metadata`: `sp_order_id`, `customer_order_id`, `invoice_no`, `bank_trx_id`, `method`, `value1`–`value4`.

## Sources

- Official guide: https://docs.google.com/document/d/19J4HE0j873nBJqcN-uRBYYAa_qBA3p1XSY-jy2fwvEE/edit (read via text export)
- Official site: https://shurjopay.com.bd/frontend-developers/direct-integration-with-api,
  https://shurjopay.com.bd/frontend-developers/ipn-setup, https://shurjopay.com.bd/frontend-developers/integration-howto,
  https://shurjopay.com.bd/frontend-developers/faq, https://shurjopay.com.bd/frontend-developers/frontend-developers-page
- Official Postman: https://documenter.getpostman.com/view/18694290/2sA35K1L55, https://documenter.getpostman.com/view/6335853/U16dS8ig
- Official SDKs: https://github.com/shurjopay-plugins/.github (profile README),
  https://github.com/shurjopay-plugins/sp-plugin-php (`src/Shurjopay.php`, `src/PaymentRequest.php`, env samples),
  https://github.com/shurjopay-plugins/sp-plugin-python (`shurjopay_plugin.py`, `models.py`, `utils.py`, `tests/sample_message/*.json`),
  https://github.com/shurjopay-plugins/sp-plugin-nodejs (`index.js`, v0.12.1),
  https://github.com/shurjopay-plugins/sp-plugin-typescript (`lib/shurjoPay.ts`),
  https://github.com/shurjopay-plugins/sp-plugin-usage-examples (`django-app-python-plugin/shurjopay/views.py`, `php-app-php-plugin/return.php`)
- Library (third-party): https://github.com/own-pay/OwnPay `modules/gateways/shurjopay/ShurjopayGateway.php`
- Not found: any refund endpoint or IPN signature scheme (official site, guide, SDKs, web search).
