# Go
Map the port/adapter design onto this stack; prefer libraries already in the codebase.
- Port: `type PaymentGateway interface {...}` in `internal/payments/domain`; adapter in `internal/payments/gateways/bkash`.
- HTTP: `http.Client{Timeout: 30 * time.Second}` and `context.WithTimeout`.
- Money: `int64` minor units or `shopspring/decimal`.
- Locking: `tx.QueryRow("SELECT ... FOR UPDATE")` or `UPDATE ... WHERE status='REDIRECTED'` + `RowsAffected()`.
- Token cache/lock: go-redis + `SETNX` lock or `redsync`; `singleflight` inside one process.
- Jobs: ticker goroutine with leader lock, or external cron/K8s CronJob.
