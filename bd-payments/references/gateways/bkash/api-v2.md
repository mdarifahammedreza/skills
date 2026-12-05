# bKash Tokenized Checkout — v2

> **Researched:** 2026-12-05 · **API version:** v2 (Tokenized Checkout) · **Docs last updated:** not shown (developer.bka.sh blocks automated fetch) · **Confidence:** medium-low
>
> **Official docs:** https://developer.bka.sh (developer portal; blocks automated fetch) · https://developer.bka.sh/v1.2.0-beta/reference (v1.2 API reference) · https://developer.bka.sh/docs/error-codes (error codes) · https://pgw-integration.bkash.com (Merchant Integration Portal) · https://merchantdemo.sandbox.bka.sh (sandbox demo)

Newer version, rolled out to some merchants. Paths and field casing differ from v1.2.0-beta.
Compiled from public v2 client libraries; some details (especially production URL) are not
independently verified. Confirm with the credentials email and developer.bka.sh.

## Base URLs

| Env | Base |
|---|---|
| Sandbox | `https://tokenized.sandbox.bka.sh/v2/tokenized-checkout` |
| Production | `https://tokenized.pay.bka.sh/v2/tokenized-checkout` (verify) |

## Headers

Same idea as v1.2: Grant/Refresh send `username` + `password` headers; other calls send
`Authorization: <id_token>` and `X-App-Key: <app_key>`, plus JSON `Content-Type`/`Accept`.

## Paths (POST, relative to base)

| Purpose | Path | Body |
|---|---|---|
| Grant token | `/auth/grant-token` | `app_key`, `app_secret` |
| Refresh token | `/auth/refresh-token` | `app_key`, `app_secret`, `refresh_token` |
| Create payment | `/payment/create` | `payerReference`, `callbackURL`, `amount`, `currency`, `intent`, `merchantInvoiceNumber`, optional `merchantAssociationInfo` |
| Execute payment | `/payment/execute` | `paymentId` |
| Query payment | `/query/payment` | `paymentId` |
| Capture / Void (auth & capture) | `/payment/capture`, `/payment/void` | `paymentId` |
| Create agreement | `/agreement/create` | `payerReference`, `callbackURL` |
| Execute agreement | `/agreement/execute` | `agreementId` / `paymentId` per docs |
| Query agreement | `/query/agreement` | `agreementId` |
| Cancel agreement | `/agreement/cancel` | `agreementId` |
| Pay with agreement | `/payment-with-agreement/create`, `/payment-with-agreement/execute` | `agreementId`, `paymentId`, amount fields |
| Search transaction | `/general/search-transaction` | `trxId` |
| Refund | `/refund/payment/transaction` | `paymentId`, `trxId`, `refundAmount`, `sku`, `reason` |
| Refund status | `/refund/payment/status` | `paymentId`, `trxId` |

## Key differences from v1.2.0-beta

- camelCase IDs: `paymentId`, `trxId`, `agreementId` (v1.2 used `paymentID`, `trxID`, `agreementID`). Responses may still include either spelling — read both defensively (`paymentId ?? paymentID`, `bkashURL ?? bKashURL`).
- No `mode` field; the flow is chosen by the path (payment vs agreement vs payment-with-agreement).
- Errors come as `errorCode`, `errorMessage`, and sometimes `errorMessageBn` (Bangla message — good for user-facing text).
- Refund amount field is `refundAmount`.
- Callback still arrives as `?paymentID=...&status=success|failure|cancel` (read `paymentId` as fallback).

Everything else (token lifetimes, 30 s timeout, execute-once, query on timeout, refund rules) is the same as v1.2.
