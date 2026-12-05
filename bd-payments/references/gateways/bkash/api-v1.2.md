# bKash Tokenized Checkout — v1.2.0-beta API reference

> **Researched:** 2026-12-05 · **API version:** v1.2.0-beta (Tokenized Checkout) · **Docs last updated:** not shown (developer.bka.sh blocks automated fetch) · **Confidence:** medium
>
> **Official docs:** https://developer.bka.sh (developer portal; blocks automated fetch) · https://developer.bka.sh/v1.2.0-beta/reference (v1.2 API reference) · https://developer.bka.sh/docs/error-codes (error codes) · https://pgw-integration.bkash.com (Merchant Integration Portal) · https://merchantdemo.sandbox.bka.sh (sandbox demo)

Compiled from public integrations of the bKash Tokenized API. Confirm exact fields against
https://developer.bka.sh/v1.2.0-beta/reference when precision matters.

## Base URLs

| Env | Base URL |
|---|---|
| Sandbox | `https://tokenized.sandbox.bka.sh/v1.2.0-beta` |
| Production | `https://tokenized.pay.bka.sh/v1.2.0-beta` |

bKash may give a different base URL in the onboarding email — always make it configurable.
Hosted payment page: sandbox `sandbox.payment.bkash.com`, production `payment.bkash.com` (you just redirect to the returned `bkashURL`).

## Headers

**Grant / Refresh token**
```
Content-Type: application/json
Accept: application/json
username: <username>
password: <password>
```

**All other APIs**
```
Content-Type: application/json
Accept: application/json
Authorization: <id_token>
X-APP-Key: <app_key>
```

## Endpoints (all POST)

| Purpose | Path |
|---|---|
| Grant token | `/tokenized/checkout/token/grant` |
| Refresh token | `/tokenized/checkout/token/refresh` |
| Create payment / Create agreement | `/tokenized/checkout/create` |
| Execute payment / Execute agreement | `/tokenized/checkout/execute` |
| Query payment | `/tokenized/checkout/payment/status` |
| Search transaction | `/tokenized/checkout/general/searchTransaction` |
| Refund | `/tokenized/checkout/payment/refund` |
| Refund status | `/tokenized/checkout/payment/refund/status` |
| Query agreement | `/tokenized/checkout/agreement/status` |
| Cancel agreement | `/tokenized/checkout/agreement/cancel` |

Auth & Capture products use `/tokenized/checkout/payment/confirm/capture` and `/tokenized/checkout/payment/confirm/capture/void` (create with `intent: "authorization"`). Only use if bKash enabled this product for the merchant.

## Grant token

Request body: `{ "app_key": "...", "app_secret": "..." }`
Response: `statusCode` ("0000"), `statusMessage`, `id_token`, `token_type`, `expires_in` (3600), `refresh_token`.

## Refresh token

Request body: `{ "app_key": "...", "app_secret": "...", "refresh_token": "..." }`
Response: same shape as Grant. Always store the new `refresh_token`.

Lifetimes: `id_token` 1 hour, `refresh_token` 28 days.

## Create payment (no agreement)

```json
{
  "mode": "0011",
  "payerReference": "01XXXXXXXXX or your customer ref (optional prefill)",
  "callbackURL": "https://yourdomain.com/payments/bkash/callback",
  "amount": "500.00",
  "currency": "BDT",
  "intent": "sale",
  "merchantInvoiceNumber": "INV-2026-000123"
}
```

Modes: `0011` = payment without agreement, `0000` = create agreement, `0001` = payment with agreement (add `agreementID`).

Response: `statusCode`, `statusMessage`, `paymentID`, `bkashURL`, `callbackURL`, `successCallbackURL`, `failureCallbackURL`, `cancelledCallbackURL`, `amount`, `intent`, `currency`, `paymentCreateTime`, `transactionStatus` ("Initiated"), `merchantInvoiceNumber`.

Redirect the user to `bkashURL`.

## Callback

bKash redirects the browser to: `callbackURL?paymentID=<id>&status=success|failure|cancel`
(agreement flows may also include `agreementID`). Only `success` proceeds to Execute.

## Execute payment

Request: `{ "paymentID": "..." }`
Response: `statusCode`, `statusMessage`, `paymentID`, `payerReference`, `customerMsisdn`, `trxID`, `amount`, `transactionStatus` ("Completed"), `paymentExecuteTime`, `currency`, `intent`, `merchantInvoiceNumber`.

Success = `statusCode "0000"` AND `transactionStatus "Completed"` AND fields match your DB.
On error the body contains `statusCode`/`statusMessage` (or `errorCode`/`errorMessage`).

## Query payment

Request: `{ "paymentID": "..." }`
Response: `paymentID`, `mode`, `paymentCreateTime`, `paymentExecuteTime`, `amount`, `currency`, `intent`, `merchantInvoice`, `trxID`, `transactionStatus`, `verificationStatus`, `statusCode`, `statusMessage`, `payerReference`.

Observed `transactionStatus` values: `Initiated`, `Completed`, `Cancelled`, `Declined`, `Expired`, `Pending Authorized` (auth & capture). Treat unknown values as "needs manual check".

## Search transaction

Request: `{ "trxID": "..." }`
Response: `trxID`, `initiationTime`, `completedTime`, `transactionType`, `customerMsisdn`, `transactionStatus`, `amount`, `currency`, `organizationShortCode`, `statusCode`, `statusMessage`.

## Refund

Request:
```json
{ "paymentID": "...", "trxID": "...", "amount": "100.00", "sku": "ORDER-123", "reason": "Customer request" }
```
Response: `statusCode`, `statusMessage`, `originalTrxID`, `refundTrxID`, `transactionStatus`, `amount`, `currency`, `charge`, `completedTime`.

## Refund status

Request: `{ "paymentID": "...", "trxID": "..." }` — response has the same fields as Refund.

## Agreement flow

1. Create: `{ "mode": "0000", "payerReference": "<customer id/phone>", "callbackURL": "..." }` → `paymentID`, `bkashURL`.
2. Callback success → Execute `{ "paymentID": "..." }` → returns `agreementID`, `agreementStatus`.
3. Pay: Create `{ "mode": "0001", "agreementID": "...", "payerReference": "...", "callbackURL": "...", "amount": "...", "currency": "BDT", "intent": "sale", "merchantInvoiceNumber": "..." }` → redirect → Execute.
4. Query agreement: `{ "agreementID": "..." }`; Cancel agreement: `{ "agreementID": "..." }`.
