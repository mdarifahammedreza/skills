# Ruby / Rails
Map the port/adapter design onto this stack; prefer libraries already in the codebase.
- Port: module with duck-typed adapters in `app/payments/gateways/bkash_gateway.rb`.
- HTTP: Faraday with `timeout: 30`.
- Money: `BigDecimal` / money-rails (cents).
- Locking: `with_lock` / `lock!`, or `where(status: :redirected).update_all(...)` count.
- Token cache/lock: `Rails.cache` (Redis) + `redis-lock`.
- Jobs: Sidekiq + sidekiq-cron / GoodJob cron.
