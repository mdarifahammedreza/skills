# bKash PGW onboarding, sandbox testing and go-live checklist

> **Official docs:** https://developer.bka.sh (developer portal; blocks automated fetch) · https://developer.bka.sh/v1.2.0-beta/reference (v1.2 API reference) · https://developer.bka.sh/docs/error-codes (error codes) · https://pgw-integration.bkash.com (Merchant Integration Portal) · https://merchantdemo.sandbox.bka.sh (sandbox demo)

## Getting credentials

- Need an active bKash merchant wallet, then apply for **PGW (Tokenized Checkout)** via the
  Merchant Integration Portal (https://pgw-integration.bkash.com/#/sign-up), bKash Online Business
  (bkash.com/en/business), support 16247, or the assigned account manager.
- bKash shares `app_key`, `app_secret`, `username`, `password` during onboarding — sandbox first,
  production after validation.
- Typical docs: trade license, TIN, NID, bank details, live website/app URL with refund policy,
  terms and privacy pages. Confirm the exact list with bKash.

## Onboarding milestones

1. **Initiation** — access to Developer Portal, Merchant Integration Portal, demo link, sandbox credentials.
2. **Sandbox readiness** — merchant confirms development is done; shares user journey / solution document if asked.
3. **Sandbox validation** — Create and Execute responses validated in the Merchant Integration Portal (keep request/response logs).
4. **Production onboarding** — live credentials issued in the Merchant Integration Portal.
5. **Production readiness** — merchant confirms the system works with production credentials.
6. **UAT & go-live** — technical UAT (backend security), business UAT (user journey with production credentials), then launch.

## Sandbox test wallets

PIN `12121`, OTP `123456` for all (as published in bKash's integration guide — may change):

| Case | Wallet |
|---|---|
| Regular customer | 01929918378 (others: 01770618575, 01619777283) |
| Insufficient balance | 01823074817 |
| Debit block | 01823074818 |

If a test wallet is locked, use another listed wallet. Demo: https://merchantdemo.sandbox.bka.sh

## Required APIs bKash expects to see

Grant Token, Refresh Token, Create Payment, Execute Payment, Query Payment, Search Transaction,
Refund Transaction (+ Refund Status). 30-second timeout on all.

## Technical UAT

bKash's technical UAT checks backend security; use `../../security-production.md` as the checklist.
