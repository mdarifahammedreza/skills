# C# / .NET
Map the port/adapter design onto this stack; prefer libraries already in the codebase.
- Port: `IPaymentGateway`, keyed DI services.
- HTTP: `HttpClient` via `IHttpClientFactory`, `Timeout = 30s`; Polly only for idempotent calls (never Execute).
- Money: `decimal`.
- Locking: EF Core transaction + `FromSql("... FOR UPDATE")`/rowversion concurrency token.
- Token cache/lock: `IDistributedCache` (Redis) + RedLock.net.
- Jobs: Hangfire/Quartz/BackgroundService with distributed lock.
