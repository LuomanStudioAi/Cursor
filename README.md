# LUMOS — AI Native Business Operating System

## Architecture Documents

| Document | Description |
|----------|-------------|
| [ARCHITECTURE_REVIEW.md](./ARCHITECTURE_REVIEW.md) | Professional review of the v2.0 architecture proposal — identifies 7 structural deficiencies and execution risks |
| [ARCHITECTURE_V3.md](./ARCHITECTURE_V3.md) | **Revised architecture (v3.0)** — corrected assumptions, 2026 tooling, modular monolith, simplified infrastructure |

## Core Principles

- **One-person team**: Human handles product direction and acceptance; AI Agents handle all coding
- **Unattended AI development**: AI Agents (Cursor) write code autonomously; humans verify deliverables
- **AI as participant, not owner**: In production, LLMs participate in specific system functions (NLP, knowledge extraction) but don't autonomously decide what to do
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
