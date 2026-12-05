# Skills

Claude Code skills, kept in git so they can be installed once and updated with `git pull`.

## Skills in this repo

| Skill | What it does |
|---|---|
| [`bd-payments`](bd-payments/) | Integrates Bangladeshi and BD-relevant payment gateways into any language or framework behind one switchable payment adapter, with idempotency and security rules for handling money. |

## Install

Clone once:

```bash
git clone git@github.com:mdarifahammedreza/skills.git ~/skills-repo
```

**All projects (global)** — symlink so `git pull` updates the skill:

```bash
mkdir -p ~/.claude/skills
ln -s ~/skills-repo/bd-payments ~/.claude/skills/bd-payments
```

**One project (shared with the team through that project's repo)** — copy it in:

```bash
cd /path/to/your-project
mkdir -p .claude/skills
cp -r ~/skills-repo/bd-payments .claude/skills/
```

**Update:**

```bash
cd ~/skills-repo && git pull
```

(Copies made with `cp` must be copied again after pulling.)

**Check:** start `claude` in a new session and run `/skills`; `bd-payments` should be listed.
Or just ask, e.g. "add bKash payment to this project" — the skill explores the codebase first,
then shows a plan and waits for approval before writing code.

If you previously installed `bkash-skill` or `bkash-pgw`, remove them; `bd-payments` replaces both.

## bd-payments

### What it can do

- **New integration** — add any supported gateway to an existing project in any language or
  framework (Node/TS, Python, PHP/Laravel, Go, Java/Kotlin, .NET, Ruby, mobile backends, serverless).
- **Add or switch gateways** — puts every gateway behind one payment interface, so adding Nagad or
  SSLCommerz next to bKash (or replacing one) doesn't touch checkout code.
- **Choose a gateway** — compares direct wallets vs aggregators, refund/recurring support and docs
  availability, then recommends.
- **Full payment lifecycle** — one-time payments, saved wallets/agreements, refunds, IPN/webhooks,
  a reconciler for stuck payments, and the database tables and constraints for all of it.
- **Debug an existing integration** — double charges, orders stuck in pending, callback/IPN
  failures, token or signature errors.
- **Security review and go-live prep** — walks the security checklist, sandbox test steps, and what
  each gateway's validation/UAT will ask for.
- **Quick questions** — "what does bKash error 2062 mean?", "how do I verify an SSLCommerz IPN?" —
  answered from the references without starting the full workflow.

### What it will not do

- Write code before you approve a plan.
- Mark an order paid from the redirect/callback alone — it always verifies server-side.
- Put credentials, private keys or tokens in frontend or mobile code.
- Invent API fields, endpoints or error codes — unknowns are flagged and confirmed with you.
- Sign up for gateways or obtain credentials for you — you get those from the provider.

### How a session goes

1. **Explore** the codebase (read-only): stack, existing payment code, order flow, infrastructure.
2. **Inspect** the data model: orders, payments, money types, constraints.
3. **Plan — approval gate 1.** It asks only what it couldn't find, then shows the plan: files,
   migrations, env vars, routes, security and failure handling, tests. It stops and waits.
4. **Revise — approval gate 2.** You request changes until you approve. Changes that would put
   money at risk get one clear warning and a safe alternative.
5. **Implement** in a fixed order, run your tests/lint, walk the security checklist, and hand over
   env vars, migration commands and sandbox test steps.

### Example prompts

```
add bKash payment to this project
add Nagad as a second gateway next to bKash
which BD payment gateway should we use for subscriptions?
add SSLCommerz with IPN and refunds
our bKash payments sometimes stay pending, find out why
review our payment code before go-live
how do I verify an aamarPay payment server-side?
```

### Before you start

- **Sandbox credentials** for the gateway(s) you want (each reference's onboarding section says
  how to get them). The skill can build without them, but you can't test end to end.
- **Partner-only docs** (Nagad guide PDF, Upay merchant PDF, DBBL docs): if you have them, give
  them to Claude — your official docs override the skill's references.
- **Which flows you need:** one-time payment, saved wallet, refunds, webhooks, subscriptions.
- **Where the code should live:** the skill asks permission before creating a separate
  `payments/` module.

### Gateways

Supported gateways, with the API version each reference was built against
(snapshot **2026-12-05**; full details in [`bd-payments/VERSIONS.md`](bd-payments/VERSIONS.md)):

| Gateway | Type | API version | Confidence |
|---|---|---|---|
| bKash | Direct wallet | Tokenized Checkout v1.2.0-beta / v2 | medium |
| Nagad | Direct wallet | `X-KM-Api-Version: v-0.2.0` | medium |
| SSLCommerz | Aggregator | v4 | medium-high |
| aamarPay | Aggregator | unversioned | medium |
| ShurjoPay | Aggregator | 2.0 | medium |
| PortPos (formerly PortWallet) | Aggregator | v2 | medium |
| UddoktaPay | Self-hosted verification panel | unversioned | medium |
| Paddle Billing | International merchant-of-record | `Paddle-Version: 1` | high |
| Upay | Direct wallet (partner-only docs) | V4.1.0 | medium |
| Rocket (DBBL) | No public API — use an aggregator | — | low |
| TAP (Trust And Pay) | No public API — use an aggregator | — | low |

### Layout

```
bd-payments/
  SKILL.md                      # workflow, money-safety rules, gateway table
  VERSIONS.md                   # API versions, docs dates, official links, refresh steps
  references/
    adapter-architecture.md     # payment port, state machine, idempotency, data model
    security-production.md      # pre-handover security checklist
    gateways/                   # one reference per gateway (bkash/ is a folder)
    lang/                       # stack-specific notes (Node/TS, Python, PHP, Go, Java, .NET, Ruby, mobile, serverless)
```

## Conventions for API skills

- Every gateway/API reference starts with a header: **Researched** date, exact **API version**,
  **docs last updated** date, and **confidence**.
- Every reference lists the provider's **official documentation links** near the top.
- Anything not confirmed in official sources is marked `(unverified)`; never invent fields,
  endpoints or codes.
- When refreshing a reference: re-read the official docs, update its header and `VERSIONS.md`,
  and name the gateway and new version in the commit message.

The references summarise public documentation and SDKs as of the research date. Payment APIs
change — confirm details against the official docs and your onboarding material before going
live.
