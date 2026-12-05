# Node.js / TypeScript (Express, NestJS, Fastify, Next.js API routes)
Map the port/adapter design onto this stack; prefer libraries already in the codebase.
- Port: `interface PaymentGateway`; NestJS → provider token + module (`PaymentsModule`, `BkashModule`).
- HTTP: `fetch` with `AbortSignal.timeout(30000)`, or axios `timeout: 30000`. Never retry Execute in interceptors.
- Money: integer paisa (`bigint`/number of minor units) or `decimal.js`; format with `toFixed(2)` only at the boundary.
- Locking: Prisma `$transaction` + conditional `updateMany({ where: { id, status: 'REDIRECTED' } })` and check `count`; TypeORM/Knex `FOR UPDATE`.
- Token cache/lock: Redis (`ioredis`) + `SET key val NX PX` lock or Redlock; fallback DB row.
- Jobs: BullMQ repeatable job, `@nestjs/schedule`, or cron; serverless → scheduled function.
- Validation: zod/class-validator on callback params.
- Next.js: keep bKash code in server-only modules (`import 'server-only'`), route handlers for initiate/callback; never in client components or `NEXT_PUBLIC_*` env.
