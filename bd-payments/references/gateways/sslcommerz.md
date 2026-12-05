# SSLCommerz — Hosted / Easy Checkout API v4 reference

> **Researched:** 2026-12-05 · **API version:** "v4" (docs header "Documentation ( Version: 4.00 )"; endpoints under `/gwprocess/v4/`) · **Docs last updated:** "May 12th, 2019" per the v4 docs header (the same page carries a later note dated 24/02/2025 on `refund_trans_id`) · **Confidence:** medium-high

**Official docs:** developer portal https://developer.sslcommerz.com/ · API reference https://developer.sslcommerz.com/doc/v4/ · sandbox registration https://developer.sslcommerz.com/registration/ · live merchant signup https://signup.sslcommerz.com/register · sandbox panel login https://sandbox.sslcommerz.com/manage/ (labelled from its page title) · official SDKs https://github.com/sslcommerz (PHP, Laravel, NodeJS `sslcommerz-lts`, Python `sslcommerz-lib`, Java, ASP.NET and others) · demo https://dummypay.publicdemo.xyz/ · hash-validation KB https://support.sslwireless.com/portal/en/kb/articles/hash-validation (could not fetch: 403 to WebFetch, JS-only page via curl)

SSLCommerz (SSL Wireless) is a payment aggregator. The merchant server creates a **session** and redirects the customer to the hosted page (`GatewayPageURL`), or opens it as a popup with Easy Checkout (`embed.min.js`). The customer pays by card, internet banking or mobile wallet (bKash, DBBL Mobile Banking/Rocket, Upay and others). SSLCommerz then POSTs an **IPN** server-to-server and redirects the browser, with a POST, to your success, fail or cancel URL. **A payment is never confirmed by the redirect or the IPN alone.** You verify the hash, then call the **Order Validation API** with `val_id`, then match `tran_id`, amount, currency and status against your DB.

Field names, endpoints and status values below come from the official v4 docs and the official SDK source. The hash algorithm comes from the official PHP and Python SDKs, and I reproduced it against the official Python README sample vector. Items marked *(unverified)* are inferred and need confirmation with SSLCommerz (integration@sslcommerz.com per the Node SDK package.json).

## Onboarding & credentials

- **Sandbox:** self-register at https://developer.sslcommerz.com/registration/ to get a sandbox `store_id` and `store_passwd`. Sandbox and live use **separate store IDs**.
- **Live:** apply at https://signup.sslcommerz.com/register. The docs say live credentials "can be collected through our managers" (KAM approval). The KYC document list is not published here, so confirm it with SSLCommerz (usually trade licence, NID, bank details, and a live site with policy pages).
- Credentials are just `store_id` (≤30) and `store_passwd` (≤30). There is no token or OAuth, and they are sent on **every** call, including **in GET query strings**. Redact `store_passwd` from HTTP client logs, APM traces and proxies.
- IPN URL: set it in the merchant panel (**Menu > My Store > IPN Settings**, per the developer portal) and/or pass `ipn_url` per session.
- Live refund APIs require your server's **public IP to be registered** with SSLCommerz.

## Environments (make the base URL configurable)

| Env | Base URL | Easy Checkout script |
|---|---|---|
| Sandbox | `https://sandbox.sslcommerz.com` | `https://sandbox.sslcommerz.com/embed.min.js` |
| Production | `https://securepay.sslcommerz.com` | `https://seamless-epay.sslcommerz.com/embed.min.js` |

- TLS 1.2+ only. Check from your server with `curl https://sandbox.sslcommerz.com/public/tls/` (expect "TLS is okay").
- Firewall rules (docs, "Common Issues"):
  - Sandbox: allow inbound TCP 80/443 from `103.26.139.87`, and outbound to it on 443.
  - Live: allow inbound from `103.26.139.81` and `103.132.153.81`, and outbound 443 to `103.26.139.148` and `103.132.153.148` (the `.26.139.x` addresses are primary; keep both pairs allowed).
- The IPN listener must use port 80 or 443 and be reachable from the internet. It cannot run on localhost; use a tunnel in development.

