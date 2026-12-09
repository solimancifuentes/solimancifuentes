# Soliman Cifuentes

Senior Technical Support Engineer in Guatemala City. I debug customer-facing production issues across APIs, webhooks, tracking scripts, SSO, and databases, and build the integrations, scripts, and MCP servers that solve them.

10+ years in customer support, operations, and team leadership, including 4+ years in escalated SaaS support and about 5 years writing Python and JavaScript/TypeScript alongside customer-facing roles. Bilingual English and Spanish, UTC-6 year-round, with remote experience across US and EU teams.

Open to Senior Technical Support, Developer/AI Support, Integrations, and Forward Deployed Engineer roles (remote from Guatemala, or with relocation and travel).

## Shipped work and open source

- **Official WhatConverts MCP server** (closed source, owned by WhatConverts · [docs](https://www.whatconverts.com/api/mcp/) · [setup guide](https://www.whatconverts.com/help/docs/integrations/ai-assistants/connect-whatconverts-to-ai-assistants/)) · `TypeScript`, `Node.js`, `OAuth`
  Started independently in March 2026, wrote the first TypeScript tools and merged fixes in the WhatConverts MCP repository, and turned written specs into a tested, shipped release using AI coding agents. Validated across Claude Desktop (macOS, Windows, Linux), Claude Code, ChatGPT/Codex, Cursor, and Grok Bot; launched November 10, 2026 as WhatConverts' official remote OAuth integration, plus a Claude Desktop extension and local versions for Codex and Cursor.
- **[GCLID Decoder](https://solimancifuentes.com/resources/gclid-decoder)** ([web app & API](https://github.com/solimancifuentes/gclid-decoder) · [MCP server](https://github.com/solimancifuentes/gclid-decoder-mcp)) · `TypeScript`, `Node.js`, `Vercel` · MIT
  Live web app and `POST /api/decode` endpoint that decodes legacy, short, and nested long Google Ads click IDs into UTC and local timestamps. Never stores or logs submitted IDs, so it is safe to use on client data. Paired with `gclid-decoder-mcp` (`v0.1.0`), a local read-only stdio reference MCP server with Zod validation and Vitest protocol tests.
- **[pstack-codex](https://github.com/solimancifuentes/pstack-codex)** · `TypeScript`, `Python`, `Markdown` · MIT
  Independent Codex port of [Lauren Tan's](https://x.com/poteto) `pstack` workflow: a TypeScript/Markdown skill pack (`v0.1.0`, 54 skills) paired with a Python CLI so installs and updates can be verified and rolled back cleanly.
- **[skills](https://github.com/solimancifuentes/skills)** · `Python`, `Markdown` · MIT
  13 reusable AI coding-agent skills (`v0.1.0`, `agentskills.io` spec) for editorial checks, research, and workflow audits, including `slopx` and `ai-slop-detector` (47 Python tests in CI). Install: `npx skills add solimancifuentes/skills`
- **[buildsolid](https://github.com/solimancifuentes/buildsolid)** · `Markdown`, `Python` · Apache 2.0
  Spec-driven Markdown framework (prerelease [v0.6.0](https://github.com/solimancifuentes/buildsolid/releases)) for planning, building, and verifying software with AI coding agents: 14-stage lifecycle, 18 skills, 20 templates, and 3 optional Python helpers.

## Track record

- **WhatConverts, Senior Technical Support Engineer** (contract, Jun 2024–Nov 2026; promoted L3 to L4 in Jul 2025): Built a Chat4Business shadow-DOM integration from public docs that helped a ~200-client agency onboard 50 clients; maintained 100% monthly CSAT from June 2024 through August 2026 (~40 rated tickets/month); debugged JS/GTM, API, webhook, MySQL, and ad-platform escalations.
- **BoostUp.ai (now Terret), Backend Technical Support Engineer** (contract, Aug 2023–Jun 2024): Traced source code, Datadog, and Sentry to fix product data-integrity issues and reconcile Salesforce, MongoDB, and Snowflake; provisioned 10,000+ users across Okta, Microsoft Azure (IdP), Rippling, and JumpCloud; wrote SSO and Google mail/calendar guides that cut repeat tickets in those areas by 80% within 3 months.
- **Smartly.io, Technical Support Engineer** (contract, Oct 2022–Aug 2023): Resolved ad delivery, attribution, and API issues (Google, Meta, TikTok, Snapchat, Pinterest) for enterprise accounts including Uber, Adobe, Spotify, Canva, and Expedia (98% CSAT).

Full work history (2015–2026) and coursework: [solimancifuentes.com/resume](https://solimancifuentes.com/resume).

## Stack

- **Languages & data:** TypeScript, JavaScript, Python, SQL, Node.js, pandas, MySQL, PostgreSQL (local prototypes), MongoDB, Snowflake
- **Integrations & auth:** REST APIs, webhooks, OAuth, SAML SSO (Okta, Azure IdP, Rippling, JumpCloud), GTM, Zapier, Make
- **Diagnostics & testing:** Chrome DevTools, Datadog, Sentry, Elasticsearch, Kibana, Vitest, Playwright, GitHub Actions
- **AI & support tooling:** Model Context Protocol (MCP), Claude, OpenAI Codex, Zoho SalesIQ, Intercom Fin

## Elsewhere

[Writing](https://solimancifuentes.com/writing) · [Agent workflow dissection](https://solimancifuentes.com/resources/dissection) · [Agent and bot org chart](https://solimancifuentes.com/resources/bots) · [Photography](https://solimancifuentes.com/photography) (108M+ views, 600K+ downloads on Unsplash)

[Website](https://solimancifuentes.com) · [Resume](https://solimancifuentes.com/resume) · [LinkedIn](https://www.linkedin.com/in/solimancifuentes/) · [X (@solimancf)](https://x.com/solimancf) · [Email](mailto:business@solimancifuentes.com)
