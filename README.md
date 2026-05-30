<h1 align="center">Querion</h1>

<p align="center">
  <strong>The Science of Querying AI</strong><br/>
  A modular AI development infrastructure platform — optimize, secure, route, and govern AI prompts across the entire LLM lifecycle.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/FastAPI-async-009688?logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/SQLAlchemy-2.x_async-D71F00" alt="SQLAlchemy"/>
  <img src="https://img.shields.io/badge/Next.js-App_Router-000000?logo=nextdotjs&logoColor=white" alt="Next.js"/>
  <img src="https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/PostgreSQL-15-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/Redis-7-DC382D?logo=redis&logoColor=white" alt="Redis"/>
  <img src="https://img.shields.io/badge/LiteLLM-gateway-FFD21E" alt="LiteLLM"/>
  <img src="https://img.shields.io/badge/MCP-server-7C3AED" alt="MCP"/>
</p>

<p align="center">
  <code>~67,000 lines</code> · <code>7 repositories</code> · <code>5 products</code> · <code>59 API endpoints</code> · <code>23 database tables</code> · <code>built solo</code>
</p>

---

## What is Querion?

Querion is a **production-grade platform** I designed and built that sits between developers and large language models, making every AI interaction better, cheaper, safer, and compliant. It is delivered as **five independently-sellable products** sharing **one foundation library**, reached through **one developer-tooling suite** — seven repositories engineered to work as one system.

It targets three real, expensive problems in the AI industry:

| Problem | What Querion does about it |
|---------|---------------------------|
| 🎯 **Prompt quality** — most users leave model capability on the table | Scores prompts 0–100 on a 5-dimension rubric and rewrites them using proven frameworks (Chain-of-Thought, Few-Shot, Role-Task-Format) |
| 💸 **Token waste** — a large share of tokens in typical sessions are redundant | Semantic compression, multi-provider cost estimation, and cost-optimized model routing |
| 🛡️ **Security & compliance** — prompt injection is the #1 LLM risk; EU AI Act enforcement begins Aug 2026 | Injection/jailbreak detection, PII & secret-leakage scanning, governance policies, and EU AI Act compliance reporting |

> **This is not a wrapper around an AI model.** It is the infrastructure layer — auth, billing, rate limiting, multi-tenant governance, a multi-provider gateway, and developer tooling — that makes AI products work in the real world.

---

## The Five Products

<table>
<tr>
<td width="50%" valign="top">

### 🧠 Optimize
Prompt analysis & scoring, rule-based and LLM-powered optimization, semantic compression, cost intelligence, prompt versioning, A/B testing, and **session intelligence** (multi-turn context awareness).
<br/><sub>FastAPI · Next.js · tiktoken · ONNX</sub>

</td>
<td width="50%" valign="top">

### 🛡️ Secure
Prompt-injection & jailbreak detection (hardened against homoglyph / zero-width evasion) plus PII and secret-leakage scanning with smart redaction.
<br/><sub>FastAPI · Unicode normalization · entropy analysis</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🚦 Gateway
A multi-provider AI gateway built on **LiteLLM as a library**, with automatic optimization + security on every request, AES-256 encrypted provider keys, and circuit-breaker resilience.
<br/><sub>FastAPI · LiteLLM · AES-256-GCM</sub>

</td>
<td width="50%" valign="top">

### 🏛️ Govern
Enterprise governance — policies, role-based access control, append-only audit, cost attribution & chargeback, and **EU AI Act** risk classification + Article 13 reports.
<br/><sub>FastAPI · RBAC · compliance reporting</sub>

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 🎓 Academy
Gamified prompt-engineering education — 45 hands-on challenges across five skill levels, graded live by the Optimize service, with XP, levels, streaks, badges, and a leaderboard.
<br/><sub>FastAPI · Next.js · YAML-driven content</sub>

</td>
</tr>
</table>

### 🧰 Plus a full developer-tooling suite

A **CLI**, an **MCP server** (8 tools for Claude Code / Cursor / Windsurf — the primary distribution channel), a **browser extension** (overlay on ChatGPT / Claude / Gemini / Perplexity), and **two desktop assistants** (Electron + native Python/PyQt6) that bring real-time, Grammarly-style prompt optimization to any text field on the desktop.

---

## Architecture

A clean, layered, multi-service architecture with one strict rule: **products never import from each other — they share exactly one foundation library.**

```
                         USER SURFACES
   Claude Code · Cursor · Windsurf (MCP)   •   Terminal (CLI)
   Browser extension   •   Desktop assistants   •   Web apps
                              │
                              ▼
                       Developer Tooling
              CLI · MCP server · Extension · Desktop
                              │  (all via REST)
                              ▼
   ┌───────────────────── PRODUCT LAYER ──────────────────────┐
   │  Optimize   Secure   Gateway   Govern   Academy           │
   │  (each: independent FastAPI service, own ORM models)      │
   └──────────────────────────┬───────────────────────────────┘
                              │  import as a versioned package
                              ▼
   ┌──────────────────── Foundation (querion-core) ───────────┐
   │  Auth · DB/ORM · Rate limiting · Billing · Feature gates  │
   │  Observability · Shared schemas · Single migration chain  │
   └──────────────────────────┬───────────────────────────────┘
                  ┌────────────┴────────────┐
                  ▼                         ▼
          PostgreSQL (shared)          Redis (cache)
```