## Endpoints

| Purpose | Method | Path |
|---|---|---|
| Create session (initiate) | POST (form fields) | `/gwprocess/v4/api.php` |
| Order validation (by `val_id`) | GET | `/validator/api/validationserverAPI.php` |
| Transaction query by `sessionkey` | GET | `/validator/api/merchantTransIDvalidationAPI.php` |
| Transaction query by `tran_id` | GET | `/validator/api/merchantTransIDvalidationAPI.php` |
| Refund initiate | GET | `/validator/api/merchantTransIDvalidationAPI.php` |
| Refund status | GET | `/validator/api/merchantTransIDvalidationAPI.php` |
| Invoice / QR payment link (separate product) | POST | `/gwprocess/v4/invoice.php` (see `doc/v4/invoice.html`) |

The four `merchantTransIDvalidationAPI.php` operations are distinguished **only by which parameters you send** (`sessionkey` / `tran_id` / `bank_tran_id`+`refund_amount` / `refund_ref_id`). Always add `store_id`, `store_passwd` and `format=json`. The SDKs also send `v=1`, which the docs list as reserved. Caveat: the official Node SDK (`sslcommerz-lts` 1.2.0) sends every call as POST with the parameters in the query string. Use GET as documented.

## Create session — request (POST form fields)

**Required** (docs): `store_id`, `store_passwd`, `total_amount` (decimal 10,2; docs: **10.00–500000.00 BDT**), `currency` (3 chars, e.g. `BDT`, `USD`; non-BDT is converted to BDT at the current rate), `tran_id` (≤30, unique per order/attempt), `product_category`, `success_url`, `fail_url`, `cancel_url` (≤255 each), `cus_name`, `cus_email`, `cus_add1`, `cus_city`, `cus_postcode`, `cus_country`, `cus_phone`, `shipping_method`, `product_name`, `product_profile`. The docs both list `cus_add1`, `cus_city`, `cus_postcode` and `cus_country` as Mandatory and say "not mandatory but useful", so send them anyway.

- `ipn_url`: docs say "not mandatory" but strongly recommended. **Treat it as required.**
- `shipping_method`: `YES` | `NO` | `Courier` | `SSLCOMMERZ_LOGISTIC`.
  - If `YES`: `ship_name`, `ship_add1`, `ship_area`, `ship_city`, `ship_sub_city`, `ship_postcode`, `ship_country` (optional: `ship_add2`, `ship_state`).
  - If `SSLCOMMERZ_LOGISTIC` (since 2022-10-01): also `num_of_item`, `weight_of_items`, `logistic_pickup_id`, `logistic_delivery_type`, `cus_fax`, `cart`, and others.
- `product_profile`: `general` | `physical-goods` | `non-physical-goods` | `airline-tickets` | `travel-vertical` | `telecom-vertical`.
  - airline: `hours_till_departure`, `flight_type`, `pnr`, `journey_from_to`, `third_party_booking`
  - travel: `hotel_name`, `length_of_stay`, `check_in_time`, `hotel_city`
  - telecom: `product_type`, `topup_number`, `country_topup`
- EMI: `emi_option` (1/0; mandatory if EMI is enabled), `emi_max_inst_option`, `emi_selected_inst`, `emi_allow_only` (1 means card EMI only, no MFS/IB shown).
- Channel control (docs say "Do not Use!" unless you customise): `multi_card_name` (e.g. `bkash`, `upay`, `dbblmobilebanking`, `mobilebank`, `internetbank`, `visacard`, `mastercard`, `amexcard`, `othercard`), `allowed_bin` (comma-separated BINs). The docs list predates some wallets. Read current `gw` codes from the session response `desc[].gw` instead of hard-coding them.
- Reconciliation and display: `cart` (JSON array of `product`, `quantity`, `amount`; examples add `sku`, `unit_price`), `product_amount`, `vat`, `discount_amount`, `convenience_fee`.
- Passthrough: `value_a` … `value_d` (≤255, echoed back in IPN, validation and query responses). Put your internal attempt ID here, never secrets.

