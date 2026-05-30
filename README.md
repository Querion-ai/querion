# Querion — The Science of Querying AI

**Querion** is a modular AI development infrastructure platform. It optimizes, secures, routes, and governs AI prompts across the entire LLM lifecycle. The platform is delivered as **five independently-sellable products**, built on **one shared foundation library**, and surfaced through **one developer-tooling suite** — seven repositories in total, living side by side in this workspace.

> **Positioning:** Querion is not an AI model. It is infrastructure that makes *every* AI tool work better — improving prompt quality, cutting token waste, blocking prompt-injection attacks, and giving enterprises governance and EU AI Act compliance.

---

## Table of Contents

1. [What Querion Does](#what-querion-does)
2. [The Seven Repositories](#the-seven-repositories)
3. [How the Pieces Fit Together](#how-the-pieces-fit-together)
4. [Technology Stack](#technology-stack)
5. [Repository Map & Ports](#repository-map--ports)
6. [Quick Start — Run the Whole Platform Locally](#quick-start--run-the-whole-platform-locally)
7. [Authentication & API Keys](#authentication--api-keys)
8. [Subscription Tiers](#subscription-tiers)
9. [Inter-Service Communication](#inter-service-communication)
10. [Database & Migrations](#database--migrations)
11. [Repository Documentation Index](#repository-documentation-index)
12. [Platform Documentation](#platform-documentation)
13. [Guiding Principles](#guiding-principles)
14. [Project Status](#project-status)

---

## What Querion Does

Querion sits at the intersection of three industry-wide problems:

| Problem | Querion's Answer |
|---------|------------------|
| **Poor prompt quality** — most users leave AI capability on the table | Analyze, score (0–100), and rewrite prompts using proven frameworks (Chain-of-Thought, Few-Shot, Role-Task-Format, …) |
| **Token waste** — a large share of tokens in typical AI sessions are redundant | Semantic compression, cost estimation across providers, and cost-optimized model routing |
| **Security & compliance gaps** — prompt injection is the #1 LLM risk; EU AI Act enforcement begins August 2026 | Injection/jailbreak detection, PII & secret leakage scanning, governance policies, and EU AI Act compliance reporting |

Each capability is owned by a dedicated product, and all of them share a single authentication, billing, rate-limiting, and database layer.

---

## The Seven Repositories

### Foundation

**`querion-core`** — The shared Python library every backend depends on. It is **not** a runnable service and exposes **no HTTP endpoints**. It provides authentication (API keys + Clerk JWT), the database layer (SQLAlchemy + the single Alembic migration chain for the *whole* platform), billing (Lemon Squeezy), rate limiting (Redis sliding window), feature gates per subscription tier, observability (Sentry / PostHog / OpenTelemetry), and the shared Pydantic schemas used across services. Products consume it as a pip package; products never import from each other.

### Products

**`querion-optimize`** *(port 8001)* — The core revenue product. Prompt analysis & scoring, rule-based and LLM-powered optimization, semantic compression, cost intelligence, prompt versioning, A/B testing, and **Session & Context Intelligence** (multi-turn awareness — the competitive moat). FastAPI backend + Next.js frontend.

**`querion-secure`** *(port 8002)* — Prompt-security scanning. Detects prompt-injection and jailbreak attempts (pattern matching hardened against homoglyph and zero-width bypasses) and scans for data leakage — PII, API keys, secrets — with partial redaction. FastAPI backend.

**`querion-gateway`** *(port 8003)* — A multi-provider AI gateway built on **LiteLLM as a library** (not a subprocess). Exposes an OpenAI-compatible chat-completions endpoint that automatically runs prompts through optimization and security scanning before forwarding them to the chosen provider. Provider API keys are stored AES-256-GCM encrypted; circuit breakers provide graceful degradation. FastAPI backend.

**`querion-govern`** *(port 8004)* — Enterprise governance and compliance. Governance policies (banned patterns, minimum quality score, model restrictions, cost limits), role-based access control, append-only audit logs, cost attribution / chargeback, and **EU AI Act** risk classification + Article 13 transparency reports. FastAPI backend.

**`querion-academy`** *(port 8005)* — Gamified prompt-engineering education. 45 hands-on challenges across five skill levels, graded live by the optimize service, with XP, level progression, streaks, badges, and a leaderboard. FastAPI backend + Next.js frontend.

### Developer Tooling

**`querion-devtools`** — No backend service of its own; a suite of clients that talk to the product REST APIs. Includes the **CLI** (`querion`), the **MCP server** (8 tools for Claude Code / Cursor / Windsurf — the primary distribution channel), a **browser extension** (overlay on ChatGPT / Claude / Gemini / Perplexity), a **desktop assistant** (system-wide hotkey + floating optimizer popup), and IDE integration templates.

---

## How the Pieces Fit Together

```
                          USER SURFACES
   Claude Code / Cursor / Windsurf (MCP)   •   Terminal (CLI)
   Browser extension   •   Desktop assistant   •   Web apps
                              │
                              ▼
                       querion-devtools
              CLI │ MCP server │ Extension │ Desktop
                              │  (all via REST API)
                              ▼
   ┌───────────────────── PRODUCT LAYER ──────────────────────┐
   │  optimize   secure   gateway   govern   academy          │
   └──────────────────────────┬───────────────────────────────┘
                              │  (import as pip package)
                              ▼
   ┌──────────────────── querion-core ────────────────────────┐
   │  Auth │ DB/ORM │ Rate limiting │ Billing │ Observability  │
   └──────────────────────────┬───────────────────────────────┘
                  ┌────────────┴────────────┐
                  ▼                         ▼
          PostgreSQL (shared)          Redis (cache)
```

**Cross-product calls** flow only in well-defined directions:

- **gateway → optimize** and **gateway → secure** (pre-request optimization and security scan before forwarding to an LLM provider)
- **academy → optimize** (live challenge grading)
- **govern → shared DB** (reads usage & audit data written by core for cost attribution)

These calls use service-to-service `qr_svc_*` keys, never user keys.

---

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python 3.12 · FastAPI · SQLAlchemy 2.x (async) · Pydantic v2 · Alembic |
| Frontend | Next.js (App Router) · Tailwind CSS · shadcn/ui |
| Database | PostgreSQL 15+ (Supabase-hosted in production) via `asyncpg` |
| Cache | Redis 7+ (rate limiting, sessions, semantic cache) |
| Auth | Clerk (JWT) + Querion API keys (bcrypt-hashed, cost 12) |
| Payments | Lemon Squeezy |
| Gateway | LiteLLM (imported as a library) |
| MCP server | TypeScript / Node.js (`@querion/mcp-server`) |
| CLI | Python · Typer · Rich (`querion-cli`) |
| Desktop assistant | Electron (TypeScript) + a Python alternative |
| Browser extension | TypeScript / WXT |
| Observability | Sentry · PostHog · OpenTelemetry |

> **Supabase is a PostgreSQL host only.** All database access goes through SQLAlchemy against a `DATABASE_URL`. The Supabase client SDK is never used — swapping database hosts is a one-line connection-string change.

---

## Repository Map & Ports

| Repository | Type | Package | Port | Has Frontend |
|-----------|------|---------|------|:---:|
| `querion-core` | Shared library | `querion_core` | — | — |
| `querion-optimize` | Product (FastAPI) | `querion_optimize` | **8001** | ✅ Next.js |
| `querion-secure` | Product (FastAPI) | `querion_secure` | **8002** | — |
| `querion-gateway` | Product (FastAPI) | `querion_gateway` | **8003** | — |
| `querion-govern` | Product (FastAPI) | `govern_api` | **8004** | — |
| `querion-academy` | Product (FastAPI) | `academy_api` | **8005** | ✅ Next.js |
| `querion-devtools` | Tooling suite | — | — | — |

Every backend exposes interactive API docs at `http://localhost:<port>/docs` (Swagger UI) and `/redoc` when running.

---

## Quick Start — Run the Whole Platform Locally

### Prerequisites

- **Python 3.12+**
- **Node.js 20+** (for the MCP server, frontends, browser extension, desktop app)
- **Docker** (for PostgreSQL + Redis)

### 1 — Start infrastructure

PostgreSQL and Redis are defined in the root `docker-compose.yml`. PostgreSQL is published on host port **5433** (mapped to the container's 5432); Redis on **6379**.

```bash
docker compose up -d postgres redis
```

### 2 — Create a Python environment and install the backends

All backends share one virtual environment for local development. Install `querion-core` first (editable), then each product (editable).

```bash
python -m venv querion-core/venv
# Activate it (Windows PowerShell): querion-core\venv\Scripts\Activate.ps1
#                       (bash):      source querion-core/venv/Scripts/activate

pip install -e ./querion-core
pip install -e ./querion-optimize/backend
pip install -e ./querion-secure/backend
pip install -e ./querion-gateway/backend
pip install -e ./querion-govern/backend
pip install -e ./querion-academy/backend
```

> **Important:** if you ever reinstall a product package, reinstall `querion-core` editable again afterward — otherwise pip may pull a published copy that shadows your local source.

### 3 — Run database migrations

The Alembic chain for **every** product lives in `querion-core`. Run it once against the shared database:

```bash
cd querion-core
DATABASE_URL="postgresql+asyncpg://postgres:postgres@localhost:5433/querion" alembic upgrade head
```

This creates all 23 tables across the platform (users, api_keys, usage_events, audit_logs, prompts, sessions, gateway data, governance, academy, …).

### 4 — Configure environment

Each backend reads a `.env` file. Copy each `.env.example` and fill in values. For local development the essential variables are:

```bash
DATABASE_URL=postgresql+asyncpg://postgres:postgres@localhost:5433/querion
REDIS_URL=redis://localhost:6379/0
DEBUG=true
DEV_MODE=true   # optimize only — bypasses auth for quick local testing
```

The gateway additionally needs `GATEWAY_MASTER_KEY` (a 32-byte URL-safe base64 string used to encrypt stored provider keys) and the URLs of the optimize/secure services. See each repo's README for its full variable list.

### 5 — Launch the backends

Each backend is a FastAPI app factory launched with Uvicorn. From each backend directory:

```bash
# optimize (8001)
uvicorn querion_optimize.main:create_app --factory --port 8001
# secure (8002)
uvicorn querion_secure.main:create_app --factory --port 8002
# gateway (8003)
uvicorn querion_gateway.main:create_app --factory --port 8003
# govern (8004)
uvicorn govern_api.main:create_app --factory --port 8004
# academy (8005)
uvicorn academy_api.main:create_app --factory --port 8005
```

Confirm each is healthy:

```bash
curl http://localhost:8001/v1/health   # → {"status":"ok","service":"querion-optimize",...}
```

### 6 — Try it

```bash
curl -X POST http://localhost:8001/v1/analyze \
  -H "X-API-Key: <your-test-key>" \
  -H "Content-Type: application/json" \
  -d '{"prompt":"tell me about AI"}'
# → {"score":35,"breakdown":{...},"gaps":[...],"frameworks":[...]}
```

For the developer tools (CLI, MCP server, desktop assistant), see the **[querion-devtools](https://github.com/Querion-ai/querion-devtools)** repository.

---

## Authentication & API Keys

Every product endpoint authenticates via the shared `querion-core` auth layer, which accepts either:

1. An **`X-API-Key`** header containing a Querion API key, or
2. An **`Authorization: Bearer <jwt>`** header containing a Clerk JWT.

API keys are bcrypt-hashed before storage (only a short plaintext prefix is kept for identification). Three key formats exist:

| Prefix | Purpose |
|--------|---------|
| `qr_live_*` | Production user keys |
| `qr_test_*` | Test user keys |
| `qr_svc_*` | Service-to-service keys (internal calls only — never exposed to users) |

Keys can carry an expiration and can be revoked; the auth layer rejects expired and revoked keys.

---

## Subscription Tiers

Feature access and limits are enforced centrally by `querion-core`'s feature gates. The four tiers:

| Capability | Free | Pro | Team | Enterprise |
|-----------|:---:|:---:|:---:|:---:|
| Requests / minute | 10 | 60 | 120 | 600 |
| Rule-based optimize & analyze | ✅ | ✅ | ✅ | ✅ |
| Security scan | ✅ | ✅ | ✅ | ✅ |
| Batch optimization | — | ✅ | ✅ | ✅ |
| Deep (LLM) optimization | — | ✅ | ✅ | ✅ |
| Session intelligence | — | ✅ | ✅ | ✅ |
| Gateway access | — | ✅ | ✅ | ✅ |
| Governance & compliance | — | — | — | ✅ |

---

## Inter-Service Communication

Cross-product calls use `querion-core`'s internal HTTP client with `qr_svc_*` keys, request-ID propagation, and a circuit breaker. Each caller degrades gracefully when a dependency is unavailable:

| Caller | Dependency | If dependency is down |
|--------|-----------|----------------------|
| gateway | optimize | Forward the original (unoptimized) prompt |
| gateway | secure | Configurable: `permissive` (allow) or `strict` (block) |
| gateway | LLM provider | LiteLLM fails over to the next provider in the chain |
| academy | optimize | Return an error — never auto-pass a challenge |

---

## Database & Migrations

All products share **one** PostgreSQL database. This is deliberate: governance cost-attribution must read usage data written by every product, which is only practical in a shared database.

- **Migrations live only in** `querion-core/src/querion_core/db/migrations/versions/`.
- The Alembic environment imports ORM models from *all* products, so one chain manages the whole schema.
- A product adds its ORM models in its own repo **and** the matching migration file in `querion-core`, in the same change.

Never create migration files inside a product repo.

---

## Repositories

The platform's source lives in the [**Querion-ai**](https://github.com/Querion-ai) GitHub organization. The product repositories are **private**; each contains its own README and internal API documentation.

| Repository | Role |
|-----------|------|
| [querion-core](https://github.com/Querion-ai/querion-core) | Shared foundation library (auth, DB, billing, rate limiting) |
| [querion-optimize](https://github.com/Querion-ai/querion-optimize) | Prompt analysis & optimization + session intelligence |
| [querion-secure](https://github.com/Querion-ai/querion-secure) | Injection detection & data-leakage scanning |
| [querion-gateway](https://github.com/Querion-ai/querion-gateway) | Multi-provider AI gateway (LiteLLM) |
| [querion-govern](https://github.com/Querion-ai/querion-govern) | Governance, RBAC, audit & EU AI Act compliance |
| [querion-academy](https://github.com/Querion-ai/querion-academy) | Gamified prompt-engineering education |
| [querion-devtools](https://github.com/Querion-ai/querion-devtools) | CLI, MCP server, browser extension & desktop assistants |

> **Requesting access:** the product repositories are private. To request access or discuss the platform, reach out via **[deeprohit.netlify.app](https://deeprohit.netlify.app)**.

---

## Guiding Principles

1. **`querion-core` is the only shared boundary.** Products never import from each other.
2. **Supabase is a PostgreSQL host only.** All DB access is via SQLAlchemy + `DATABASE_URL`; the Supabase client SDK is never used.
3. **Alembic migrations live only in `querion-core`.**
4. **LiteLLM is a library**, imported into the gateway — not run as a separate process.
5. **The MCP server is the primary distribution channel** and must stay functional.
6. **Each product is independently deployable** — one FastAPI service (and optionally one Next.js app) per product.

---

## Project Status

All four planned build phases are complete: the foundation, the optimize product and developer tools, the gateway, deep optimization, governance, academy, and the enterprise/compliance layer. Every backend runs, the full database schema is migrated, the CLI and MCP server are built, and the desktop assistant delivers real-time prompt optimization.

---

## Access & Contact

The product repositories under [Querion-ai](https://github.com/Querion-ai) are private. For access, collaboration, or questions, get in touch via **[deeprohit.netlify.app](https://deeprohit.netlify.app)**.

> **License:** Proprietary & Confidential.
