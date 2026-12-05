# bKash adapter internals

> **Official docs:** https://developer.bka.sh (developer portal; blocks automated fetch) · https://developer.bka.sh/v1.2.0-beta/reference (v1.2 API reference) · https://developer.bka.sh/docs/error-codes (error codes) · https://pgw-integration.bkash.com (Merchant Integration Portal) · https://merchantdemo.sandbox.bka.sh (sandbox demo)

Maps the generic adapter shape (`../../adapter-architecture.md` §8) onto bKash.

- **BkashConfig**: base URL, version (`v1.2.0-beta`|`v2`), app key/secret, username/password, callback URL, timeout 30 s — all from env/secret manager, validated at startup.
- **BkashTokenManager**: shared cache (Redis or DB row) storing id_token, refresh_token, expiries; distributed lock around grant/refresh; refresh ~10 min before expiry; on auth error code (2001 etc.) invalidate and retry the call once.
- **BkashHttpClient**: sets headers, 30 s timeout, maps version → paths/field names (see api-v1.2.md vs api-v2.md), logs masked request/response into `payment_events`, distinguishes transport failure from bKash error body.
- **BkashErrorMapper**: error code → domain outcome via `error-codes.md` categories; unknown codes → `UNKNOWN`.
- **BkashAdapter**:
  - `initiate`: Create (mode 0011 / v2 payment/create), return `bkashURL`, `paymentID`.
  - `confirm`: Execute; validate `Completed` + amount + currency + invoice; ambiguous → `UNKNOWN`.
  - `verify`: Query Payment → map `transactionStatus` (Completed→SUCCEEDED, Initiated→PENDING, Cancelled/Declined/Expired→FAILED/CANCELLED, other→UNKNOWN).
  - `parseCallback`: read `paymentID` (fallback `paymentId`), `status` ∈ {success, failure, cancel}; reject others; cap length.
