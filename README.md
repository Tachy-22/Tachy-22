<h1 align="center">Jeffrey Entekume</h1>
<p align="center"><b>AI product engineer: I build AI agents that move real money, and the systems that keep them safe.</b></p>
<p align="center">TypeScript · Python · NestJS · Next.js · LangGraph · Gemini · Postgres · Redis/Valkey · Docker</p>

---

### What I do

I'm the lead engineer on **[Ubiqqo](https://ubiqqo.com)**, a WhatsApp trading desk run by an AI agent. Customers chat to buy and sell crypto, sell gift cards and get paid in naira. I own the whole stack, from the model's prompt down to the payout ledger.

- **AI agents in production.** A tool-using agent (LangGraph and Gemini) that reads photos and voice notes, works out what the customer means, and calls about 30 backend tools to quote, trade and pay out. It runs behind guardrails so the model can't invent a rate, a fee or an outcome.
- **Evals and token budgets.** Eval suites built from real conversations; per-turn token and cost tracking; prompt caching and trimmed tool output to fit more customers into the same model quota.
- **Money that adds up.** A double-entry ledger, payout rails across several payment providers with fallback, reconciliation and balance alerts.
- **Trust and compliance.** KYC and AML with switchable identity providers, step-up 2FA, maker-checker approvals, named permissions, and audit logs on every sensitive action.
- **Shipping safely.** Blue-green deploys with instant rollback, queue workers that only run on the live colour, and expand-then-contract database migrations.
- **Load and reliability.** k6 and Grafana load tests against a copy of production with the real model. That work found the true ceiling (the model's token quota, not our servers) and moved the bottlenecks out of the way.
- **The product around it.** The staff admin app (Next.js), the marketing site and the WhatsApp flows, designed and built end to end.

### How I work

- Ship small, test first, and measure before and after.
- Treat the model as a component to be tested, not magic.
- Every change starts as an issue, and every risky action has a second pair of eyes and an audit trail.

### Stack

**AI:** LangGraph, LangChain, Gemini, tool calling, evals, multimodal input (images and voice)
**Backend:** NestJS, Node.js, Prisma, PostgreSQL, BullMQ, Valkey/Redis, FastAPI
**Frontend:** Next.js, React, TypeScript, Tailwind, Framer Motion
**Infra:** Docker, Caddy, DigitalOcean, GitHub Actions, Cloudflare, k6, Prometheus, Grafana
**Integrations:** WhatsApp Cloud API, payments and payouts, crypto custody, KYC/AML providers

### Reach me

📫 entekumejeffrey@gmail.com · [LinkedIn](https://linkedin.com/in/jeffrey-entekume-330644259/) · [X](https://x.com/entekume_j)

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=tachy-22&show_icons=true&hide_border=true" height="150" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs?username=tachy-22&layout=compact&hide_border=true" height="150" />
</p>
