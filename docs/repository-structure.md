# FinSight — Repository Structure

Reference for how the monorepo is laid out and where each concern lives.
This document describes the repository **as it currently exists** — see [`roadmap.md`](roadmap.md) for what is still planned.

---

## Full Folder Tree

```
finsight/
│
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py                     # FastAPI app, CORS, MCP session lifespan, GET /health
│   │   ├── config.py                   # Settings via pydantic-settings (reads .env)
│   │   │
│   │   ├── routes/
│   │   │   ├── __init__.py
│   │   │   └── chat.py                 # POST /api/chat handler
│   │   │
│   │   ├── agent/
│   │   │   ├── __init__.py
│   │   │   ├── graph.py                # StateGraph definition, conditional edges, compilation
│   │   │   ├── nodes.py                # router, fetcher, analyzer, synthesizer, responder
│   │   │   ├── state.py                # AgentState TypedDict
│   │   │   ├── prompts.py              # System prompts (version-controlled, never inline)
│   │   │   └── llm.py                  # get_llm() factory — provider abstraction
│   │   │
│   │   └── mcp/
│   │       ├── __init__.py
│   │       ├── server.py               # FastMCP server exposing the 4 tools (stdio subprocess)
│   │       ├── client.py               # MCP client + PYTHONPATH injection for the subprocess
│   │       └── tools/
│   │           ├── __init__.py
│   │           ├── company.py          # get_company_info()
│   │           ├── financials.py       # get_financials()
│   │           ├── metrics.py          # get_key_metrics()
│   │           └── price.py            # get_price_history()
│   │
│   ├── tests/
│   │   ├── __init__.py
│   │   └── test_mcp_tools.py           # Each MCP tool against real tickers + invalid-ticker path
│   │
│   ├── Dockerfile                      # Production image: FastAPI (spawns the MCP subprocess)
│   ├── .dockerignore                   # Keeps .env, .venv and caches out of the build context
│   ├── pyproject.toml                  # Dependencies + project metadata (PEP 621)
│   ├── .env.example                    # Template — no real secrets committed
│   └── .python-version                 # Pin to 3.12
│
├── frontend/
│   ├── app/                            # Next.js App Router (no src/ directory)
│   │   ├── layout.tsx                  # Root layout: Geist fonts, metadata, lang="es"
│   │   ├── page.tsx                    # Root page → renders <ChatContainer />
│   │   ├── globals.css
│   │   ├── favicon.ico
│   │   └── fonts/                      # Self-hosted GeistVF / GeistMonoVF
│   │
│   ├── components/
│   │   ├── ChatContainer.tsx           # Owns messages state, handles API calls
│   │   ├── MessageList.tsx             # Scrollable list, auto-scrolls to latest
│   │   ├── MessageBubble.tsx           # User vs. agent bubble + react-markdown
│   │   ├── InputBar.tsx                # Text input + send button + Enter key
│   │   └── ui/                         # shadcn/ui primitives
│   │       ├── button.tsx
│   │       ├── scroll-area.tsx
│   │       ├── separator.tsx
│   │       ├── skeleton.tsx
│   │       └── textarea.tsx
│   │
│   ├── lib/
│   │   ├── api.ts                      # fetch wrapper for POST /api/chat
│   │   └── utils.ts                    # cn() class-merge helper
│   │
│   ├── types/
│   │   └── chat.ts                     # Role, Message types
│   │
│   ├── components.json                 # shadcn/ui config
│   ├── next.config.mjs
│   ├── tailwind.config.ts
│   ├── postcss.config.mjs
│   ├── tsconfig.json
│   ├── .eslintrc.json
│   └── package.json
│
├── docs/
│   ├── architecture.md                 # System architecture and data flow
│   ├── decisions.md                    # Architecture Decision Records (ADRs)
│   ├── repository-structure.md         # This file
│   └── roadmap.md                      # 6-week development plan
│
├── docker-compose.yml                  # Local dev: backend container with source bind-mounted
├── .gitignore
└── README.md
```

---

## Where Things Live

| Concern | Location |
|---------|----------|
| HTTP surface | `backend/app/main.py`, `backend/app/routes/chat.py` |
| Agent control flow | `backend/app/agent/graph.py` |
| Agent behaviour | `backend/app/agent/nodes.py` |
| Anything the LLM reads | `backend/app/agent/prompts.py` |
| Provider selection | `backend/app/agent/llm.py` |
| Data access | `backend/app/mcp/tools/` |
| MCP wiring | `backend/app/mcp/server.py`, `backend/app/mcp/client.py` |
| UI state | `frontend/components/ChatContainer.tsx` |
| Backend contract (client side) | `frontend/lib/api.ts`, `frontend/types/chat.ts` |

