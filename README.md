## Hi there  👋
I'm Divjit (DJ) 

I build software that people actually run their business on.

I own and built Kronus — an AI-powered workforce platform for private security contractors. A Toronto security company runs its daily operations on it: scheduling, GPS-verified clock-ins, NFC patrol verification, payroll, invoicing, and a live client portal. I'm the sole developer across product, frontend, backend, database, security model, and DevOps.

🔭 What I'm working on

Kronus — kronus.space

A B2B SaaS platform that solves a trust problem: security companies bill clients for patrols nobody can prove happened. Kronus makes the physical scan the source of truth, and every number downstream — hours, overtime, invoices, coverage reports — derives from that verified event.

Verification core — GPS-geofenced clock-in/out and NFC/QR patrol scans, revalidated server-side in Postgres triggers, because the person being measured is holding the device doing the measuring
Immutable records — raw punches are never overwritten; corrections are additive and attributed, so the record holds up in a billing dispute
Multi-tenant security — authorization enforced by Postgres Row Level Security, not UI logic
AI service — retrieval-augmented assistant over each site's own post orders and incident history, with hybrid pgvector + full-text search, reciprocal rank fusion, and tenant scoping enforced inside the SQL predicate
Guardrails — RAGAS evals plus a numeric-groundedness assertion gated in CI: every figure in a generated answer must appear in the tool output that produced it. The model phrases answers. It never originates a number.
🛠 Tech I work in

Languages — TypeScript · JavaScript · Python · SQL

Frontend — React · Next.js · Vite · Tailwind CSS · Three.js

Backend — Node.js · Express · FastAPI · Supabase · PostgreSQL · pgvector

AI — LangChain · LangGraph · Claude (AWS Bedrock) · RAG & vector search · LLM evaluation (RAGAS) · prompt engineering

Infra — AWS (Bedrock, ECS) · Docker · Vercel · GitHub Actions · Capacitor

Integrations — Twilio · Stripe · Resend

📦 Other things I've built
GuardLine — a 24/7 WhatsApp AI agent for lone security guards. Classifies incidents in real time, auto-escalates emergencies to supervisors, and generates daily summaries. Node.js, Twilio, Gemini/Claude, Supabase.
Emergency Shift Coverage — an AI dispatch tool that reads shift-request screenshots, geo-matches available guards, and runs automated SMS then voice escalation waves. Cut emergency coverage from 30–60 minutes to under 2.
LLM Cost Autopilot — an ML routing layer that sends each request to the cheapest model that can handle it. 60%+ cost reduction, with LLM-as-judge verification and auto-escalation.
Freelance full-stack — a custom e-commerce platform on Next.js + Stripe, and a website, CRM, and automated booking system for a construction contractor.

Most of my recent work lives in private repositories — commercial product code and client projects. Happy to walk through architecture, decisions, and trade-offs in a conversation.

📫 Reach me

kronus.space · LinkedIn · divjitsingh2001@yahoo.com

Open to full-stack, software engineering, and AI engineering roles — Toronto or remote.
