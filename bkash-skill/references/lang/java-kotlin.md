# Java / Kotlin (Spring Boot)
Map the port/adapter design onto this stack; prefer libraries already in the codebase.
- Port: interface + `@Component` adapters; select via `Map<String, PaymentGateway>` injection.
- HTTP: `RestClient`/`WebClient` with connect+read timeouts (30 s total budget).
- Money: `BigDecimal` with scale 2, `RoundingMode.HALF_UP` only where business rules say.
- Locking: `@Transactional` + `@Lock(PESSIMISTIC_WRITE)` or `@Version` optimistic locking.
- Token cache/lock: Spring Cache on Redis + Redisson lock.
- Jobs: `@Scheduled` with ShedLock.
