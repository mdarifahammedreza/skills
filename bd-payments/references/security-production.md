# Security and production checklist

Go through every item before calling the work done. Report each as done / not applicable /
needs the user.

## Secrets and configuration
- [ ] `app_key`, `app_secret`, `username`, `password` read from env or a secret manager; separate sandbox and production sets; never committed (add to `.env.example` with empty values only).
- [ ] Config validated at startup (missing/blank → fail fast). Production cannot accidentally point to the sandbox URL and vice versa.
- [ ] No secrets or tokens in frontend bundles, mobile apps, `NEXT_PUBLIC_*`/`VITE_*` vars, error pages or analytics.
- [ ] Credentials rotation path documented.

## Request integrity
- [ ] Amount and currency always computed server-side from the order; client-sent amounts ignored.
- [ ] Callback params validated (allow-listed `status`, bounded length, paymentID must belong to an attempt in a waiting state).
- [ ] Order marked paid only after Execute/Query returns Completed with matching amount, currency, invoice number and a trxID not already used.
- [ ] Callback and result pages do not reveal other users' payments (auth/ownership check on the result page).
- [ ] Optional: sign your callbackURL with an HMAC'd attempt reference to reject tampered callbacks early.
- [ ] Webhook signature verified; SigningCertURL host checked; old timestamps rejected; duplicates ignored.

## Idempotency and concurrency
- [ ] Unique constraints on invoice number, gateway payment ID, trx ID, refund trx ID, idempotency keys.
- [ ] State transitions via conditional updates / row locks; Execute guarded.
- [ ] Fulfilment side effects exactly-once (same transaction or outbox).
- [ ] Token grant/refresh behind a distributed lock.

## Failure handling
- [ ] 30 s timeout on every gateway call; transport errors distinguished from gateway error bodies.
- [ ] Execute ambiguity → Query → PENDING_VERIFICATION + scheduled recheck (e.g. 30 s, 2 min, 15 min, 1 h), then manual review queue.
- [ ] Reconciler for stuck attempts; runs with a lock so only one instance processes at a time.
- [ ] Refund timeout → Refund Status before retry.
- [ ] Graceful message to the user for failure/cancel; never a raw stack trace.

## Logging, audit, privacy
- [ ] Every gateway request/response and state change stored (append-only) with masking: all credentials (app_secret, store_passwd, private keys, signature keys, passwords), Authorization headers, tokens → `****`; wallet numbers → last 4 digits.
- [ ] Correlation ID across initiate → callback → execute → events.
- [ ] Logs retained per policy; gateways (e.g. bKash) may ask for them during validation.
- [ ] Agreement IDs encrypted at rest if stored.

## Access control
- [ ] Refund and manual-settlement endpoints restricted to authorised staff roles, with audit trail (who, when, why).
- [ ] Rate limiting on initiate and callback endpoints.
- [ ] HTTPS everywhere with a valid certificate; HSTS on the site.

## Observability
- [ ] Metrics: initiations, success/fail/cancel rates, Execute latency, ambiguous count, pending-verification backlog, token grant count.
- [ ] Alerts: spike in failures, gateway auth errors (e.g. bKash 2001), pending backlog older than X, gateway 5xx/503s.
- [ ] Error tracking (Sentry etc.) with PII scrubbing.

## Reconciliation and finance
- [ ] Daily reconciliation of PAID attempts vs each gateway's merchant portal / settlement report; mismatches flagged.
- [ ] Ledger/accounting entries (if the system has a ledger) written once per PAID and per refund.
- [ ] Gateway fees/charges captured if the business needs them.

## Testing
- [ ] Unit tests with mocked HTTP: success, cancel, failure, insufficient balance, debit block, wrong PIN, Execute timeout → Query success / Query initiated, double callback, concurrent callbacks, token expiry, auth error retry, refund partial/full/timeout.
- [ ] Sandbox end-to-end run with test wallets; request/response logs saved for gateway validation.
- [ ] Load/concurrency test of the callback guard if traffic is significant.