---

## Naming Conventions

| Entity | Convention | Example |
|--------|-----------|---------|
| Python files | `snake_case` | `agent_state.py` |
| Python classes | `PascalCase` | `AgentState` |
| Python functions | `snake_case` | `get_company_info()` |
| TypeScript component files | `PascalCase` | `MessageBubble.tsx` |
| TypeScript utility files | `camelCase` | `api.ts` |
| TypeScript types/interfaces | `PascalCase` | `ChatRequest` |
| Environment variables | `SCREAMING_SNAKE_CASE` | `GEMINI_API_KEY` |
| Git branches | `feat/<topic>`, kebab-case | `feat/frontend`, `feat/qa` |
| Git tags | semver + label | `v0.2-agent` |

---

## Development Conventions

- System prompts live in `prompts.py`, never inline inside node functions.
- MCP tools are tested individually (`test_mcp_tools.py`) before agent integration.
- Every PR gets a semver tag before merging to `main`.
- The LLM provider is switched via the `LLM_PROVIDER` env var — never hardcode the provider.
- `load_dotenv()` must be the first statement in `main.py` (pydantic-settings does not populate `os.environ`).
- The MCP server is started automatically by FastAPI on startup — do not run `python -m app.mcp.server` directly.

---

## Key Commands

```bash
cd backend && uvicorn app.main:app --reload --port 8000   # backend dev
cd frontend && npm run dev                                # frontend dev
cd backend && pytest                                      # tests
docker compose up                                         # backend in a container
```

---

## Key Dependencies

### Backend — `pyproject.toml`

```toml
[project]
name = "finsight-backend"
version = "0.1.0"
requires-python = ">=3.12"

dependencies = [
    "fastapi>=0.115.0",
    "uvicorn[standard]>=0.32.0",
    "langgraph>=0.2.0",
    "langchain>=0.3.0",
    "langchain-core>=0.3.0",
    "langchain-ollama>=0.2.0",
    "langchain-groq>=0.2.0",
    "langchain-google-genai>=2.0.0",
    "langchain-mcp-adapters>=0.1.0",
    "mcp>=1.0.0",
    "yfinance>=0.2.40",
    "pydantic>=2.0.0",
    "pydantic-settings>=2.0.0",
    "python-dotenv>=1.0.0",
]

[project.optional-dependencies]
dev = ["pytest>=8.0.0", "pytest-asyncio>=0.24.0", "httpx>=0.28.0"]
```

`langchain-anthropic` is intentionally not listed: every provider branch in `get_llm()` is lazy-imported, so a provider only needs to be installed if it is actually selected.

### Frontend — `package.json`

```json
{
  "dependencies": {
    "next": "14.2.35",
    "react": "^18",
    "react-dom": "^18",
    "react-markdown": "^10.1.0",
    "remark-gfm": "^4.0.1",
    "radix-ui": "^1.4.3",
    "class-variance-authority": "^0.7.1",
    "clsx": "^2.1.1",
    "tailwind-merge": "^3.5.0",
    "lucide-react": "^1.14.0"
  },
  "devDependencies": {
    "typescript": "^5",
    "tailwindcss": "^3.4.1",
    "@tailwindcss/typography": "^0.5.19",
    "postcss": "^8",
    "eslint-config-next": "14.2.35"
  }
}
```

---

## Environment Variables Reference

Backend — copy `backend/.env.example` to `backend/.env`:

```bash
# LLM Provider: ollama (local, free) | groq (cloud, free) | gemini | anthropic
LLM_PROVIDER=ollama

# Ollama — local, no API key, no rate limits
OLLAMA_MODEL=qwen2.5:7b
OLLAMA_BASE_URL=http://localhost:11434

# GROQ_API_KEY=gsk_...        # if LLM_PROVIDER=groq
# GEMINI_API_KEY=...          # if LLM_PROVIDER=gemini
# ANTHROPIC_API_KEY=sk-ant-.. # if LLM_PROVIDER=anthropic

# LangSmith observability (smith.langchain.com, free tier)
LANGCHAIN_TRACING_V2=true
LANGCHAIN_API_KEY=ls_...
LANGCHAIN_PROJECT=finsight

# App
ENVIRONMENT=development
ALLOWED_ORIGINS=http://localhost:3000    # comma-separated list
```

Frontend — create `frontend/.env.local`:

```bash
NEXT_PUBLIC_API_URL=http://localhost:8000
```

Ignore rules live in `.gitignore` (root) and `frontend/.gitignore`; they are not duplicated here to avoid drift.
