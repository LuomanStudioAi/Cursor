# LUMOS — AI Native Business Operating System

## Architecture Documents

| Document | Description |
|----------|-------------|
| [ARCHITECTURE_REVIEW.md](./ARCHITECTURE_REVIEW.md) | Professional review of the v2.0 architecture proposal — identifies 7 structural deficiencies and execution risks |
| [ARCHITECTURE_V3.md](./ARCHITECTURE_V3.md) | **Revised architecture (v3.0)** — corrected assumptions, 2026 tooling, modular monolith, simplified infrastructure |

## Core Principles

- **Developer is NOT a programmer**: Human describes needs in natural language, AI does all coding
- **AI writes, human accepts**: All code, tests, and technical docs written by AI Agents; human verifies business results
- **Automate everything**: Code → lint → test → build → deploy is fully automated; human only checks "does it work correctly?"
- **Natural language first**: Task cards, requirements, and bug reports are all in natural language
- **AI as participant in production**: In the running system, LLMs participate in specific functions (NLP, knowledge extraction) but don't autonomously decide what to do
- **Minimal infrastructure**: 3 external services (PostgreSQL + Qdrant + App), not 7+
- **Modular monolith**: Single Python process with strict module boundaries, not microservices

## Tech Stack (2026)

| Layer | Choice |
|-------|--------|
| Backend | Python 3.12+ / FastAPI / SQLAlchemy 2.0 / Alembic |
| Frontend | Next.js 15 / shadcn/ui / Tailwind CSS 4 |
| Database | PostgreSQL 16 (data + queue + full-text search) |
| Vector DB | Qdrant |
| LLM | Claude Sonnet (structured output) |
| Package Manager | uv |
| Code Quality | ruff / pyright |
| Deployment | Docker Compose → Coolify |