## Create session — response (JSON)

`status` (`SUCCESS` | `FAILED`), `failedreason`, `sessionkey` (≤50, **store it**), `GatewayPageURL` (redirect here), `gw` (gateway lists grouped by `visa`, `master`, `amex`, `othercards`, `internetbanking`, `mobilebanking`), `redirectGatewayURL`, `redirectGatewayURLFailed`, `directPaymentURLBank`, `directPaymentURLCard`, `directPaymentURL`, `storeBanner`, `storeLogo`, `desc[]` (`name`, `type`, `logo`, `gw`, `r_flag`, `redirectGatewayURL`), `is_direct_pay_enable`.
Success means `status == "SUCCESS"` **and** a non-empty `GatewayPageURL`. Otherwise show or log `failedreason`.

## IPN and browser redirects (what you receive)

The **IPN** is a server-to-server form POST (`application/x-www-form-urlencoded`) to your IPN listener, sent "prior to user return back". Fields (docs):
`tran_id`, `val_id`, `amount`, `card_type`, `store_amount`, `card_no` (masked PAN or MFS/IB reference), `bank_tran_id`, `status`, `tran_date`, `currency`, `card_issuer`, `card_brand` (`VISA`/`MASTER`/`AMEX`/`IB`/`MOBILE BANKING`), `card_issuer_country`, `card_issuer_country_code`, `store_id`, `verify_sign`, `verify_key`, `cus_fax`, `currency_type`, `currency_amount`, `currency_rate`, `base_fair`, `value_a`…`value_d`, `risk_level`, `risk_title`. The official Python README sample also contains `verify_sign_sha2`.
- IPN `status`: `VALID` (success), `FAILED` (declined by issuer), `CANCELLED` (customer cancelled), `UNATTEMPTED` (customer chose no channel), `EXPIRED` (payment timeout).
- Response body: any plain text, so return HTTP 200 quickly. Retry behaviour and timeout are **not documented** *(unverified)*. Do not rely on IPN redelivery; run reconciliation polling.

**success_url / fail_url / cancel_url** are **browser form POSTs** (official Laravel routes are `Route::post` and are CSRF-exempt). The payload is not documented in the API reference. The official PHP and Laravel success handlers read `tran_id`, `amount`, `currency`, `val_id`, `verify_sign` and `verify_key` from it and hash-verify it like an IPN, so treat it as the IPN field set *(fail/cancel payload contents unverified)*. Consequences:
- Exempt these routes from CSRF. Cross-site POST does not carry `SameSite=Lax/Strict` cookies, so do **not** depend on the user session there. Look up the order by `tran_id`.
- Anyone can forge these POSTs. **Never** mark paid from them, and do not mark failed or cancelled from an unverified fail/cancel POST either. The official Laravel sample does this, which lets an attacker cancel a pending order. Verify the hash, then validate or query.

## verify_sign hash verification (exact steps)

From the official PHP `SSLCOMMERZ_hash_verify` and Python `hash_validate_ipn`. Reproduced against the official Python README sample (store_passwd `test_testemi@ssl` gives `verify_sign` `d42fab70…f60b0`):

1. Require both `verify_sign` and `verify_key`; reject if either is missing.
2. Split `verify_key` on `,` to get the list of field names.
3. Build a map `{name: raw POSTed value}` for each listed name. Use values exactly as received after form-decoding: no trimming, keep empty strings. The official PHP code skips names absent from the POST; the Python code would throw.
4. Add `store_passwd = md5_hex(your store_passwd)` (lowercase hex).
5. Sort the keys ascending (byte/ASCII order, same as PHP `ksort` for these keys).
6. Join as `k1=v1&k2=v2&…` with no URL-encoding.
7. `md5_hex(string)` must equal `verify_sign`. Use a constant-time comparison.

