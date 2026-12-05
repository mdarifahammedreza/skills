# Nagad Online Payment Gateway: checkout API reference

> **Researched:** 2026-12-05 · **API version:** `v-0.2.0` (`X-KM-Api-Version` header; `v-3.0.1` adds sender fee) · Nagad Online Payment API Integration Guide **v3.3** · **Docs last updated:** October 2021 (Guide v3.3 revision history; PDF metadata 2021-10-25) · **Confidence:** medium

**Official docs:** No public developer portal or API reference exists. Nagad emails the Integration Guide PDF after onboarding.
- Merchant portal (login required): https://auth.mynagad.com:10900/authentication-service-provider-1.0/login
- Official sample code (Nagad's GitLab, PHP/Java/Python/JS/.NET, Dec 2021): https://gitlab.com/NagadExternal/pgw
- Official WooCommerce plugin (author "Nagad Limited", v1.1.5): https://wordpress.org/plugins/nagad-payment-gateway/ (source: https://gitlab.com/NagadExternal/pgw/ng_pgw_wp_plugin)
- Nagad website / merchant contact: https://nagad.com.bd/ (could not fetch: it returns 403 to automated clients). Merchant support hotline 16167 (from the official plugin FAQ).
- Integration Guide v3.3 PDF: no official public URL. A third-party mirror is listed under Sources.

Nagad is the mobile financial service (MFS) of the Bangladesh Post Office, operated by Third Wave Technologies Ltd. Its technology vendor is Kona Software Lab. Online checkout uses a hosted payment page. The merchant server **initializes** a session, then **places the order** ("complete"). The browser is redirected to Nagad's page, where the customer enters wallet number, OTP and PIN. Nagad then redirects back to the merchant callback URL with query parameters. The merchant confirms the result with an unauthenticated **verify** GET. There is no merchant-side "execute" step: the charge happens on Nagad's page. The two server-to-server POSTs carry RSA-encrypted and RSA-signed `sensitiveData`.

**Source confidence.** Field tables, error codes and purchase statuses come from the official Integration Guide v3.3. I read it through a third-party mirror, so treat it as official in content but redistributed. The crypto algorithms, URL paths and response field names were checked against Nagad's own sample code on GitLab and the official WP plugin. Where the 2021 guide and Nagad's own code disagree, this file follows the code and flags the difference. **Refund is not in the guide or in any official code.** It is known only from community libraries and is marked unverified. Always confirm against the PDF Nagad sends you.

## Onboarding & credentials

1. Apply through Nagad sales or your Key Account Manager (contact form at nagad.com.bd). Some guides report that servers hosted outside Bangladesh need their IP whitelisted. The official plugin says: "If your site is hosted on a foreign server, provide Nagad with the server's main IP".
2. **Sandbox:** Nagad emails a sandbox base URL, a **sandbox Merchant ID**, the **PG public key** (`pgPublicKey.txt`) and a **merchant private key** (`merchantPrivateKey.txt`). You must email Nagad a mobile number so they can register it as a sandbox wallet. Nagad publishes no shared test wallets.
3. **Live:** log in to the Merchant Portal with a login ID (`MC…`) and a password sent by SMS/email.
   - Merchant Management → **Merchant Integration Details**: shows the live **Merchant ID**. Click **Key Generate** to download `merchant…pri.pem` and `merchant…pub.pem`. **Every click generates a new pair**, so the old pair stops matching what is uploaded.
   - Merchant Management → **Merchant Integration**: enter the **callback URL** and upload the merchant **public** key, then submit.
   - Download the **Nagad Gateway Server Public Key** (`Payment_Gateway_PublicKey.pem`) from Merchant Integration Details.
   - If the menus are missing, ask the Key Account Manager to enable online payment.
4. Secrets to store: `merchantId` (15 chars), `merchantNumber` (11-digit merchant wallet, optional `accountNumber`), merchant RSA **private** key, Nagad PG RSA **public** key, and the callback URL. Keep the private key in a secret manager and never in the repo.

## Environments / base URLs (make every one configurable)

| Env | Base URL (append `check-out/initialize/…`, `check-out/complete/…`, `verify/payment/…`) | Source |
|---|---|---|
| Production | `https://api.mynagad.com/api/dfs/` | Live onboarding email, official plugin, all libraries |
| Sandbox (legacy) | `http://sandbox.mynagad.com:10080/remote-payment-gateway-1.0/api/dfs/` | Guide v3.3 examples, official Java/PHP/WHMCS samples, most libraries |
| Sandbox (HTTPS) | `https://sandbox-ssl.mynagad.com/api/dfs/` | Official WP plugin v1.1.5 |
| Sandbox (per-merchant) | e.g. `http://sandbox.mynagad.com:30001/api/dfs/` | A sandbox onboarding email (third-party mirror) |

Use whatever your onboarding email says. The legacy sandbox is plain HTTP on a non-standard port. Allow outbound traffic to that port in non-production only. Production must be HTTPS with TLS verification **on**. Nagad's own samples set `verify=False` / `CURLOPT_SSL_VERIFYPEER=false`: **do not copy that**.
Redirect target: `callBackUrl` from the complete call, for example `http://sandbox.mynagad.com:10060/check-out/<id>` in sandbox. Just redirect to it.

## Headers (both POSTs; harmless on the verify GET)

```
Content-Type: application/json
X-KM-Api-Version: v-0.2.0        # v-3.0.1 only if Nagad enabled sender-fee (otherAmount.serviceFee)
X-KM-IP-V4: <client IPv4>         # guide: "client IP"; libraries send the customer IP, Nagad's Python sample sends the server IP. Confirm.
X-KM-Client-Type: PC_WEB          # allowed: PC_WEB | MOBILE_WEB | MOBILE_APP | WALLET_WEB_VIEW | BILL_KEY
```
A missing header gives `16_0006_064`. Never pass `X-Forwarded-For` through unvalidated: it is spoofable. Use the IP from your trusted proxy.

## Crypto: where integrations break

The same scheme applies to both POSTs. `plain` = the compact JSON string of the sensitive object, **byte-identical** for the encryption and for the signature.
- `sensitiveData = base64( RSA_encrypt(plain, NagadPGPublicKey, PKCS#1 v1.5) )`
- `signature = base64( RSA_sign(plain, MerchantPrivateKey, SHA256withRSA, PKCS#1 v1.5) )`
- Response: `plain = RSA_decrypt(base64decode(sensitiveData), MerchantPrivateKey, PKCS#1 v1.5)`, then **verify** `base64decode(signature)` over `plain` with the Nagad PG public key using SHA256withRSA.

**Signature hash:** Guide v3.3 §5.1.1 says **SHA1withRSA**. Nagad's own Java sample (sign *and* verify), Python sample, WP plugin, WHMCS module and every library use **SHA256withRSA**. Use SHA256 and confirm with Nagad. Only the official Java sample verifies Nagad's response signature; the PHP libraries skip it. Your adapter **must verify** and treat a failure as a credential/config error. Also check that the decrypted `challenge` came back for this session.
- Keys are 2048-bit RSA, so PKCS#1 v1.5 limits `plain` to **245 bytes**. Keep sensitive objects minimal and put extras in `additionalMerchantInfo`.
- Libraries wrap the raw base64 key body as `-----BEGIN RSA PRIVATE KEY-----` (PKCS#1) and `-----BEGIN PUBLIC KEY-----` (SPKI). Load the .pem files as they are rather than re-wrapping them.
- `challenge`: the guide says a 40-character random hex string. Use a CSPRNG, not `rand()` or a hash of the orderId as some libraries do.
- `datetime`/`dateTime` use format `yyyyMMddHHmmss` in **Asia/Dhaka** time. A clock skew gives `16_0006_076` ("Transaction Date Time Not in allowed window"), so run NTP.

## Endpoints

| # | Method | Path (relative to base) | Purpose |
|---|---|---|---|
| 1 | POST | `check-out/initialize/{merchantId}/{orderId}?locale=EN\|BN` | Open the session and get `paymentReferenceId` + `challenge` |
| 2 | POST | `check-out/complete/{paymentReferenceId}` | Place the order (amount) and get `callBackUrl` for redirect |
| 3 | GET | `verify/payment/{paymentReferenceId}` | Payment status (the source of truth) |
| 4 | POST | `purchase/cancel?paymentRefId=…&orderId=…` | **Refund (unverified, community libraries only)** |

(The guide prints `checkout/initialize` in one table, but every official sample uses `check-out`.)

### 1. Initialize
Body: `{ "accountNumber": "01XXXXXXXXX" (optional), "dateTime": "20261205143000", "sensitiveData": "...", "signature": "..." }`
Sensitive object (as Nagad's code builds it):
```json
{"merchantId":"683002007104225","datetime":"20261205143000","orderId":"ORD2026120500001","challenge":"<40 hex>"}
```
`orderId` must be alphanumeric, 5–20 characters, and **unique per day per merchant** (otherwise `16_0006_083`).
Response: `{ "sensitiveData": "...", "signature": "..." }`. Decrypted: `paymentReferenceId` (10–60 chars), `challenge`, `acceptDateTime`. The guide's table calls the echoed nonce `random`, but the official code reads `challenge`; accept either. Error responses carry `reason` + `message` instead.

### 2. Complete (place order)
```json
{ "sensitiveData": "...", "signature": "...",
  "merchantCallbackURL": "https://shop.example/payments/nagad/callback",
  "additionalMerchantInfo": { "order_no": "INV-123" } }
```
Sensitive object: `{"merchantId","orderId" (same as init),"currencyCode":"050","amount":"1790.00","challenge":"<challenge from init response>"}`. Optional `otherAmount: {"serviceFee":"2.56"}` requires API `v-3.0.1`.
`amount` is a **string** with up to 2 decimals. `currencyCode` `050` = BDT (ISO 4217 numeric) and is the default.
`additionalMerchantInfo` is a map of up to 2048 characters that Nagad stores and echoes in verify. Only `serviceName` (25), `serviceLogoURL` (a public 200×200 logo), `additionalFieldNameEN`/`BN` (20) and `additionalFieldValue` (20) are shown on the payment page.
`merchantCallbackURL` is conditional (C), 10–255 characters, and must match the URL whitelisted in the portal.
Response: `{ "status": "Success", "callBackUrl": "https://…" }`. The guide lists only `callBackUrl`; the code checks `status == "Success"`. On error you get `reason`/`message`. If the body is HTML containing "Your support ID is:", a WAF blocked the request (IP not whitelisted or a malformed request): classify it as config.

### 3. Verify
`GET verify/payment/{paymentRefId}`. There is no encryption and no signature, so integrity rests only on TLS to the configured host.
Response fields: `merchantId`, `orderId`, `paymentRefId`, `amount` (string), `clientMobileNo` (masked, optional), `merchantMobileNo`, `orderDateTime`, `issuerPaymentDateTime`, `issuerPaymentRefNo` (the Nagad trx ID, 8–20 chars), `additionalMerchantInfo` (may be a JSON **string**), `status`, `statusCode`, `cancelIssuerDateTime`, `cancelIssuerRefNo`. Some libraries also see `serviceType`.
Date fields have been observed as both `yyyyMMddHHmmss` and `"2021-11-23 23:48:22.0"`, so parse leniently.

## Callback (browser redirect, GET to `merchantCallbackURL`)

`?merchant=<merchantId>&order_id=<orderId>&payment_ref_id=<paymentRefId>&status=<Status>&status_code=<code>&message=<text>&payment_dt=<yyyyMMddHHmmss>&issuer_payment_ref=<ref>`

- **Everything here is forgeable:** it is unsigned, and the customer controls the URL. Use `payment_ref_id`/`order_id` only to *look up* your attempt. Never mark an order paid from `status`.
- Server-side, before marking PAID: (1) look up the attempt by `order_id` and check that the stored `paymentReferenceId` equals `payment_ref_id`; (2) call **verify**; (3) require `status == "Success"`, `merchantId == yours`, `orderId == stored`, `paymentRefId == stored`, and `amount == stored amount` (compare as decimals); (4) store `issuerPaymentRefNo` and `paymentRefId`, which Nagad's UAT checks you keep. The official plugin puts the order **on-hold** if the amounts differ: do the same.
- `status` case and `status_code` format vary: the guide example has `status=success`/`00_000_000`, real traffic shows `Success`/`00_0000_000`, and verify returned `statusCode` `000` in the official plugin but `00_000_00` in a guide example. Compare `status` case-insensitively and **do not gate on `statusCode`**.
- The callback may never arrive (tab closed, network failure). The guide says to use verify when the callback cannot be handled. No server-to-server webhook/IPN is documented.

## Status → adapter outcome (verify `status`, guide §5.2.7)

| Nagad status | Outcome | Notes |
|---|---|---|
| `Success` | SUCCEEDED | Only after the field/amount checks above |
| `OrderInitiated`, `Ready`, `InProgress`, `OtpSent`, `OtpVerified`, `PinGiven` | PENDING | Transient. Re-verify on a schedule |
| `Aborted` | CANCELLED | Customer closed the page or abandoned (libraries treat it this way) |
| `Cancelled` | CANCELLED if never paid; if `cancelIssuerRefNo` is set, treat as **reversed/refunded** → manual review | (inferred) |
| `PartialCancelled` | SUCCEEDED + partial refund recorded → reconcile | (inferred) |
| `Failed`, `InvalidRequest`, `Fraud` | FAILED | |
| `UnKnownFailed` / `UnknownFailed` | UNKNOWN → re-verify, then FAILED after the window | Spelling differs between sections of the guide |
| HTTP error, timeout, unparseable body, any other value | UNKNOWN | Never FAILED by default |

## Error codes

Error format: `{"reason":"16_0006_004","message":"Provided merchant ID is invalid"}` with HTTP 4xx (client) or 5xx (server). Show Nagad's `message`; branch on `reason`.

| Code | Message (guide v3.3) | Category |
|---|---|---|
| 16_0006_004, 16_0006_050 | Provided merchant ID is invalid | credential/config |
| 16_0006_052 / _053 | Invalid / Inactive Merchant | credential (alert ops) |
| 16_0006_056 / _057 | Encryption / Decryption failed | credential (wrong PG public key or merchant key not uploaded) |
| 16_0006_058 | Failed to verify signature | credential (key mismatch, wrong hash, or encrypted ≠ signed JSON) |
| 16_0006_061 | Invalid merchant key | credential |
| 16_0006_059 / _060 / _069 / _040 | Invalid / error processing sensitive data / Data not encoded / Invalid encrypted request type | validation |
| 16_0006_064 | Mandatory Header Missing | config |
| 16_0006_068 | Invalid Order Id | validation (5–20 alphanumeric) |
| 16_0006_081 | Invalid Date Time Format | validation |
| 16_0006_076 | Transaction Date Time Not in allowed window | config (clock/timezone); retry after fixing |
| 16_0006_080 | Invalid Currency Code | validation |
| 16_0006_083 | Duplicate Order ID in same day | state conflict: new attempt needs new orderId |
| 16_0006_055 | Invalid Payment Reference Id | validation (or session expired) |
| 16_0006_017 | Purchase information state is invalid | state conflict → verify |
| 16_0006_075 | Could not persist data to storage | transient |
| 16_0006_999 | Invalid Request | validation/ambiguous |
| HTML "Your support ID is: …" | WAF block | config (IP/domain whitelisting) |
| Network error, timeout, 5xx | — | transient on init/complete; **ambiguous** after redirect → verify |

Customer-side declines (wrong PIN/OTP, insufficient balance) happen on Nagad's page. You only see them as a non-`Success` callback/verify status, not as codes you call against.

## Refunds, recurring, tokenized

- **Refund: not in Guide v3.3 or any official Nagad code.** Community libraries (codeboxr/nagad, karim007/laravel-nagad) call `POST {base}purchase/cancel?paymentRefId=&orderId=` with body `{"sensitiveDataCancelRequest": enc, "signature": sig}`. The sensitive object is `{merchantId, originalRequestDate (yyyyMMdd), originalAmount, cancelAmount, referenceNo, referenceMessage}`, and the response `sensitiveData` is decrypted. All of this is **(unverified)**: confirm with Nagad and get it enabled before advertising REFUND. Otherwise refund manually through the merchant portal or Nagad support and record it. Nagad's UAT asks for your refund policy.
- Recurring / tokenized / saved wallet / auth-capture: **not documented**, so treat them as unsupported.

## Money-safety rules (Nagad-specific)

- **One orderId per attempt.** It must be 5–20 alphanumeric characters and unique per day. Nagad's plugin uses `<orderNo><4 random digits>`. Derive a deterministic attempt ID (e.g. `O123A2`) and store `orderId → paymentReferenceId → domain order` **before** redirecting.
- If init fails, retry with a **new** orderId. If complete fails or times out, do not reuse the session: start a new attempt. The old `paymentReferenceId` never reached the customer, but record it.
- Amount: a string with exactly 2 decimals, converted from integer minor units. Never send floats.
- Timeouts: about 30 s (official plugin). There is no idempotency key header, so idempotency is the orderId.
- After redirect, any doubt means **verify**. PENDING or UNKNOWN goes to PENDING_VERIFICATION with rechecks (30 s, 2 min, 15 min, 1 h), then manual review. Session expiry time is not documented (unverified), so keep verifying until a terminal status.
- Make the callback handler idempotent: replays and double-clicks must not double-credit. Lock on the attempt row.
- Verify the response signature on init. Never disable TLS verification. Store `issuerPaymentRefNo`.
- Mask in logs: keys, `clientMobileNo`, full `sensitiveData`.

## Sandbox testing & go-live

- No public test wallets, PIN or OTP. Nagad registers the mobile number you send them, with sandbox balance.
- UAT (from a Nagad email, third-party mirror): screen-record (1) a regular payment, (2) wrong PIN ×4, (3) wrong OTP ×4, (4) closing the payment page, (5) an amount above wallet balance. Confirm error handling, refund policy, and that you store `issuer_payment_ref` and `payment_ref_id`.
- Go-live: live Merchant ID and key generation in the portal, upload the merchant public key and callback URL, get server IP/domain/callback whitelisted, switch the base URL, and run a small real payment followed by verify.

## Adapter mapping

| Port method | Nagad call(s) |
|---|---|
| `name()` | `"nagad"` |
| `capabilities()` | `{}` by default. Add `REFUND`/`PARTIAL_REFUND` only after Nagad confirms the cancel API. No `SAVED_WALLET`, `AUTH_CAPTURE` or `WEBHOOK` |
| `initiate` | Initialize → decrypt and verify signature → Complete. Returns `redirectUrl = callBackUrl` and `gatewayPaymentId = paymentReferenceId`; `orderId` and `issuer` go in metadata |
| `confirm` | No execute API. It is **Verify** plus the field/amount checks |
| `verify` | `GET verify/payment/{paymentRefId}` → status table |
| `refund` | `purchase/cancel` (unverified), else throw `NotSupported` |
| `refundStatus` | Verify: `status` `Cancelled`/`PartialCancelled`, `cancelIssuerRefNo`, `cancelIssuerDateTime` (inferred) |
| `parseCallback` | Map `merchant`, `order_id`, `payment_ref_id`, `status`, `status_code`, `message`, `payment_dt`, `issuer_payment_ref`. Treat as untrusted hints |
| `parseWebhook` | Not supported (no webhook). Throw |

## Sources

- Nagad Online Payment API Integration Guide v3.3 (Oct 2021): **official content, third-party mirror**. https://github.com/codernayeem/payment-sms-courier-api-docs/tree/main/payment-gateways/nagad (PDF plus sandbox and live onboarding emails and the UAT checklist). The link that pub.dev points to (github.com/muhibbin-munna/nagad_pg_php) now returns 404.
- https://gitlab.com/NagadExternal/pgw: **official** sample code. I read sample-java-integration-code (CryptoUtility/Payment), sample-python-integration-code (nagad.py) and sample-php-integration-code (V2.2), plus nagad-whmcs-module-v1.0.1.
- https://wordpress.org/plugins/nagad-payment-gateway/ (v1.1.5, "Nagad Limited"): **official**. I read the plugin source (gateway.php, helper.php).
- https://auth.mynagad.com:10900/authentication-service-provider-1.0/login: **official** merchant portal (confirmed reachable only).
- https://github.com/arif98741/nagadApi (xenon/nagad-api; callback and verify samples, portal steps): **library**
- https://github.com/codeboxrcodehub/nagad and https://github.com/karim-007/laravel-nagad (refund/cancel): **library**
- https://github.com/dgvai/laravel-nagad, https://github.com/code4mk/lara-nagad, https://github.com/hm91hassan/nagad: **library**
- https://github.com/shahriar-shojib/nagad-payment-gateway (npm; TS response types): **library**
- https://pub.dev/documentation/nagad_payment_gateway/latest/ (Flutter; verify fields, additionalMerchantInfo limits): **library**
