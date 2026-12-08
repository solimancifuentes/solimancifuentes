# Soliman Cifuentes

Senior Technical Support Engineer in Guatemala City. I debug customer-facing production issues across APIs, webhooks, tracking scripts, SSO, and databases, and build the integrations, scripts, and MCP servers that solve them.

10+ years in customer support, operations, and team leadership, including 4+ years in escalated SaaS support and about 5 years writing Python and JavaScript/TypeScript alongside customer-facing roles. Bilingual English and Spanish, UTC-6 year-round, with global remote experience across US and EU teams.

Open to Senior Technical Support, Developer/AI Support, Integrations, and Forward Deployed Engineer roles (remote from Guatemala, or with relocation and travel).

## Shipped work and open source

- **Official WhatConverts MCP server** ([docs](https://www.whatconverts.com/api/mcp/) · [setup guide](https://www.whatconverts.com/help/docs/integrations/ai-assistants/connect-whatconverts-to-ai-assistants/)) · `TypeScript`, `Node.js`, `Zod`, `Vitest`
  Started independently in March 2026, wrote the first TypeScript tools, shipped merged fixes, and led the build and release by directing AI coding agents from written specs. Added schema validation, retries, request cancellation, concurrency limits, credential checks, secret redaction, automated tests, and releases. Validated across Claude Desktop (macOS, Windows, Linux), Claude Code, ChatGPT/Codex, Cursor, and Grok Bot. Launched November 10, 2026 as WhatConverts' official remote OAuth integration, plus a Claude Desktop extension and local versions for Codex and Cursor.
- **[GCLID Decoder](https://solimancifuentes.com/resources/gclid-decoder)** ([source](https://github.com/solimancifuentes/gclid-decoder) · [MCP server](https://github.com/solimancifuentes/gclid-decoder-mcp)) · `TypeScript`, `Node.js`, `Vercel`, `Zod`, `Vitest` · MIT
  Live web app and `POST /api/decode` endpoint that decodes legacy, short, and nested long Google Ads click IDs into UTC and local timestamps without storing or logging submitted IDs, plus a local read-only stdio reference MCP server with Zod validation, `AbortSignal` cancellation, FIFO concurrency control, redaction, and Vitest protocol tests.
- **[skills](https://github.com/solimancifuentes/skills)** · `Python 3`, `Markdown` · MIT
  13 provider-neutral AI agent skills (`agentskills.io` spec) for writing, research, design-system extraction, and workflow audits, including `slopx` (fact-preserving editorial checks in Python 3) and `ai-slop-detector` (Python tests). Install: `npx skills add solimancifuentes/skills`
- **[pstack-codex](https://github.com/solimancifuentes/pstack-codex)** · `Python`, `TypeScript`, `Markdown` · MIT
  Independent adaptation of [Lauren Tan's](https://x.com/poteto) `pstack` workflow for OpenAI Codex, with custom marketplace packaging and a standard-library Python CLI (build, install, update, and rollback with SHA-256 verification, file locking, and `unittest` suites). Supported release: `v0.1.0` (54 skills).
- **[buildsolid](https://github.com/solimancifuentes/buildsolid)** · `Markdown`, `Python 3.10+` · Apache 2.0
  Spec-driven Markdown framework for planning, building, and verifying software with AI coding agents: 14-stage lifecycle, 18 skills, 20 templates, and 3 optional Python helpers (read-only GitHub PR observer, task/receipt checker, Git worktree inventory). Current prerelease: [v0.6.0](https://github.com/solimancifuentes/buildsolid/releases).
- **[Spanish AI course](https://curso-ia.soliman-cifuentes.chatgpt.site/)**
  18 free lessons with exercises and saved progress, used by students at a private university in Guatemala.

## Track record

- **WhatConverts, Senior Technical Support Engineer** (contract, Jun 2024–Nov 2026; promoted L3 to L4 in Jul 2025): Built a Chat4Business shadow-DOM integration from public docs that helped a ~200-client marketing agency onboard ~50 clients. Maintained 100% monthly CSAT from June 2024 through August 2026 on about 40 rated tickets per month. Debugged escalations across JavaScript, GTM, REST APIs, webhooks, MySQL, and Google/Meta/Bing Ads; wrote Python tools with `requests`, Playwright, and `pandas`; tuned prompts, tools, and evals for Zoho SalesIQ and Intercom Fin chat agents; joined ~50 Meta Ads calls and trained ~30 staff across Sales, CS, and Support.
- **BoostUp.ai (now Terret), Backend Technical Support Engineer** (contract, Aug 2023–Jun 2024): Traced source code, Datadog, and Sentry to fix data-integrity issues in product code and AI/ML email-and-calendar-to-Salesforce matching pipelines; reconciled Salesforce, MongoDB, and Snowflake. Configured SAML SSO for enterprise customers including Teradata and Cloudflare and provisioned 10,000+ users across Okta, Microsoft Azure (IdP), Rippling, and JumpCloud. Wrote SSO and Google mail/calendar guides that cut repeat tickets in those areas by 80% within 3 months.
- **Smartly.io, Technical Support Engineer** (contract, Oct 2022–Aug 2023): Resolved ad delivery, attribution, and API issues (Google, Meta, TikTok, Snapchat, Pinterest; Chrome DevTools, Elasticsearch, Kibana) for enterprise customers including Uber, Adobe, Spotify, Canva, and Expedia. 98% CSAT.
- **Earlier experience** (Feb 2015–Oct 2022): Senior Support Engineer at HCL Technologies (Xerox digital printing R&D escalations), plus GoTo, Airbnb, TELUS International, Conduent, Capgemini, and Fitbit (Operations Team Lead for ~25 people).

Full timeline and training (HarvardX CS50W, MongoDB Python Developer Path, DeepLearning.AI Spec-driven Development with Coding Agents, Universidad Galileo Diploma in Astronomy and Astrophysics, 2024) on [solimancifuentes.com/resume](https://solimancifuentes.com/resume).

## Stack

- **Languages & web:** TypeScript, JavaScript, Python, SQL, Node.js, Next.js, Playwright, pandas
- **Integrations & auth:** REST APIs, webhooks, OAuth, SAML SSO (Okta, Azure IdP, Rippling, JumpCloud), GTM, Zapier, Make
- **Data & diagnostics:** MySQL, PostgreSQL, MongoDB, Snowflake, Chrome DevTools, Datadog, Sentry, Elasticsearch, Kibana, Vitest, GitHub Actions
- **AI tooling:** Model Context Protocol (MCP), Claude, OpenAI Codex, Zoho SalesIQ, Intercom Fin, spec-driven workflows

## Elsewhere

[Writing](https://solimancifuentes.com/writing) · [Agent workflow dissection](https://solimancifuentes.com/resources/dissection) · [Agent and bot org chart](https://solimancifuentes.com/resources/bots) · [Photography](https://solimancifuentes.com/photography) (108M+ views, 600K+ downloads on Unsplash)

[Website](https://solimancifuentes.com) · [Resume](https://solimancifuentes.com/resume) · [LinkedIn](https://www.linkedin.com/in/solimancifuentes/) · [X (@solimancf)](https://x.com/solimancf) · [Email](mailto:business@solimancifuentes.com)
