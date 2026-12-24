# SponsorAgent

Full-stack TypeScript and SvelteKit workspace for creator and community sponsorship audits, multi-channel sponsor discovery, drip outreach coordination, and billing workflows across YouTube, Twitch, Discord, Reddit, X/Twitter, and Facebook.

## Architecture

- **Backend (`backend/`)**: Node.js (`>=22`) + Express 5 + TypeScript API (`/health`, `/ready`, `/api/v1/*`), PostgreSQL via Knex migrations/seeds, Redis (`ioredis`), Zod request validation, JWT + cookie session auth, Pino structured logging, Stripe checkout/webhook handlers, and automated email drip services.
- **Frontend (`frontend/`)**: SvelteKit + Vite interface covering `/dashboard`, `/audit`, `/outreach`, `/onboard`, `/try`, `/youtube`, `/twitch`, `/discord`, `/reddit`, `/twitter`, `/facebook`, `/pricing`, `/blog`, and `/settings`.
- **Container Stack**: `docker-compose.yml` + `Caddyfile` running `caddy`, `backend`, `frontend`, and `postgres`.

## Quickstart

```bash
cp .env.example .env

# Launch 4-service local stack via Docker Compose
make dev
make migrate
make seed
```

Workspace build, lint, and test commands:

```bash
npm run build
npm run lint
make test
```

Health & readiness checks:

```bash
curl -s http://localhost/health
curl -s http://localhost/ready
```

## Core Backend Modules (`backend/src/routes/v1`)

| Module | Responsibility |
| --- | --- |
| `auth.ts`, `settings.ts` | Account registration, JWT/cookie sessions, and workspace preferences |
| `audit.ts`, `channels.ts` | Channel inventory, audience metrics, and sponsorship-readiness audits |
| `dashboard.ts`, `email-drip.ts` | Pipeline overview, sponsor outreach cadence, and drip sequence state |
| `checkout.ts`, `waitlist.ts`, `admin.ts` | Stripe checkout/webhooks, onboarding waitlist, and admin telemetry |

## Multi-Silo Analog 0-100 Org Brain Pipeline & Ecosystem

- **Continuous `0-100%` Analog Confidence Calibration (`70%` Default Usable Confidence)**: Sponsor-channel audience fit, engagement stability, and brand-category alignment span multiple social silos. Calibrate sponsor-fit and channel-audit signals onto a continuous `0-100%` (`0-100`) Analog Confidence and Epistemic Contention scale centered on **`70%` (`70/100`) Default Usable Confidence** - retaining emerging or cross-platform contested matches in the analog manifold with their exact `0-100` score rather than dropping prospects behind binary filters.
- **[org-brain-generator](https://github.com/Amarel-Taylor-Scott/org-brain-generator)** (MIT): Pure-stdlib Multi-Silo Org Brain workspace generator (`v0.8.0`) with continuous `0-100` Analog Confidence, Signal Strength, and Epistemic Contention calibration, SCD2 bi-temporal deltas, and zero-dependency STDIO + Streamable HTTP `/mcp/v1` MCP server.
- **[GitHub Portfolio Org Brain Playground](https://amarel-taylor-scott.github.io/playgrounds/github-portfolio-org-brain/)**: Interactive browser playground exploring multi-silo `0-100` analog confidence and contention across open-source repositories.
- **[GitHub Multi-Silo Org Brain Example](https://teleionlabs.com/examples/github-org-brain)**: Reference walkthrough fusing CodeGraph, DocGraph, and operational GTM silos in an analog `0-100` Org Brain.
- **[0-100 Analog Confidence & Contention Grader](https://teleionlabs.com/grader)**: Live grader scoring outreach briefs, channel audits, and cross-silo epistemic contention on a continuous `0-100%` scale (`70%` Default Usable Confidence).
- [Teleion Labs](https://teleionlabs.com/): Your Org Brain is a combined graph and vector database that supercharges your bots and agents. [One price.](https://teleionlabs.com/pricing) $49 a month. Customer support. 30-day refund, no questions asked. That's it.
- Agent integration & references: [SKILL.md](SKILL.md), [llms.txt](llms.txt), and [ATTRIBUTION_AND_PRIOR_ART.md](ATTRIBUTION_AND_PRIOR_ART.md).
