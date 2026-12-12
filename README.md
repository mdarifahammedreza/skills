# Skills

Agent skills in the open `SKILL.md` format. They work in Claude Code (as a plugin
marketplace), and in OpenAI Codex, Cursor and GitHub Copilot by placing the skill folder where
each tool looks for skills.

## Skills in this repo

| Skill | What it does |
|---|---|
| [`bd-payments`](bd-payments/) | Integrates Bangladeshi and BD-relevant payment gateways into any language or framework behind one switchable payment adapter, with idempotency and security rules for handling money. |

## Install — Claude Code (plugin marketplace, recommended)

Inside Claude Code:

```
/plugin marketplace add mdarifahammedreza/skills
/plugin install bd-payments@reza-skills
```

On Claude Code 2.1.275 or later this also works in one step:

```
/plugin install bd-payments --marketplace mdarifahammedreza/skills
```

Update later with `/plugin marketplace update reza-skills` (or from the `/plugin` menu).

**Whole team, automatically:** commit this to your project's `.claude/settings.json`; teammates
are prompted to install it when they open the project.

```json
{
  "extraKnownMarketplaces": {
    "reza-skills": {
      "source": { "source": "github", "repo": "mdarifahammedreza/skills" }
    }
  },
  "enabledPlugins": {
    "bd-payments@reza-skills": true
  }
}
```

**Check:** run `/skills` in a new session; `bd-payments` should be listed. Or just ask, e.g.
"add bKash payment to this project" — the skill explores the codebase first, then shows a plan
and waits for approval before writing code.

If you previously installed `bkash-skill` or `bkash-pgw`, remove them; `bd-payments` replaces both.
Don't install it both as a plugin and as a copied/symlinked skill — pick one.

## Install — any agent, one command (skills CLI)

The [`skills`](https://skills.sh) CLI installs into Claude Code, Codex, Cursor, Gemini CLI,
GitHub Copilot, OpenCode and many more agents it detects on your machine:

```bash
npx skills add mdarifahammedreza/skills --skill bd-payments -g
```

`-g` installs it for all your projects; leave it out to install into the current project only.
If you already installed the Claude Code plugin, untick Claude Code in the agent list so the
skill isn't loaded twice. Update later with `npx skills update`.

## Install — Codex, Cursor, GitHub Copilot (and Claude Code without plugins)

Clone once, then symlink the skill folder into each tool's skills directory, so `git pull`
updates every tool at once:

```bash
git clone https://github.com/mdarifahammedreza/skills.git ~/skills-repo
```

| Tool | Personal (all projects) | Per project (commit to the repo) |
|---|---|---|
| OpenAI Codex | `~/.agents/skills/` | `.agents/skills/` |
| Cursor | `~/.cursor/skills/` or `~/.agents/skills/` (also reads `~/.claude/skills/`) | `.cursor/skills/` or `.agents/skills/` |
| GitHub Copilot (VS Code, CLI) | `~/.copilot/skills/` | `.github/skills/` |
| Claude Code (without the plugin) | `~/.claude/skills/` | `.claude/skills/` |

Example — Codex and Cursor share `~/.agents/skills`, Copilot gets its own:

```bash
mkdir -p ~/.agents/skills ~/.copilot/skills
ln -s ~/skills-repo/bd-payments ~/.agents/skills/bd-payments
ln -s ~/skills-repo/bd-payments ~/.copilot/skills/bd-payments
```

Per project, copy instead of symlinking so teammates get the files through the project repo:

```bash
mkdir -p .agents/skills && cp -r ~/skills-repo/bd-payments .agents/skills/
```

**Update:** `cd ~/skills-repo && git pull` (copies made with `cp` must be copied again).

Paths are from each tool's docs as of 2026-12; if a tool doesn't pick the skill up, check its
current skills documentation. Each tool asks for approval differently, but the skill's
workflow (explore → plan → wait for approval → implement) is plain instructions and works the
same everywhere.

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

## What this plugin runs and sends

`bd-payments` is instructions and reference documents only (Markdown). It ships no scripts,
hooks, MCP servers or binaries, collects no data and sends nothing anywhere. Code it writes
into your project runs only after you approve the plan, and talks only to the payment
gateways you choose.

## License

[MIT](LICENSE) © Md Arif Ahammed Reza