**Cross-service calls** flow only in defined directions, each with graceful degradation: the **Gateway** calls Optimize and Secure before forwarding to a provider; **Academy** calls Optimize to grade challenges; **Govern** reads shared usage data for cost attribution. All inter-service calls use scoped service keys, request-ID propagation, and a circuit breaker.

---

## Engineering Decisions That Show Depth

These are the trade-offs I reasoned through and committed to — the kind of decisions that separate a toy project from real infrastructure:

| Decision | Why |
|----------|-----|
| **One shared library as the only coupling point** | Products stay independently deployable while never duplicating auth, billing, or rate limiting. A clean dependency graph with a single direction of import. |
| **Single shared PostgreSQL with one Alembic migration chain** | Governance cost-attribution must read usage written by every product — impractical across separate databases. One migration chain (imported model metadata from all products) keeps the schema consistent. |
| **LiteLLM imported as a library, not run as a subprocess** | Removes a network hop and a second service to operate, and gives fine-grained control over the pre-request optimization/security intercept. |
| **Database-agnostic ORM (no vendor SDK)** | All data access goes through SQLAlchemy against a connection string — swapping the database host is a one-line change, not a rewrite. |
| **MCP server as the primary distribution channel** | Meets developers where they already are (Claude Code, Cursor, Windsurf) instead of forcing a new UI. |
| **Defense-in-depth security** | API keys bcrypt-hashed; provider keys AES-256-GCM encrypted; audit logs append-only and immutable; injection detection normalizes Unicode to defeat evasion. |
| **Graceful degradation everywhere** | Circuit breakers and configurable fallbacks mean one slow dependency never takes down a request path. |

---

## Tech Stack

**Backend** — Python 3.12 · FastAPI · SQLAlchemy 2.x (async) · Pydantic v2 · Alembic · asyncpg · Uvicorn
**Frontend** — Next.js (App Router) · React · TypeScript · Tailwind CSS · shadcn/ui · Monaco Editor
**Data** — PostgreSQL 15 · Redis 7
**AI / ML** — LiteLLM (multi-provider gateway) · tiktoken (tokenization) · ONNX Runtime (intent classification)
**Auth & Billing** — Clerk (JWT) · custom API-key system · Lemon Squeezy
**Developer tools** — Model Context Protocol (TypeScript) · Typer + Rich (CLI) · WXT (browser extension) · Electron · PyQt6
**Observability** — Sentry · PostHog · OpenTelemetry
**Infra** — Docker · Docker Compose · GitHub Actions

---

## Skills Demonstrated

This project is, deliberately, a broad demonstration of full-stack and platform engineering:

- **System design** — a multi-service platform with clear boundaries, a shared foundation, and a sane dependency graph.
- **Backend at scale** — async Python, 59 REST endpoints, 23 relational tables, cursor pagination, partitioned usage events, a single coordinated migration chain.
- **AI engineering** — prompt scoring rubrics, framework detection, semantic compression, intent classification, and a multi-provider LLM gateway with cost-aware routing.
- **Security engineering** — bcrypt key hashing, AES-256-GCM encryption, injection detection with Unicode-normalization evasion defense, PII/secret redaction, immutable audit logs.
- **Multi-tenancy & enterprise** — subscription tiers, feature gates, per-tier rate limiting, RBAC, and EU AI Act compliance reporting.
- **Frontend** — Next.js App Router apps with a Monaco-based prompt workbench, dashboards, and a gamified learning UI.
- **Developer experience** — an MCP server, a polished CLI, a browser extension, and native desktop assistants.
- **Quality** — 42 test files (~5,900 lines), plus a 1,000-line cross-service integration suite that exercises the whole platform end-to-end.

---

## By the Numbers

| | |
|---|---|
| **~67,000** lines of code | **7** Git repositories |
| **5** independent products | **293** source files |
| **59** REST API endpoints | **23** database tables |
| **10** database migrations | **8** MCP tools |
| **45** education challenges | **4** subscription tiers |
| **42** test files · ~5,900 test LOC | **1** developer (design + build) |

---

## Repositories

The platform's source lives in the [**Querion-ai**](https://github.com/Querion-ai) organization. The product repositories are **private**; each contains its own detailed README and internal API documentation.

| Repository | Role |
|-----------|------|
| `querion-core` | Shared foundation — auth, DB, billing, rate limiting, observability |
| `querion-optimize` | Prompt analysis & optimization + session intelligence |
| `querion-secure` | Injection detection & data-leakage scanning |
| `querion-gateway` | Multi-provider AI gateway (LiteLLM) |
| `querion-govern` | Governance, RBAC, audit & EU AI Act compliance |
| `querion-academy` | Gamified prompt-engineering education |
| `querion-devtools` | CLI, MCP server, browser extension & desktop assistants |

---

## Let's Talk

I designed and built Querion end-to-end — architecture, all five backends, the shared library, two frontends, the developer tooling, and the desktop apps.

**If you're a recruiter, collaborator, or just curious** — I'm happy to walk through the architecture, demo the products, or grant access to the private repositories.

### 👉 [**deeprohit.netlify.app**](https://deeprohit.netlify.app)

---

<p align="center"><sub>Querion — modular AI development infrastructure. Built as a demonstration of full-stack platform engineering.</sub></p>
