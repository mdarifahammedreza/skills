# bKash error codes — practical guide

> **Official docs:** https://developer.bka.sh (developer portal; blocks automated fetch) · https://developer.bka.sh/v1.2.0-beta/reference (v1.2 API reference) · https://developer.bka.sh/docs/error-codes (error codes) · https://pgw-integration.bkash.com (Merchant Integration Portal) · https://merchantdemo.sandbox.bka.sh (sandbox demo)

Full official list: https://developer.bka.sh/docs/error-codes. Meanings below are the commonly
seen ones; verify any code you build user-facing logic around. Prefer showing bKash's own
`statusMessage` / `errorMessage` (or `errorMessageBn`) to the user instead of hard-coding text.

## Success

| Code | Meaning |
|---|---|
| `0000` | Successful |

## Commonly seen codes

| Code | Typical meaning | Category |
|---|---|---|
| 2001 | Invalid App Key | credential — invalidate token, alert ops |
| 2002 | Invalid Payment ID | validation |
| 2006 | Invalid amount | validation |
| 2007 | Invalid currency | validation |
| 2008 | Invalid intent | validation |
| 2014 | Wrong PIN | declined (customer) |
| 2015 | Wrong PIN count exceeded | declined (customer) |
| 2018 | OTP verification time expired | customer abandoned |
| 2019 | PIN verification time expired | customer abandoned |
| 2023 | Insufficient balance | declined (customer) |
| 2029 | Duplicate transaction | state conflict |
| 2048 | Invalid payer reference | validation |
| 2049 | Invalid merchant callback URL | configuration |
| 2050 | Agreement already exists between payer and merchant | state conflict |
| 2051 | Invalid agreement ID | validation |
| 2056 | Invalid payment state | state conflict |
| 2057 | Not a bKash wallet | declined |
| 2058 | Not a customer wallet | declined |
| 2062 | The payment has already been completed | state conflict — Query, likely success |
| 2068 | Transaction has already been completed | state conflict — Query |
| 2069 | Transaction has already been cancelled | state conflict |
| 2117 | Payment execution already called before | state conflict — Query |
| 503 | System under maintenance / unavailable | transient |
| 9999 | System error | ambiguous |

## Classification for code (what to do)

| Category | Codes (non-exhaustive) | Action |
|---|---|---|
| transient | 503, network errors, HTTP 5xx | Create: retry with a **new** invoice number. Execute: Query, don't re-execute. |
| customer abandoned | 2018, 2019 | Mark CANCELLED, let user retry. |
| declined | 2009–2011, 2013–2017, 2023, 2037, 2038, 2045, 2057–2059 | Mark FAILED, show bKash message. |
| credential | 2001, 2079 | Invalidate cached token, re-grant once, alert if persists. |
| configuration | 2035, 2042, 2049, 2061, 2063, 2067, 2080, 2082 | Fix config; do not retry in a loop. |
| validation | 2002, 2004–2008, 2025, 2026, 2028, 2031, 2047–2049, 2065, 2072–2078, 2118 | Bug in request; log and fix. |
| state conflict / ambiguous | 2034, 2056, 2062, 2068, 2069, 2117, 2119, 2127, 9999, unknown codes | On Execute: **Query Payment** and decide from `transactionStatus`; never assume failure. |

Golden rule: if Execute's outcome is not clearly Completed or clearly declined, treat it as
**unknown** → Query Payment → if still unclear, PENDING_VERIFICATION + scheduled recheck
(e.g. 30 s, 2 min, 15 min, 1 h) and manual review. A customer may have been charged.
