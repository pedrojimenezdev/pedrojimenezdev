# Hi, I'm Pedro Jimenez 👋

**Senior full-stack & AI engineer** · Santiago, Dominican Republic 🇩🇴

I build production **LLM systems, AI agents and full-stack products** — the part after the demo: evals, cost ceilings, tenant isolation, structured output that actually parses.

By day I'm a senior engineer at **InvestorFlow** (real estate asset management SaaS), where I designed and built an AI insights agent on Azure OpenAI with its own LLM evaluation harness, and own an LLM insights pipeline (Python · Snowflake · Salesforce · Kubernetes) serving institutional investment firms. On my own, I ship products and client work end to end.

> Every project below has a full case study — problem → architecture → what shipped — on **[pedrojimenez.dev/work](https://pedrojimenez.dev/work)**.

---

## Open source

### [hardrail](https://github.com/pedrojimenezdev/hardrail) — the hard parts of AI agents, open
Dependency-free TypeScript toolkit for production agents, extracted from real client work. On npm as [`hardrail`](https://www.npmjs.com/package/hardrail) · [case study](https://pedrojimenez.dev/work/hardrail).

- **Budget guardrails** — token and cost ceilings checked *before* every model call, so a runaway tool loop can't become an invoice
- **Reliable structured output** — strips fences, validates against your schema, re-asks with the exact error
- **Typed tool calling** — every call checked against the tool's JSON Schema before `run()` sees it; loop detection and human-in-the-loop approvals
- **Tenant-safe RAG** — vector search scoped per tenant by construction
- **Run reports** — per-step timing, tokens, cost and tool outcomes
- Anthropic + any OpenAI-compatible provider (DeepSeek, OpenRouter, OpenAI), with streaming · 89 tests · CI

## Featured work

| Project | What it is | Stack | Case study |
|---|---|---|---|
| **Melow** | Multi-tenant AI agent platform on WhatsApp and web, grounded in each client's documents — plus a dental copilot that charts an odontogram from speech | Fastify · Next.js · Qdrant · BullMQ · Vapi | [read →](https://pedrojimenez.dev/work/melow) |
| **C21 Perdomo** | Headless 4-language real estate site over WordPress (~1,400 listings) where routing *is* the SEO architecture; sitemap coverage ~99% in every locale | Next.js 16 · next-intl · headless WordPress | [read →](https://pedrojimenez.dev/work/c21-perdomo) |
| **[Social Command Center](https://github.com/pedrojimenezdev/social-ai-app)** | Telegram bot → one-prompt posts to Instagram, LinkedIn, Facebook and X, with AI images that render text correctly. ~1–9¢ per post | Bun · grammY · fal.ai · SQLite | [read →](https://pedrojimenez.dev/work/social-command) |
| **Cabarete Villas** | Villa rentals with two-way iCal sync (Airbnb/VRBO), PayPal direct booking and AI bilingual listings | Next.js · PayPal · iCal | [read →](https://pedrojimenez.dev/work/cabarete-villas) |
| **[MoneyGuard](https://github.com/pedrojimenezdev/MoneyGuard)** | Offline-first budgeting app for a cash-heavy market: on-device receipt OCR and an AI intervention engine | Flutter · FastAPI · DeepSeek | [read →](https://pedrojimenez.dev/work/moneyguard) |
| **Ruleta** | Offline-first prize wheel for brand activations that can never over-award inventory | Flutter · Hive | [read →](https://pedrojimenez.dev/work/ruleta) |
| **[LuxeDrive](https://github.com/pedrojimenezdev/car-next)** | Car-rental SaaS prototype: fleet, bookings, role-based access and a KPI dashboard | Next.js · MongoDB · NextAuth · Jest | [read →](https://pedrojimenez.dev/work/luxedrive) |
| **[pedrojimenez.dev](https://pedrojimenez.dev)** | This portfolio + a live AI concierge that scopes projects | Next.js · Cloudflare Workers · OpenRouter | — |

Client repos stay private; the reusable AI core is public in **hardrail**.

## What I work with

- **AI engineering** — Claude & OpenAI APIs, Azure OpenAI, DeepSeek · agents & tool calling · RAG (Qdrant) · LLM evals & LLM-as-judge · Langfuse · MCP · Vapi voice
- **Full-stack** — TypeScript, React, Next.js, Node (Fastify, Express, NestJS), Python (FastAPI), .NET, Flutter
- **Data & infra** — PostgreSQL, Prisma, Redis/BullMQ, Snowflake, Azure, Cloudflare Workers, Kubernetes, Terraform, Docker, GitHub Actions
- **Daily tools** — Claude Code, Cursor, Google Antigravity, nodeterm for running agents in parallel

## Currently

- 🤝 Open to **remote roles and contracts** — applied AI, AI agents, senior full-stack
- 🌱 Learning **Go** and **PyTorch**
- ⚡ Fun fact: I write metal riffs and boleros on the same guitar 🎸

## Find me

- **Website** → [pedrojimenez.dev](https://pedrojimenez.dev) · **Case studies** → [/work](https://pedrojimenez.dev/work) · **Notes** → [/notes](https://pedrojimenez.dev/notes)
- **LinkedIn** → [pedro-jimenez-97343653](https://www.linkedin.com/in/pedro-jimenez-97343653/)
- **Email** → [hello@pedrojimenez.dev](mailto:hello@pedrojimenez.dev)
