# Payment module architecture (adapter / ports & adapters)

Goal: checkout code talks to one stable payment interface. Each gateway (bKash, Nagad, SSLCommerz, ...) is one adapter behind it.
Adding Nagad, SSLCommerz or Stripe later = a new adapter + config, no checkout changes.
If the codebase already has a payment abstraction, implement *that* instead and adapt these
ideas to it.

## Contents
1. Module layout
2. The port (gateway interface)
3. Domain types
4. Gateway registry / selection
5. Payment service and state machine
6. Idempotency design
7. Data model
8. Adapter internals (every gateway)
9. Agreements, refunds, auth & capture, webhooks
10. Switching or adding a gateway

## 1. Module layout (rename to match project conventions)

```
payments/                         # separate module/package — create only with user permission
  domain/
    PaymentGateway (port)         # interface every gateway implements
    types                         # Money, PaymentStatus, results, errors
    PaymentStateMachine
  application/
    PaymentService                # initiate, handleCallback, verify, refund
    Reconciler                    # scheduled settling of stuck attempts
    events                        # PaymentSucceeded, PaymentFailed, RefundCompleted
  infrastructure/
    persistence/                  # repositories, migrations
    gateways/
      bkash/                      # one folder per gateway, same shape
        BkashConfig
        BkashTokenManager         # only for token-based gateways
        BkashHttpClient           # raw API calls, timeouts, signing, logging/masking
        BkashAdapter              # implements PaymentGateway, maps gateway ⇄ domain
        BkashErrorMapper
      nagad/ sslcommerz/ ...
      registry                    # gateway name → adapter
  interface/ (or http/)
    routes/controllers            # initiate, callback, webhook, refund (admin)
  tests/
```

For microservices, the same shape can be a standalone payments service exposing initiate/
status/refund APIs and publishing events.

## 2. The port

Language-neutral signature sketch — express it as an interface/protocol/abstract class/trait:

```
interface PaymentGateway {
  name(): string                                   // "bkash"
  capabilities(): Set<Capability>                  // REFUND, PARTIAL_REFUND, SAVED_WALLET, AUTH_CAPTURE, WEBHOOK
  initiate(req: InitiateRequest): InitiateResult   // → redirectUrl, gatewayPaymentId
  confirm(gatewayPaymentId, callbackParams): ConfirmResult   // bKash: Execute
  verify(gatewayPaymentId): VerifyResult           // bKash: Query Payment
  refund(req: RefundRequest): RefundResult
  refundStatus(req): RefundResult
  parseCallback(rawParams): CallbackData           // normalises gateway-specific params
  parseWebhook(headers, body): WebhookEvent        // verifies signature; throws on invalid
}
```

Rules:
- Inputs/outputs are **domain types**, never bKash JSON.
- Results carry a normalised outcome: `SUCCEEDED | FAILED | CANCELLED | PENDING | UNKNOWN`, plus `gatewayTransactionId`, `amount`, `currency`, `failureCode`, `failureMessage`, and `raw` (masked) for audit.
- Adapters never touch orders or the DB; the service owns state.
- Gateway-specific extras (bKash `payerReference`, `agreementID`) go in a `metadata` map.

## 3. Domain types

- `Money { amountMinor: int64 | decimal, currency: "BDT" }` — one canonical representation.
- `PaymentStatus`: `CREATED, REDIRECTED, EXECUTING, PAID, FAILED, CANCELLED, PENDING_VERIFICATION, EXPIRED, REFUND_PENDING, PARTIALLY_REFUNDED, REFUNDED`.
- Errors: `GatewayTimeout`, `GatewayUnavailable`, `GatewayAuthError`, `GatewayValidationError`, `GatewayDeclined`, `GatewayAmbiguous`. Callers decide by type, not by message strings.

## 4. Registry / selection

`registry.get("bkash")` returns the adapter configured for the current environment/tenant.
Gateway choice comes from the order or config, stored on the payment attempt so verify/refund
always go to the gateway that took the money. Feature flags can enable/disable gateways
without deploys.

## 5. Payment service and state machine

Allowed transitions (anything else is rejected and logged):

```
CREATED → REDIRECTED → EXECUTING → PAID
                  ↘ CANCELLED     ↘ FAILED
                  ↘ FAILED        ↘ PENDING_VERIFICATION → PAID | FAILED
REDIRECTED → EXPIRED (reconciler, after Query says Expired/Initiated past window)
PAID → REFUND_PENDING → PARTIALLY_REFUNDED | REFUNDED
```

Implement transitions as a conditional update inside a transaction, e.g.
`UPDATE payment_attempts SET status='EXECUTING', version=version+1 WHERE id=? AND status='REDIRECTED'`
— if 0 rows changed, someone else already moved it; read current state and return it.

