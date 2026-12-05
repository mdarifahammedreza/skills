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

Layout:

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
