# TAP (Trust And Pay, formerly Trust Axiata Pay "tap") — merchant payment reference

> **Researched:** 2026-12-05 · **API version:** no public API · **Docs last updated:** not shown · **Confidence:** medium that no public API exists; low for anything about a partner API

**Official links:** no official developer docs found. Official site: https://www.tapbd.com/ · Merchant payment (consumer QR page): https://www.tapbd.com/merchant-payment · About: https://www.tapbd.com/about. The old domain `trustaxiatapay.com` is **no longer official**: on 2026-12-05 it served a GoDaddy parking lander. See the warning below.

## Identity (read first)

- Launched July 2021 as "tap" by **Trust Axiata Digital Limited**, a Trust Bank / Axiata Digital Services JV licensed as MFS and PSP (Daily Star, Dhaka Tribune, UNB, TBS launch coverage).
- In Oct 2023 Trust Bank took 100% ownership and said the name would change (Financial Express, 2023-10-17).
- As of 2026 the brand is **"TAP – Trust And Pay"** / "Trust And Pay Limited". Daily Star (2026-01-29) uses that name, and the site title at tapbd.com is "TAP - Trust And Pay | Mobile Financial Services in Bangladesh".
- **Name collisions to avoid:** *Tap Payments* (tap.company, Gulf region), *TapPay* (Taiwan), and *Tap 'n Pay* (Meghna Bank's older NFC MFS). SSLCommerz's `tapnpay = Tap N Pay Gateway` / "TapNPay" logo most likely refers to Meghna's product, **not** TAP. Unverified either way; do not assume.

## Integration availability

| Question | Answer |
|---|---|
| Direct merchant e-commerce API? | **None known.** tapbd.com has no merchant-onboarding, payment-gateway or developer route. Its routes include `/merchant-payment` (consumer QR pay: "Pay merchants with TAP by scanning a QR code. Buy in store and online at TAP merchant outlets") but nothing for integrators. |
| Docs public? | **None found.** If a merchant API exists, it is partner-only. TAP has had direct e-commerce deals (e.g. FairMart, per TBS), but no technical details were published. |
| Official SDK? | None found (GitHub, Packagist, npm). |
| Community libraries | Only **untrustworthy** ones. See the warning below. |
| Via aggregators | **shurjoPay** lists "Tap" among its 18 channels, and **aamarPay** lists "Tap" (homepages). Neither says "Trust And Pay" explicitly. For SSLCommerz, "TapNPay" is probably a different product (see above). PortPos names no wallets. |
| **Recommended route** | **Via an aggregator** (shurjoPay or aamarPay), after getting written confirmation from the aggregator that its "Tap" channel is Trust And Pay and is enabled for your merchant account. Otherwise contact TAP directly for a partner API. |

## Warning: fabricated-looking integrations

Two public repos ship a "Tap (Trust Axiata Pay)" adapter: `own-pay/OwnPay` (`modules/gateways/tap/`) and `SohelAhmedJoni/edgepay-cf` (`src/gateways/generated/tap.gateway.ts`, header "GENERATED … regenerate, do not hand-edit"). They use `https://tapapi.trustaxiatapay.com` and `https://tapapi-test.trustaxiatapay.com`, a path `/api/v1/payment/checkout`, and a SHA-256 "signature" of `merchant_id + trx_id + amount + secret_key`.

- On 2026-12-05 **neither tapapi host resolved in DNS**.
- The parent domain `trustaxiatapay.com` is a **GoDaddy parking lander**: its root redirects to `/lander`, whose page declares `window._trfd.push({ap:"parking"})`. WHOIS shows it was updated 2026-12-04, with registrar expiry 2026-11-29.
- The OwnPay manifest also allow-lists `*.tap.company`, a different company.

**Treat these endpoints, fields and signature as invented.** Do not copy them. A lapsed or parked domain that someone may re-register is a **phishing and credential-leak risk**: any code that still points at `*.trustaxiatapay.com` could send merchant secrets to whoever controls that domain next.

## Onboarding

