# AgentHub — IM-Style Multi-Agent Development Platform

[![CI](https://github.com/0718lol/agent-hub/actions/workflows/ci.yml/badge.svg)](https://github.com/0718lol/agent-hub/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Tests](https://img.shields.io/badge/tests-472%20passing-brightgreen)](#testing--ci)
[![MCP Ready](https://img.shields.io/badge/MCP-Claude%20Code-purple)](#claude-code-mcp-integration)

English | [简体中文](README.zh-CN.md)

**Drive an entire software engineering workflow the way you chat in Slack or WeChat.**
Drop a feature request into a project group chat and watch specialized PM, Frontend, Backend, QA, Code Review, Builder, Designer, and DevOps agents decompose tasks, stream code, verify inside isolated sandboxes, and deploy live — with a real-time DAG canvas and hot-reload preview.

<p align="center">
  <img src="docs/demo.gif" alt="AgentHub animated walkthrough: IM multi-agent group chat, live execution DAG, quality gate, sandbox tests, and hot-reload preview" width="840" />
</p>

---

## Why AgentHub?

Most AI coding tools trap you in a single-threaded prompt loop. Real software ships through **roles, handoffs, reviews, and verification**:

- **IM-Native Multi-Agent Collaboration** — 1-on-1 chats or project group rooms with live typing indicators (`"3 agents typing..."`), read receipts, DeepSeek-style streaming reasoning traces, and interactive inline option cards.
- **Visual Collaboration Canvas** — Real-time execution **DAG**, auto-updating **Task Board**, syntax-highlighted **Code Panel**, zero-flicker `postMessage` **Live HTML Preview**, and a **Deploy Panel** with streaming logs.
- **Built-in Quality Gate & Self-Healing** — Deterministic security rules (hardcoded secrets, SQLi, command injection) + LLM review + Reflexion memory + automated traceback-driven Debug Agent (up to 3 sandboxed retry rounds).
- **Isolated Execution & Multi-Target Deployment** — Runs Python/Node/pytest in network-isolated Docker or E2B sandboxes, and deploys to **Web (Netlify/ZIP)**, **Containerized API**, **Android APK**, or **WeChat Mini Program** packages.
- **Zero-Key Demo Mode** — Works out of the box with built-in mock responses so you can explore the full IM + DAG + preview workflow before adding any API key.

---

## 8 Built-In Agents (Plus Custom & External Adapters)

| Agent | Role | Core Capabilities |
|---|---|---|
| **PM Lead** | Spec & Orchestration | Requirement analysis, task breakdown, automatic `[assign]` handoffs |
| **Frontend** | UI Engineering | React / HTML generation, instant hot-reload preview |
| **Backend** | API & Data | FastAPI endpoints, schemas, Pydantic validation |
| **Designer** | UI / UX | Layout critiques, SVG wireframes & visual prototypes |
| **QA Tester** | Verification | Test generation, sandbox execution, failure analysis |
| **Code Reviewer** | Quality Gate | 8 deterministic security checks + LLM review + self-healing retries |
| **Builder** | Build Validation | Compilation and build-integrity checks before handoff |
| **DevOps** | Release & Ops | Dockerfiles, CI/CD, multi-target deployment pipeline |

Need more? Create **Custom Agents** with your own prompts (exportable/importable JSON with automatic secret scrubbing) or plug in external runtimes via the **Adapter System** (**Claude Code**, **Codex**, **OpenCode**, **Coze**, and self-hosted OpenAI/Anthropic-compatible models).

---

## Quick Start (30 Seconds)

### Option 1: Docker Compose (Recommended)

```bash
git clone https://github.com/0718lol/agent-hub.git
cd agent-hub
docker compose up --build
```

For local demos that also require Docker-based build/deployment pipelines:

```bash
docker compose -f docker-compose.yml -f docker-compose.local-docker.yml \
  --profile deployment up --build
```

### Option 2: Local Dev (Python + Node)

```bash
# Terminal 1 — Backend (FastAPI + WebSocket)
cd backend
pip install -r requirements.txt
python -m uvicorn app.main:app --reload --port 8000

# Terminal 2 — Frontend (React 18 + Vite)
cd frontend
npm install
npm run dev
```

Open **http://localhost:3000**.

> **Try immediately without an API key:** Without configuring a provider, AgentHub gracefully falls back to Mock mode so every chat, DAG, preview, and UI workflow is testable immediately. To connect real models (DeepSeek, OpenAI, Claude, Qwen, MiLM, etc.), click the **Settings** gear icon in the top-right corner.

---

## Architecture & Protocols

- **Backend**: FastAPI + WebSocket (`message`, `typing`, `thinking`, `code`, `task_status`, `read`, `stop`), SQLite/Alembic persistence, ChromaDB vector memory & Skill Library, SSE decision traces, and APM token/latency metrics.
- **Frontend**: React 18, Vite, Zustand stores, real-time WebSocket client, virtual office & floating desktop pet views.
- **Dual Protocols**: Supports **MCP** (Agent ↔ Tool) and **AHP** (Agent ↔ Agent handoff & collaboration protocol — see [docs/AHP_PROTOCOL.md](docs/AHP_PROTOCOL.md)).
- **Security**: Signed `HttpOnly` sessions with persistent revocation digests, SSRF validation, path-traversal guards, Bandit static analysis, non-root read-only runtime containers (`--network none`). See [docs/SECURITY.md](docs/SECURITY.md).

---

## Deployment Pipeline

| Target | Pipeline | Artifact |
|---|---|---|
| **Web** | Validate `index.html` → Bundle → Netlify | Live URL (or downloadable ZIP without Netlify token) |
| **API** | Docker build → Restricted container → Reverse proxy | Live `/published/{deployment_id}/` endpoint |
| **Android APK** | Isolated container build → Keystore signing → Verify | Signed APK scoped to current user |
| **WeChat Mini Program** | Project checks → `miniprogram-ci` upload | Uploaded build or DevTools-ready bundle |

---

## Claude Code MCP Integration

Mount AgentHub's code quality, complexity, and alignment judges directly inside **Claude Code**:

```bash
claude mcp add --transport stdio agenthub-judges -- python /path/to/agent-hub/backend/app/mcp_server.py
```

Exposed MCP tools:
- `agenthub_quality_judge` — Static syntax + deep LLM architecture/robustness scoring (0–100)
- `agenthub_complexity_judge` — Requirement complexity, solution tradeoffs, and risk assessment
- `agenthub_alignment_judge` — Verifies implementation fidelity against original user specifications

---

## Testing & CI

AgentHub ships with **472 automated tests** enforced on every push via GitHub Actions (**Ruff + pytest + Bandit + ESLint + Vitest + Docker Sandbox + Playwright E2E**):

```bash
# Backend tests (381 tests: security, quality gate, sandbox, WebSocket, CRUD)
cd backend && python -m pytest tests/ -v

# Frontend unit & component tests (91 tests)
cd frontend && npm test

# End-to-end journey (generate -> preview -> iterate -> publish -> rollback)
cd frontend && npx playwright install chromium && npm run test:e2e
```

---

## License

[MIT](LICENSE) © 2026 0718lol