`verify_sign_sha2` (not in the API docs) is the SHA-256 hex of the same string, with `store_passwd = sha256_hex(store_passwd)`. I derived this by reproducing the official Python sample value `02c0417f…3976e`. Prefer it when present, but **confirm with SSLCommerz** before relying on it exclusively *(derived, unverified by docs)*.
Notes:
- The hash only proves the POST came from someone who knows your password-derived secret. It is **not** a substitute for the Validation API.
- The official PHP SDK ships with `'verify_hash' => false`, which makes the check always pass. Turn it on.
- The docs IPN example hash does not reproduce with `testbox`/`qwerty`, so it is not a usable test vector.

## Order Validation API (mandatory before fulfilment)

`GET /validator/api/validationserverAPI.php?val_id=…&store_id=…&store_passwd=…&format=json` (`v` is reserved; the SDKs send `v=1`).
Response: `status`, `tran_date`, `tran_id`, `val_id`, `amount`, `store_amount`, `currency`, `bank_tran_id`, `card_type`, `card_no`, `card_issuer`, `card_brand`, `card_issuer_country`, `card_issuer_country_code`, `currency_type`, `currency_amount`, `currency_rate`, `base_fair`, `emi_instalment`, `emi_amount`, `emi_description`, `emi_issuer`, `discount_amount`, `discount_percentage`, `discount_remarks`, `value_a`…`value_d`, `risk_level`, `risk_title`, `APIConnect`, `validated_on`, `gw_version` (the example also shows `account_details`).
- `status`: `VALID` (success), `VALIDATED` (success, already validated before: you or your IPN handler called it earlier), `INVALID_TRANSACTION` (bad `val_id`).

**Paid only if ALL hold:**
1. HTTP 200 with parseable JSON.
2. `status ∈ {VALID, VALIDATED}`.
3. `tran_id` equals your attempt's `tran_id`.
4. For BDT orders: `currency == "BDT"` and `amount` equals your stored amount. For non-BDT orders: `currency_type` equals your currency and `currency_amount` equals your amount, because `amount` is then the BDT conversion.
5. `val_id` equals the one you received.
6. `store_id`, where present, is yours.

Compare amounts **exactly in minor units** (paisa). The official SDKs accept `abs(diff) < 1`, which is too loose. The official Laravel sample also compares against the **POSTed** amount instead of the DB amount, so a tampered amount would pass. Always compare to your DB.
`risk_level`: `0` = safe, `1` = high risk ("Please hold the service and proceed to collect customer verification documents"). Money is captured but you **must not auto-fulfil**.

## Transaction query

**By session key:** `GET …merchantTransIDvalidationAPI.php?sessionkey=…&store_id=…&store_passwd=…&format=json`
- Response: `APIConnect`, `status`, `sessionkey`, `tran_date`, `tran_id`, `val_id`, `amount`, `store_amount`, `bank_tran_id`, `card_*`, `currency_type`, `currency_amount`, `currency_rate`, `base_fair`, `emi_*`, `discount_*`, `value_a`…`value_d`, `risk_level`, `risk_title`, `validated_on`, `gw_version`.
- `status`: `VALID`, `VALIDATED`, `PENDING` ("not completed and waiting to get the status"), `FAILED`.

**By tran_id:** `GET …?tran_id=…&store_id=…&store_passwd=…&format=json`
- Response: `APIConnect`, `no_of_trans_found`, `element[]`. Each element has `val_id`, `status`, `validated_on`, `currency_type`, `currency_amount`, `currency_rate`, `tran_date`, `tran_id`, `amount`, `store_amount`, `bank_tran_id`, `card_type`, `card_no`, `card_issuer`, `card_brand`, `card_issuer_country`, `card_issuer_country_code`, `currency`, `bank_gw`, `emi_*`, `discount_*`, `value_a`…`value_d`, `risk_level`, `risk_title`, `error` (e.g. `"system error: (unable to process transaction request)"`), `gw_version`.
- **One `tran_id` can have several elements** (the docs example shows 5, four of them `VALIDATED`). This shows SSLCommerz does not enforce a single success per `tran_id`. If more than one success exists for one order, the customer was charged twice: flag the extra elements for refund.

`APIConnect` (query, validation and refund APIs): `DONE` (ok), `INVALID_REQUEST` (bad params), `FAILED` (authentication failed), `INACTIVE` (store/API user inactive).