Not published. The official site exposes only consumer pages and a complaint address (`complaint@tblbd.com`, which is on Trust Bank's domain and was found in the site bundle). Approach TAP through Trust Bank PLC or TAP's corporate sales, or through the aggregator you already use.

## What the skill should do

1. Default to an aggregator. TAP is then a method selection inside that aggregator's adapter, with verification and refunds following the aggregator's rules.
2. If a merchant obtains a TAP partner API, implement a `tap` adapter on the shared port **only from TAP's own documents**, and make the base URL configurable. No endpoints, fields or codes are documented here because none could be verified.
3. Ask TAP for:
   - the integration model (hosted checkout, deep-link, or QR / Bangla QR)
   - sandbox base URL and test wallets
   - the auth scheme and token TTL
   - the init and execute flow, and whether an execute/confirm call is required
   - a query-by-merchant-reference endpoint (mandatory for safe verification)
   - whether callback/IPN payloads are signed (algorithm, key, canonical string)
   - the full status vocabulary, including pending, expired and cancelled
   - idempotency guarantees on the merchant reference
   - refund and partial-refund API plus refund-status API
   - IP whitelisting
   - settlement report format
   - the **current production domain**, given the brand change

## Status mapping

No vocabulary exists to map. When building from partner docs, map any unrecognised value to UNKNOWN, map "pending" or "processing" to PENDING, and mark SUCCEEDED only after a server-side query confirms the amount and the merchant reference.

## Money-safety notes (TAP-specific)

1. **Domain drift.** The brand moved from `trustaxiatapay.com` to `tapbd.com`, and the old domain is parked. Pin hosts from TAP's onboarding letter, never from blogs or libraries, and alert if a configured host stops resolving or its TLS identity changes.
2. Aggregator "Tap" labels are ambiguous (Trust And Pay vs Meghna's Tap 'n Pay). Confirm the channel with the aggregator before you advertise "TAP" at checkout.
3. TAP is small and its owner described it as "slow and steady" (FE 2023). Expect partner integrations to change; keep the adapter behind the registry so it can be switched off.

## Adapter mapping

| Port method | Via aggregator (recommended) | Direct (only with partner docs) |
|---|---|---|
| `name()` | aggregator's name; method = tap (aggregator-specific code; ask the aggregator) | `"tap"` |
| `capabilities()` | aggregator's | unknown until documented |
| `initiate` / `confirm` / `verify` | aggregator init, validation and query | per TAP partner docs |
| `refund` / `refundStatus` | aggregator's (confirm MFS refunds work for TAP) | per TAP docs; otherwise NotSupported |
| `parseCallback` / `parseWebhook` | aggregator's | per TAP docs; reject unsigned webhooks |

## Sources

| URL | Type | Date |
|---|---|---|
| https://www.tapbd.com/ (HTML and JS bundles inspected for routes and text) | Official | no date shown; read 2026-12-05 |
| https://www.trustaxiatapay.com/ and `/lander`, plus WHOIS for trustaxiatapay.com | Former official domain, now a parking page | WHOIS updated 2026-12-04 |
| https://www.thedailystar.net/business/organisation-news/news/shimanto-bank-signs-mou-trust-and-pay-4092861 | Third-party news | 2026-01-29 |
| https://thefinancialexpress.com.bd/stock/bangladesh/trust-bank-takes-full-control-of-trust-axiata-digital-now-opts-for-going-slow | Third-party news | 2023-10-17 |
| https://www.dhakatribune.com/business/253542/new-mobile-financial-service-%E2%80%98tap%E2%80%99-launched · https://unb.com.bd/category/Business/new-mobile-financial-payment-service-tap-launched/76229 · https://www.thedailystar.net/business/news/tap-new-mobile-financial-service-provider-starts-operation-2139151 | Third-party news (launch; seen in search results, not opened) | 2021 |
| https://www.tbsnews.net/economy/corporates/tap-facilitate-fairmart-customers-437146 | Third-party news (seen in search results, not opened) | not shown |
| https://github.com/own-pay/OwnPay (`modules/gateways/tap/`) · https://github.com/SohelAhmedJoni/edgepay-cf (`src/gateways/generated/tap.gateway.ts`) | Library, **untrusted** (see warning) | read 2026-12-05 |
| https://developer.sslcommerz.com/doc/v4/ · https://sslcommerz.com/ | Aggregator (official) | not shown |
| https://shurjopay.com.bd/ · https://aamarpay.com/ · https://portpos.com/ | Aggregator homepages | footers: aamarPay ©2015–2023, PortPos ©2026 |
