# PHP / Laravel (also Symfony, plain PHP)
Map the port/adapter design onto this stack; prefer libraries already in the codebase.
- Port: `interface PaymentGateway`, bind in a ServiceProvider; module under `app/Payments` or a package in `packages/`.
- HTTP: `Http::timeout(30)->acceptJson()` (Laravel) / Symfony HttpClient `timeout`.
- Money: integer minor units or `brick/money`; DB `decimal(14,2)` with `decimal:2` cast.
- Locking: `DB::transaction` + `lockForUpdate()` or conditional `where('status','REDIRECTED')->update()` and check affected rows.
- Token cache/lock: `Cache::lock('bkash-token', 10)->block(5, fn…)` on Redis store.
- Jobs: queued jobs + `schedule->job(ReconcileBkash)->everyFiveMinutes()`.
- Callback route excluded from CSRF only if it's POST; bKash uses GET redirects.