## Refund

**Initiate:** `GET …merchantTransIDvalidationAPI.php` with:

| Param | Notes |
|---|---|
| `bank_tran_id` | Required (≤80). Taken from validation/IPN. |
| `refund_trans_id` | Required (≤30). Your unique refund ID. **New since 2025-02-24.** The official Node 1.2.0 and Python SDKs do not send it yet. |
| `refund_amount` | Required, decimal 10,2. |
| `refund_remarks` | Required (≤255). |
| `refe_id` | Optional (≤50), your reconciliation reference. |
| `store_id`, `store_passwd`, `format` | |

- Response: `APIConnect`, `bank_tran_id`, `trans_id`, `refund_ref_id` (only on successful initiation, **store it**), `status`, `errorReason`.
- `status`:
  - `success`: refund initiated.
  - `failed`: refund failed to initiate.
  - `processing`: "The refund has been initiated already", i.e. a duplicate.

**Status:** `GET …?refund_ref_id=…&store_id=…&store_passwd=…&format=json`
- Response: `APIConnect`, `bank_tran_id`, `tran_id`, `refund_ref_id`, `initiated_on`, `refunded_on`, `status`, `errorReason`.
- `status`: `refunded`, `processing`, `cancelled`. The docs' description for `cancelled` is a copy-paste error; treat it as not refunded.

Live refund calls require your registered public IP. Partial refunds are implied by `refund_amount`, but the docs do not state limits on count, window or partial amounts. **Confirm them with SSLCommerz.** There is no documented lookup by `refund_trans_id`.

## Status → adapter outcome

| Source | Value | Outcome |
|---|---|---|
| Validation | `VALID` / `VALIDATED` + all checks pass + `risk_level=0` | **SUCCEEDED** |
| Validation | `VALID` / `VALIDATED` + checks pass + `risk_level=1` | **SUCCEEDED** with `metadata.riskHold=true`. The service holds fulfilment for manual review and does not auto-ship. |
| Validation | `VALID` / `VALIDATED` but amount, currency or `tran_id` mismatch | **UNKNOWN**: security alert, manual review, never fulfil |
| Validation | `INVALID_TRANSACTION` | **UNKNOWN**: possibly forged `val_id`. Query by `tran_id` or `sessionkey`; do not mark failed from this alone. |
| IPN / query | `FAILED` | **FAILED** |
| IPN | `CANCELLED` | **CANCELLED** |
| IPN | `UNATTEMPTED` | **CANCELLED** (abandoned) |
| IPN | `EXPIRED` | **CANCELLED** (timeout/abandoned). Use FAILED instead if your domain separates the two. |
| Query | `PENDING` | **PENDING**: re-poll |
| Query by tran_id | `no_of_trans_found` 0 / no element | **PENDING** while the session may be live; afterwards **UNKNOWN**, then reconcile |
| Any | `APIConnect` ≠ `DONE`, HTTP error, timeout, unknown value | **UNKNOWN**: never assume failure |

## Error / status categories (no numeric code catalogue is published)

| Signal | Category | Action |
|---|---|---|
| Network error, timeout, HTTP 5xx, non-JSON body | transient / ambiguous | Validation and query: retry (they are reads; `VALIDATED` on retry is fine). Init: create a new attempt with a **new `tran_id`**. Refund: call refund status, or query, before re-initiating. |
| `APIConnect=FAILED` | credential | Wrong `store_id`/`store_passwd` or env mix-up (sandbox creds on live). Alert; do not loop. |
| `APIConnect=INACTIVE` | credential / config | Store or API user inactive. Contact SSLCommerz. |
| `APIConnect=INVALID_REQUEST` | validation | Bug in params. Log and fix. |
| Init `status=FAILED` + `failedreason` | config / validation | Show a generic message, log `failedreason` (missing mandatory field, amount out of range, bad credentials). |
| Refund `failed` + `errorReason`; refund IP not whitelisted | config / declined | Fix config or escalate. Do not retry blindly. |
| Refund `processing` on initiate | state conflict | Already initiated. Reconcile with refund status or the panel; do not resend with a new `refund_trans_id`. |
| IPN/query `FAILED`, element `error` text | declined | Mark FAILED, let the customer retry with a new attempt. |
| `CANCELLED` / `UNATTEMPTED` / `EXPIRED` | customer abandoned | Mark CANCELLED. |
| Hash mismatch / missing `verify_sign` | security | Reject (HTTP 200/400 with no state change), alert, still allow reconciliation via query. |
| `INVALID_TRANSACTION`, amount mismatch | ambiguous / security | Query and review manually. |

