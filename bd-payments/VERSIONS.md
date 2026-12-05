# bd-payments — API version manifest

What each gateway reference was built against. **Skill snapshot: 2026-12-05.**
Each reference file repeats its own header (research date, API version, docs date, confidence)
and lists the official docs, so this file is the one-page index.

| Gateway | Reference | API version | Docs last updated (per source) | Researched | Confidence | Official docs |
|---|---|---|---|---|---|---|
| bKash | `references/gateways/bkash/` | Tokenized Checkout v1.2.0-beta; v2 | not shown (portal blocks automated fetch) | 2026-12-05 | medium (v2: medium-low) | https://developer.bka.sh · https://pgw-integration.bkash.com |
| Nagad | `references/gateways/nagad.md` | `X-KM-Api-Version: v-0.2.0` (v-3.0.1 adds sender fee); Integration Guide v3.3 | Oct 2021 (guide) | 2026-12-05 | medium | No public portal (guide PDF emailed after onboarding) · https://gitlab.com/NagadExternal/pgw |
| SSLCommerz | `references/gateways/sslcommerz.md` | v4 (`/gwprocess/v4/`) | 2019-05-12 (+ refund note 2025-02-24) | 2026-12-05 | medium-high | https://developer.sslcommerz.com/doc/v4/ · https://github.com/sslcommerz |
| aamarPay | `references/gateways/aamarpay.md` | unversioned (search `/api/v1/trxcheck/`; docs project 3.0) | 2025-07-15 (initiate), 2024-05-30 (search) | 2026-12-05 | medium | https://aamarpay.readme.io/reference/overview · https://github.com/aamarpay-dev |
| ShurjoPay | `references/gateways/shurjopay.md` | 2.0 (Python SDK says 2.1) | Apr–May 2023 | 2026-12-05 | medium | https://shurjopay.com.bd/frontend-developers/frontend-developers-page · https://github.com/shurjopay-plugins |
| PortPos (ex-PortWallet) | `references/gateways/portpos.md` | v2 (PortPos Developer API v2.0.0) | not shown | 2026-12-05 | medium | https://developer.portpos.com/documentation-v2.php · https://github.com/PortWallet |
| UddoktaPay | `references/gateways/uddoktapay.md` | unversioned (`checkout-v2`; refund spec 1.0) | not shown | 2026-12-05 | medium | https://uddoktapay.readme.io/ · https://docs.uddoktapay.com/ |
| Paddle Billing | `references/gateways/paddle.md` | `Paddle-Version: 1` | changelog 2026-12-01; OpenAPI 2026-10-26 | 2026-12-05 | high | https://developer.paddle.com/ · https://github.com/PaddleHQ/paddle-openapi |
| Upay | `references/gateways/upay.md` | V4.1.0 (merchant PDF) | 2024-05-28 | 2026-12-05 | medium | No public docs · https://www.upaybd.com/partner-with-us |
| Rocket (DBBL) | `references/gateways/rocket.md` | no public API | — | 2026-12-05 | low (tech details) | No public docs · https://www.dutchbanglabank.com/electronic-banking/internet-payment-gateway.html |
| TAP (Trust And Pay) | `references/gateways/tap.md` | no public API | — | 2026-12-05 | low | No public docs · https://www.tapbd.com/ |

## Known time-sensitive items (re-check first when refreshing)

- **UddoktaPay:** homepage says "Personal Automation will be removed from 1 January 2027".
- **PortWallet → PortPos** rebrand; old domains 301-redirect.
- **TAP:** old domain `trustaxiatapay.com` is parked; public "Tap" adapters pointing at it look fabricated.
- **Nagad:** guide says SHA1withRSA but all official code uses SHA256withRSA — confirm with Nagad.
- **SSLCommerz:** `refund_trans_id` became required (2025-02-24); official Node/Python SDKs don't send it yet.

## Refreshing

1. Re-read the official docs linked above for the gateway.
2. Update that reference file's header (Researched date, API version, docs date, confidence) and its content.
3. Update this table and the table in `SKILL.md`, then commit with the gateway and new version in the message.
