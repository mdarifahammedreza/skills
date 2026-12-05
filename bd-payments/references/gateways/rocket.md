# Rocket (Dutch-Bangla Bank mobile banking) — merchant payment reference

> **Researched:** 2026-12-05 · **API version:** unknown. No public API. The DBBL e-commerce SOAP service `dbblecomtxn` seen in third-party code has no version string. · **Docs last updated:** not shown · **Confidence:** medium for the verdict, low for the technical details below

**Official links:** no official developer docs found. DBBL Internet Payment Gateway: https://www.dutchbanglabank.com/electronic-banking/internet-payment-gateway.html · IPG services: https://www.dutchbanglabank.com/electronic-banking/ipg-sevices.html · Rocket: https://www.dutchbanglabank.com/rocket/rocket.html · Rocket FAQ: https://www.dutchbanglabank.com/rocket/faq.html · Head office contact: https://www.dutchbanglabank.com/contact-us/head-office.html

## Integration availability

| Question | Answer |
|---|---|
| Is there a Rocket-only merchant API? | **None known.** No standalone Rocket checkout API (bKash-style) was found on official sites, GitHub or package registries. |
| How does a website take Rocket directly? | Through **DBBL's e-commerce payment gateway** (the "Nexus Payment Gateway", launched 2010). Rocket is one selectable "card type" in it. Wikipedia: "Later, Rocket account also incorporated in Nexus Payment Gateway." DBBL's own IPG pages list only Nexus, Visa and Mastercard and do not mention Rocket. |
| Docs public? | **Partner-only.** DBBL gives the gateway integration kit to registered e-merchants. Nothing technical is published on dutchbanglabank.com. |
| Official SDK? | None found. |
| Community code | Unofficial integrations of the DBBL gateway exist: a NopCommerce plugin (C#, 2024), a Java/Spring utility-bill portal (2026), a legacy shurjoPay PHP engine (2020) and CodeIgniter school apps (2023). No maintained, published package was found on Packagist, npm or PyPI. |
| Via aggregators | **SSLCommerz**: `multi_card_name` value `dbblmobilebanking = DBBL Mobile Banking` in the v4 docs, and a Rocket logo on sslcommerz.com. **shurjoPay** and **aamarPay** list "Rocket" on their homepages. PortPos (ex-PortWallet) names no wallets. JanataPay has a 2026 deal to accept Rocket (TBS News); that is a bank gateway, not a dev aggregator. |
| **Recommended route** | **Via an aggregator** (SSLCommerz, shurjoPay or aamarPay). Go direct only if the merchant already has a DBBL e-merchant agreement and the gateway kit. Then build a `dbbl-ecom` adapter that covers Nexus, cards and Rocket together. |

Do not confuse this with "Rocket" wallet plugins that ask the customer to send money to a personal Rocket number and type in a TrxID (e.g. EasyCommerce Rocket add-on). That is manual P2P verification, not a merchant API. The skill should not treat it as a payment gateway.

## Onboarding

- DBBL's IPG page says "350 e-merchants or MSP (Merchant Service Provider) registered with DBBL Nexus Payment Gateway". It gives **no sign-up procedure**. **Verified** that it is absent.
- Contact route: DBBL head office or the card/e-commerce division, via https://www.dutchbanglabank.com/contact-us/head-office.html. Rocket helpline: 16216 (from the Rocket FAQ, aimed at customers and agents).
- Requirements (trade licence, bank account, etc.) are **not published**.

## DBBL e-commerce gateway — what third-party code shows (all UNVERIFIED against official docs)

Everything in this section comes from independent public integrations. It matches across several codebases but is **not** an official specification. Use it only to recognise the shape of the partner kit. Implement from DBBL's own documents.

**Hosts** (seen in code; all resolve in DNS):

| Purpose | Test | Live |
|---|---|---|
| SOAP web service | `https://ecomtest.dutchbanglabank.com/ecomws/dbblecomtxn` | `https://ecom.dutchbanglabank.com/ecomws/dbblecomtxn` (one project also uses `ecom1.dutchbanglabank.com`) |
| Customer redirect | `https://ecomtest.dutchbanglabank.com/ecomm2/ClientHandler?card_type=<n>&trans_id=<id>` | `https://ecom.dutchbanglabank.com/ecomm2/ClientHandler?card_type=<n>&trans_id=<id>` |

**SOAP operations** (WSDL namespace `http://ecom.dbbl/dbblecomtxn`; same four operations in two codebases): `getransid`, `getresult`, `getresultfield`, `getsubmertransid`. **No refund, reversal or void operation appears in the WSDL.**

**Flow as implemented by the libraries:**
1. `getransid(userid, pwd, amount, cardtype, txnrefnum, clientip)` returns a string `TRANSACTION_ID:<28-char id>`. In both the C# and the Java code, `amount` is in **minor units (poisha)**: order total × 100, as an integer string. `clientip` is the **customer's** IP address.
2. Redirect the browser to `ClientHandler?card_type=<n>&trans_id=<url-encoded id>`.
3. DBBL returns the browser to the merchant's pre-registered return URL with a **form POST** containing `trans_id`. The Java code also reads `card_type` and `Ucaf_Cardholder_Confirm`. The return URL is configured with DBBL; no request field sets it.
4. The server calls `getresult(userid, pwd, transid, clientip)`, or `getresultfield(..., billinginfo)`. The response is one string of `KEY>VALUE` pairs separated by `^`. Keys seen by name: `RESULT`, `RESULT_CODE`, `AMOUNT` (minor units), `RRN`. A 2020 PHP engine instead splits stored result lines on `:`. **Parse by key, never by position**, and test against sandbox output.
5. `getsubmertransid(userid, pwd, submername, submerid, terminalid, amount, cardtype, txnrefnum, clientip)` is the sub-merchant (aggregator/MSP) variant of step 1.

**`card_type` values** (from shurjoPay's legacy engine; partly corroborated by a 2026 Java fee calculator that treats 1 as Nexus, 2–5 as other cards and anything else as Rocket):
`1` DBBL Nexus · `2` DBBL Master · `3` DBBL VISA · `4` VISA · `5` Master Card · **`6` "dbbl Mobile" (Rocket)**. Unverified. Confirm with DBBL.

**Result interpretation** (in libraries): success = `RESULT == "OK"` **and** `RESULT_CODE == "000"`. One project maps `RESULT_CODE` `116` to "Insufficient Balance" and `117` to "Incorrect PIN". This comes from a single project and is unverified.

## Status mapping (provisional, for a direct DBBL adapter)

| Observation | Normalised |
|---|---|
| `RESULT=OK`, `RESULT_CODE=000`, and `AMOUNT` equals the expected minor units | SUCCEEDED (`RRN` becomes `gatewayTransactionId`) |
| `RESULT=OK`/`000` but the amount differs | UNKNOWN. Alert and do not fulfil. |
| Any other `RESULT` with a non-000 code | FAILED (keep `RESULT_CODE` as `failureCode`) |
| Customer never returned / no result yet | PENDING, then re-query `getresult`, then UNKNOWN after a timeout |
| SOAP fault / timeout / unparseable string | UNKNOWN |

There is no documented CANCELLED signal. Ask DBBL which `RESULT` value means user cancel. Until you know, treat a non-OK result as FAILED.

## Refunds

**No refund API observed.** The WSDL has no refund operation. Refunds probably go through DBBL operations (manual or portal), but that is **unverified**. The adapter should not advertise `REFUND` until DBBL documents a refund method.

## What the skill should do

1. Prefer an aggregator and build that aggregator's adapter. Rocket is then just a method selection.
2. If the developer insists on going direct, tell them to get the DBBL e-commerce merchant kit (WSDL, credential set, test host access, return-URL registration, card-type table, result-code table). Then implement a `dbbl-ecom` adapter on the shared port, using the section above only as a sanity check.
3. Ask DBBL for:
   - sandbox access and test Rocket wallets
   - the official result-code list, including cancel and timeout codes
   - whether the return POST is signed or otherwise authenticated
   - the idempotency semantics of `getransid` and `txnrefnum` uniqueness
   - a refund or reversal method and whether partial refunds are supported
   - a query-by-merchant-reference capability
   - IP whitelisting or client-certificate requirements
   - settlement and reconciliation file format

## Money-safety notes (Rocket / DBBL-specific)

1. **Amounts are in minor units** in the observed integrations. A ×100 bug overcharges or undercharges by 100×. Use integer arithmetic only. Do not copy the Java project's rounding trick of adding 1 poisha.
2. **The return POST is an unauthenticated browser POST** carrying `trans_id`. Always call `getresult` server-side and match the amount.
3. Persist the `TRANSACTION_ID` (and the `txnrefnum` you sent) **before** redirecting. Make sure one result can be consumed only once; the Java project keeps an `isUsed` flag.
4. `getresult` returns a delimiter-encoded string. A strict key-based parser that rejects anything unexpected (resulting in UNKNOWN) is safer than positional `explode`.
5. Never log `userid`/`pwd`. They are sent as plain SOAP arguments on every call.

## Adapter mapping

| Port method | Via aggregator (recommended) | Direct DBBL (`dbbl-ecom`, partner kit required) |
|---|---|---|
| `name()` | aggregator's name; method = rocket | `"dbbl-ecom"` (Rocket = `card_type 6`, unverified) |
| `capabilities()` | aggregator's | none confirmed (no REFUND, no WEBHOOK) |
| `initiate` | aggregator init. SSLCommerz: optionally `multi_card_name=dbblmobilebanking` | `getransid`, then `redirectUrl = ClientHandler?card_type&trans_id` |
| `confirm` | aggregator validation | same as `verify` |
| `verify` | aggregator query/validation | `getresult(trans_id)` |
| `refund` / `refundStatus` | aggregator's refund API (if it supports MFS refunds for Rocket; confirm) | NotSupported (manual) |
| `parseCallback` | aggregator's | form POST → `trans_id` (hint only) |
| `parseWebhook` | aggregator IPN | NotSupported |

## Sources

| URL | Type | Date |
|---|---|---|
| https://www.dutchbanglabank.com/electronic-banking/internet-payment-gateway.html | Official | not shown |
| https://www.dutchbanglabank.com/electronic-banking/ipg-sevices.html | Official | not shown |
| https://www.dutchbanglabank.com/rocket/rocket.html · https://www.dutchbanglabank.com/electronic-banking/rocket.html | Official | not shown |
| https://www.dutchbanglabank.com/rocket/faq.html | Official | not shown (Rocket launch 31 Mar 2011) |
| https://en.wikipedia.org/wiki/Dutch-Bangla_Bank | Third-party | read 2026-12-05 |
| https://www.tbsnews.net/economy/corporates/janata-bank-dutch-bangla-bank-sign-digital-payment-deal-1482106 | Third-party news (seen in search results only; not opened) | search summary: 7 Jul 2026 |
| https://github.com/ParvezBs1538/NopCommerce_Test (`src/Plugins/NopStation.Plugin.Payments.DBBL/*`, WSDL proxy `Reference.cs`) | Library (unofficial) | pushed 2024-07-24 |
| https://github.com/about-shihab/portal-migration (`client/dbbl/*`, `static/dbbl-gateway/dbbl.wsdl`, `calculatedbblfee.js`) | Library (unofficial) | pushed 2026-04-16 |
| https://github.com/mastazi22/Spay (`payment_engine/libs/dbbl.php`, legacy shurjoPay engine) | Library (unofficial) | pushed 2020-03-22 |
| https://github.com/marwaerr/schoolManagement (`accounting/controllers/Gateway.php`, `views/payment/dbbl.php`) | Library (unofficial) | pushed 2023-07-31 |
| https://developer.sslcommerz.com/doc/v4/ | Aggregator (official) | not shown |
| https://sslcommerz.com/ · https://shurjopay.com.bd/ · https://aamarpay.com/ · https://portpos.com/ | Aggregator homepages | footers: aamarPay ©2015–2023, PortPos ©2026 |
| https://easycommerce.dev/addons/easycommerce-rocket | Third-party (manual P2P plugin; seen in search results only; not opened) | not shown |