## Money-safety rules specific to SSLCommerz

1. **Order of trust:** hash check, then Validation API (or query), then your DB comparison. The IPN and success POST are only *triggers*.
2. **IPN is the primary trigger; the success redirect is the fallback.** Both paths call the same idempotent `confirm` and do a conditional state transition (`PENDING → PAID` once). `VALIDATED` from the second caller is normal.
3. **Unique `tran_id` per attempt** (≤30 chars, e.g. `ord123-a2`). Map it to the order in your DB. Never reuse it for a different amount.
4. **Amount format:** string with 2 decimals (`"1250.00"`). Store minor units and compare exactly. Respect the 10.00–500000.00 BDT range (docs) and confirm your store's limits.
5. **Multi-currency:** check `currency_type`/`currency_amount` against the order. `amount`/`store_amount` are BDT after conversion. `store_amount` is net of fees, so never compare it to the order total.
6. **risk_level=1:** captured but on hold. Fulfil only after manual verification, or refund.
7. **Reconciliation job:** for attempts still PENDING after about 15 min (session or `EXPIRED` window not documented), query by `sessionkey` and then by `tran_id` at e.g. 2 min, 15 min, 1 h and 24 h. Detect multiple successes per `tran_id`.
8. **Timeouts:** use a 30 s client timeout (the official PHP SDK uses 60 s). Never treat a validation timeout as failure.
9. **Secrets in URLs:** every GET carries `store_passwd`. Mask query strings in logs and never call these APIs from the browser or mobile app.
10. **Refund idempotency:** persist `refund_trans_id` *before* calling. On timeout, query with `refund_ref_id` if you have it, otherwise reconcile in the panel. Do not re-initiate with a new ID.

## Sandbox testing

- Test cards (docs; the API page shows exp 12/26, the invoice page 12/25, so use any future date if rejected): VISA `4111111111111111`, Mastercard `5111111111111111`, AMEX `371111111111111`, CVV `111`. Mobile/OTP: `111111` or `123456`.
- The docs examples use store `testbox` / `qwerty`. These are illustrative only; register your own sandbox store.
- Test matrix:
  - success via IPN first
  - success with the IPN blocked (redirect fallback path)
  - fail
  - cancel
  - abandon (expect `UNATTEMPTED`/`EXPIRED` via IPN or query)
  - tampered success POST (hash must fail)
  - replayed old `val_id` for a different order (`tran_id` mismatch must fail)
  - amount-mismatch
  - duplicate IPN
  - query while pending
  - refund initiate and status
  - TLS check endpoint

## Go-live checklist

1. Live store approved. Live `store_id`/`store_passwd` stored in the secret manager. Base URL switched to `securepay.sslcommerz.com` via config.
2. IPN URL set in the live panel (Menu > My Store > IPN Settings) and/or `ipn_url`. It uses HTTPS on 443 and is reachable through the firewall from the live IPs above.
3. Hash verification **enabled** (fix the SDK default `verify_hash=false`). TLS peer verification **on** (the SDKs disable it for localhost).
4. Server public IP registered with SSLCommerz for refunds. Outbound 443 to the live IPs allowed.
5. `refund_trans_id` implemented (do not rely on older SDKs).
6. Correct `product_profile` and vertical fields (needed for chargeback protection). Policy pages live on the site.
7. Reconciliation job, risk-hold workflow, alerting on hash failures, `APIConnect≠DONE` and amount mismatches.
8. One real low-value live transaction plus a refund, verified end-to-end.

