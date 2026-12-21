# Attribution and Prior Art

`sponsoragent` is an original TypeScript and SvelteKit full-stack application built on open-source web, database, and observability packages (declared in `package.json` workspaces; no third-party source code is vendored):

1. **Backend & Data Stack**: Node.js (`>=22`), Express 5, TypeScript, Zod schema validation, Knex.js migrations on PostgreSQL, `ioredis`, Pino structured logging, Helmet CSP headers, and Stripe webhook verification.
2. **Frontend & Reverse Proxy**: SvelteKit, Vite, and Caddy reverse proxy orchestration via Docker Compose.
3. **Consent-Aware Drip Cadence & Multi-Channel Attribution**: Informed by standard transactional email deliverability practices (explicit unsubscribe/opt-out state, rate-limited drip spacing) and multi-channel audience fit scoring.

## Related Open-Core & Hosted Ecosystem

- [org-brain-generator](https://github.com/Amarel-Taylor-Scott/org-brain-generator) (MIT): Multi-Silo Org Brain generator with continuous `0-100%` analog confidence calibration (`70%` Default Usable Confidence) and MCP server.
- [0-100 Analog Confidence & Contention Grader](https://teleionlabs.com/grader) and [Vault Plans](https://teleionlabs.com/pricing): Continuous `0-100%` confidence/contention grading and Free Sandbox + Pro/Team/Agency Multi-Silo Org Brain vaults.