Side effects of PAID (mark order paid, reduce stock, send email, write ledger) run once:
either in the same DB transaction as the PAID transition, or via a transactional outbox row
consumed by a worker. Never fire them from the callback handler before PAID is committed.

## 6. Idempotency design

| Boundary | Mechanism |
|---|---|
| Client → initiate | `Idempotency-Key` header (or orderId+attempt rule). Store key + response hash; replay returns the same result. One active attempt per order unless the previous one is terminal. |
| You → bKash Create | Fresh unique `merchantInvoiceNumber` per attempt (e.g. `ORD123-A2`); unique DB constraint. Retry Create only with a new invoice number. |
| Callback → Execute | State machine guard (REDIRECTED→EXECUTING) + unique `payment_id`. |
| Execute ambiguity | Query, never re-Execute. |
| Fulfilment | Outbox / once-only transition. |
| Webhook | Unique on SNS `MessageId` and `trxID`; ignore duplicates with 200 OK. |
| Refund | Own refund row with idempotency key; on timeout call Refund Status before retrying. |

## 7. Data model (adapt to existing tables)

```
payment_attempts
  id (uuid) PK
  order_id FK, gateway VARCHAR, status ENUM, version INT
  amount DECIMAL(14,2) / amount_minor BIGINT, currency CHAR(3)
  merchant_invoice_number UNIQUE
  gateway_payment_id UNIQUE NULL      -- bKash paymentID
  gateway_trx_id UNIQUE NULL          -- bKash trxID
  gateway_agreement_id NULL
  idempotency_key UNIQUE NULL
  failure_code, failure_message
  payer_masked VARCHAR NULL           -- last 4 digits only
  metadata JSON
  created_at, updated_at, executed_at, settled_at

payment_events (append-only audit)
  id, payment_attempt_id FK, type (STATE_CHANGE|GATEWAY_REQUEST|GATEWAY_RESPONSE|CALLBACK|WEBHOOK),
  from_status, to_status, payload_masked JSON, created_at

refunds
  id, payment_attempt_id FK, amount, reason, status, gateway_refund_trx_id UNIQUE NULL,
  idempotency_key UNIQUE, raw_masked JSON, created_at, updated_at

saved_payment_methods (if agreements are used)
  id, user_id FK, gateway, gateway_agreement_id (encrypted at rest), payer_masked, status, created_at

outbox (if not already present)
  id, aggregate_id, event_type, payload JSON, published_at NULL
```

Indexes: `(status, updated_at)` for the reconciler; `(order_id)`.

## 8. Adapter internals (every gateway)

Each adapter is split the same way; gateway specifics live in `references/gateways/<name>`.

- **Config**: base URL, API version, credentials, callback/IPN URLs, timeout (30 s default) — from env/secret manager, validated at startup; sandbox and production can never be mixed.
- **Auth/token manager** (if the gateway uses tokens): shared cache + distributed lock, refresh before expiry, invalidate and retry once on auth error.
- **HTTP client**: headers/signing, timeout, version → paths/field names, masked request/response logged into `payment_events`, transport failure distinguished from gateway error body.
- **Error mapper**: gateway code → domain outcome using that gateway's error table; unknown codes → `UNKNOWN`.
- **Adapter**: implements the port; `confirm`/`verify` validate status + amount + currency + reference against the DB before returning `SUCCEEDED`; `parseCallback`/`parseWebhook` verify signatures/hashes where the gateway provides them and allow-list params.

Gateway-specific internals: bKash → `gateways/bkash/adapter-notes.md`; others → the "Adapter mapping" section of `gateways/<name>.md`.

## 9. Other flows

**Agreement / tokenized saved wallet** (bKash example): create agreement → redirect → callback → execute agreement → store agreementID (encrypted) in `saved_payment_methods`. Later payments use the agreement (v1.2 mode 0001). Provide "remove bKash wallet" which calls cancel agreement. Expose via capability `SAVED_WALLET`.

**Refunds**: admin/back-office only, authorised and audited. Check `amount ≤ paid − already refunded`; up to 10 partial refunds; typically within ~60 days; same refund not repeated within ~10 min; timeout → Refund Status.

**Auth & Capture**: only if the gateway enabled it for the merchant; adds `capture`/`void` to the port behind capability `AUTH_CAPTURE`.

**Webhook (SNS-style)**: verify signature (SigningCertURL must be https on an amazonaws.com host; verify per SignatureVersion), handle `SubscriptionConfirmation` by visiting `SubscribeURL`, dedupe, then trigger `verify()` for the matching attempt rather than trusting the payload blindly.

## 10. Switching or adding a gateway

1. Implement `PaymentGateway` for the new provider in `gateways/<name>/`.
2. Register it; add config/env.
3. Enable per environment/tenant via config or feature flag.
4. No change to checkout/order code. Existing attempts keep their original `gateway` for verify/refund.