## Adapter mapping (`PaymentGateway` port)

| Port method | SSLCommerz call(s) |
|---|---|
| `name()` | `"sslcommerz"` |
| `capabilities()` | `REFUND`, `PARTIAL_REFUND` *(confirm limits)*, `WEBHOOK` (IPN). **Not** `SAVED_WALLET` or `AUTH_CAPTURE`: there are no public tokenization, recurring or pre-auth docs, so ask SSLCommerz. EMI is an initiate option (`metadata.emi`), not a capability. |
| `initiate(req)` | POST `/gwprocess/v4/api.php`. Return `redirectUrl = GatewayPageURL` and `gatewayPaymentId = tran_id`. Put `sessionkey` in `metadata` (persisted). |
| `confirm(id, callbackParams)` | Verify the hash, then GET `validationserverAPI.php?val_id=…`, then apply the checks above. VALID/VALIDATED+checks → SUCCEEDED; else per mapping table. Store `val_id` and `bank_tran_id` (needed for refunds). |
| `verify(id)` | GET query by `sessionkey` (fall back to `tran_id`). Map `status` and run the same amount/currency/`tran_id` checks. Flag more than one success element. |
| `refund(req)` | GET refund initiate with `bank_tran_id`, `refund_trans_id` (= domain refund id), `refund_amount`, `refund_remarks`, `refe_id`. Returns `refund_ref_id`. `success` → PENDING (refund in progress), `failed` → FAILED, `processing` → PENDING + reconcile. |
| `refundStatus(req)` | GET `?refund_ref_id=…`: `refunded` → SUCCEEDED, `processing` → PENDING, `cancelled` → FAILED, other → UNKNOWN. |
| `parseCallback(raw)` | Form POST body from success/fail/cancel. Extract `tran_id` (≤30), `val_id`, `status`, `amount`, `currency`, `verify_sign`, `verify_key`, plus the route the POST arrived on (success/fail/cancel). Cap lengths. Never trust it without `confirm`/`verify`. |
| `parseWebhook(headers, body)` | IPN form POST: there is no header signature, so verify `verify_sign` (step list above) and throw on mismatch. Return an event `{tran_id, val_id, status}`. The service then calls `confirm` (VALID) or `verify` (others) rather than trusting the payload. |

Metadata to persist per attempt: `sessionkey`, `val_id`, `bank_tran_id`, `card_type`, `card_brand`, `risk_level`, `risk_title`, `store_amount`, `currency_type`, `currency_amount`, `refund_ref_id` (refunds).

## Sources

- https://developer.sslcommerz.com/doc/v4/: **official**, read in full (params, IPN, validation, query, refund, firewall, test cards, "Version: 4.00 / Updated: May 12th, 2019")
- https://developer.sslcommerz.com/: **official** portal (three-step flow, IPN Settings menu path, risk hold guidance)
- https://developer.sslcommerz.com/doc/v4/invoice.html: **official** (invoice/QR endpoint, test card dates); quickBankPay.html (title only)
- https://github.com/sslcommerz/SSLCommerz-PHP (`lib/SslCommerzNotification.php`, `config/config.php`, `pg_redirection/ipn.php`): **official SDK**, hash algorithm, `verify_hash` default
- https://github.com/sslcommerz/SSLCommerz-Laravel (controller, routes, CSRF middleware): **official SDK**
- https://github.com/sslcommerz/SSLCommerz-NodeJS (`api/payment-controller.js`, npm `sslcommerz-lts` 1.2.0, 2025-08-18): **official SDK**
- https://github.com/sslcommerz/SSLCommerz-Python (`sslcommerz_lib/sslcommerz.py`, README sample used as hash test vector): **official SDK**
- https://github.com/iRaziul/sslcommerz-laravel (`src/SslcommerzClient.php`): **library** cross-check (same MD5 scheme; also omits `refund_trans_id`)
- https://support.sslwireless.com/portal/en/kb/articles/hash-validation: **official KB**, could not fetch (403 to WebFetch; curl returned a JS shell with no article text), not used
