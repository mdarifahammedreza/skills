# Serverless (Lambda, Cloud Functions, Vercel)
Map the port/adapter design onto this stack; prefer libraries already in the codebase.
- Token cache must be external (Redis/DynamoDB/DB row); in-memory caches reset per cold start.
- Keep function timeout > 30 s bKash timeout + DB work.
- Reconciler as a scheduled function.
