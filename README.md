# FinSight

**A conversational AI agent that produces fundamental equity analysis reports from natural-language questions.**

Ask *"analiza Apple"* and the agent resolves the ticker, pulls real market data through an MCP tool server, computes the financial ratios deterministically in Python, and writes a structured Markdown report.

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-stateful%20agent-1C3C3C)
![MCP](https://img.shields.io/badge/MCP-tool%20server-000000)
![Next.js](https://img.shields.io/badge/Next.js-14-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)

> **Status:** runs end-to-end locally. Public deployment (Render + Vercel) is the next milestone — see [Roadmap](#roadmap).

---

## What it does

| | |
|---|---|
| **Input** | Free-text question — company name or ticker (`"analiza NVDA"`, `"¿qué tal está Tesla?"`) |
| **Output** | Markdown report: business overview, financial performance, valuation, balance sheet, price action, strengths, risks, summary |
| **Data** | Yahoo Finance via `yfinance` — no API key required |
| **Report language** | Spanish (all system prompts live in [`backend/app/agent/prompts.py`](backend/app/agent/prompts.py)) |

<!-- TODO: add demo.gif here once recorded -->

---

## Architecture

```mermaid
flowchart TB
    subgraph FE["Frontend — Next.js 14 + TypeScript"]
        UI["Chat UI<br/>shadcn/ui + Tailwind<br/>react-markdown rendering"]
    end

    subgraph BE["Backend — FastAPI + Python 3.12"]
        API["POST /api/chat<br/>stateless, no DB"]
        AGENT["LangGraph agent<br/>5 nodes, conditional routing"]
        MCP["MCP Server (stdio subprocess)<br/>4 financial tools"]
    end

    YF[("Yahoo Finance<br/>yfinance")]
    LLM["LLM provider<br/>ollama · groq · gemini · anthropic"]

    UI -->|"{ messages[] }"| API
    API --> AGENT
    AGENT <-->|MCP protocol| MCP
    AGENT <-->|BaseChatModel| LLM
    MCP --> YF
    API -->|"{ reply }"| UI
```

The MCP server is **not** a separate service: FastAPI spawns it as a stdio subprocess inside its `lifespan` context manager, so the tool session stays alive for the whole app lifetime and there is no network hop between the agent and its tools.

---

## The agent graph

```mermaid
flowchart LR
    START([START]) --> router
    router -->|ticker found| fetcher
    router -->|off-topic| responder
    fetcher -->|data ok| analyzer
    fetcher -->|invalid ticker<br/>or non-equity| responder
    analyzer --> synthesizer
    synthesizer --> END([END])
    responder --> END
```

| Node | Uses LLM | Responsibility |
|------|:---:|---|
| `router` | ✅ | Classifies intent and extracts the ticker via `with_structured_output` (Pydantic schema) |
| `fetcher` | — | Calls the 4 MCP tools with a 20s timeout and 3 retries; detects invalid tickers and non-equity assets |
| `analyzer` | — | Computes CAGR, margins, net debt, FCF yield, ROE/ROA **in plain Python** |
| `synthesizer` | ✅ | Writes the Markdown report from raw data + computed metrics |
| `responder` | ✅ | Handles off-topic questions, invalid tickers and unsupported asset types |

**Why the analyzer has no LLM:** every number in the report comes from deterministic Python math, not from model arithmetic. The LLM only *narrates* values it was handed — which removes an entire class of hallucinated figures from a domain where wrong numbers are the worst possible failure.

---

## MCP tool layer

Four tools exposed over the Model Context Protocol ([`backend/app/mcp/tools/`](backend/app/mcp/tools/)):

| Tool | Returns |
|------|---------|
| `get_company_info(ticker)` | Name, quote type, sector, industry, description, country, employees, website |
| `get_financials(ticker)` | 4-year revenue / gross profit / net income history, margins, EBITDA, FCF, debt, cash |
| `get_key_metrics(ticker)` | Market cap, EV, P/E, forward P/E, P/B, P/S, EV/EBITDA, ROE, ROA, D/E, current & quick ratio, beta, dividend yield, EPS |
| `get_price_history(ticker)` | Current price, 1Y and 3Y reference prices, 52w range, 50d/200d moving averages, shares outstanding |

Each tool returns `{"error": ...}` instead of raising, so a failing data source degrades the report rather than breaking the request.

---

## Engineering decisions

Full ADRs in [`docs/decisions.md`](docs/decisions.md). The short version:

| Decision | Rationale |
|---|---|
| **Provider abstraction via a `get_llm()` factory** | Switching between Ollama, Groq, Gemini and Anthropic is one env var — every branch is lazy-imported and returns the same `BaseChatModel`, so no agent code changes |
| **Ollama (`qwen2.5:7b`) as the dev default** | Zero cost, zero rate limits, works offline; Gemini's free tier was exhausted by a single test request |
| **MCP session inside FastAPI `lifespan`** | `langchain-mcp-adapters` 0.1.0 removed the client-level context manager; `client.session()` inside `lifespan` keeps the subprocess alive for the app's lifetime |
| **`load_dotenv()` as the first statement in `main.py`** | `pydantic-settings` populates the `Settings` object but *not* `os.environ` — and LangChain providers read keys straight from `os.environ` |
| **`PYTHONPATH` injection for the MCP subprocess** | A subprocess inherits env vars but not `sys.path`, so `app.*` imports fail unless `backend/` is injected explicitly |
| **Stateless API** | No database: conversation state travels in the request body, which keeps the free-tier deployment story simple |

---

## Edge cases handled

- **Invalid ticker** (`APPL`, `XYZNOTREAL`) → the fetcher aborts early and the responder explains the likely typo.
- **Unsupported asset type** — ETFs, crypto and mutual funds are rejected by checking yfinance's `quoteType != EQUITY`, since fundamental analysis is meaningless for them.
- **Off-topic questions** → the router sends them straight to the responder for a polite redirect, skipping all data fetching.
- **Tool timeouts** → 3 retries with backoff per tool; a permanently failing tool is recorded as an error and the report is generated from the remaining data.
- **Partial / missing fields** → the synthesizer is instructed to print *"dato no disponible"* rather than silently dropping a section.

---

## Getting started

**Prerequisites:** Python 3.12+, Node.js 18+, and either [Ollama](https://ollama.com) running locally (default) or an API key for Groq / Gemini / Anthropic.

### Backend

```bash
cd backend
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -e ".[dev]"

cp .env.example .env        # then edit it (see below)
ollama serve                # only if LLM_PROVIDER=ollama
ollama pull qwen2.5:7b

uvicorn app.main:app --reload --port 8000
```

The MCP server starts automatically as a subprocess — do **not** run `python -m app.mcp.server` yourself.

Check it's up: `curl http://localhost:8000/health`

### Frontend

```bash
cd frontend
npm install
echo "NEXT_PUBLIC_API_URL=http://localhost:8000" > .env.local
npm run dev
```

Open http://localhost:3000.

### Or run the backend in Docker

```bash
cp backend/.env.example backend/.env    # then edit it
docker compose up
```

The image runs as an unprivileged user and ships a `HEALTHCHECK` against `/health`. In dev, `docker-compose.yml` bind-mounts `./backend` and enables `--reload`, so edits apply without a rebuild.

> If `LLM_PROVIDER=ollama`, point the container at the host daemon with `OLLAMA_BASE_URL=http://host.docker.internal:11434`.

### Environment variables

```bash
# backend/.env
LLM_PROVIDER=ollama          # ollama | groq | gemini | anthropic
OLLAMA_MODEL=qwen2.5:7b      # local default, no API key needed
# GROQ_API_KEY=gsk_...       # if LLM_PROVIDER=groq
# GEMINI_API_KEY=...         # if LLM_PROVIDER=gemini
# ANTHROPIC_API_KEY=sk-...   # if LLM_PROVIDER=anthropic

LANGCHAIN_TRACING_V2=true    # optional: LangSmith tracing
LANGCHAIN_API_KEY=ls_...
LANGCHAIN_PROJECT=finsight

ALLOWED_ORIGINS=http://localhost:3000
```

---

## Tests

```bash
cd backend && pytest
```

`tests/test_mcp_tools.py` validates each MCP tool against live tickers before it is wired into the agent, including the invalid-ticker path. These tests hit the real Yahoo Finance API, so they need a network connection.

---

## Observability

Two environment variables enable full [LangSmith](https://smith.langchain.com) tracing — every node execution, LLM call and token count. On top of that, each node emits structured logs with per-node latency:

```
INFO  app.agent.nodes — [router] ticker=NVDA intent=analyze (1.84s)
INFO  app.agent.nodes — [fetcher] get_financials → ok (0.91s)
INFO  app.agent.nodes — [analyzer] derived_metrics keys: ['revenue_cagr_pct', 'gross_margin_pct', ...]
INFO  app.agent.nodes — [synthesizer] report ready for NVDA (12.37s)
```

---

## Project structure

```
finsight/
├── backend/
│   ├── app/
│   │   ├── main.py            # FastAPI app + MCP session lifespan
│   │   ├── config.py          # pydantic-settings
│   │   ├── routes/chat.py     # POST /api/chat
│   │   ├── agent/
│   │   │   ├── graph.py       # StateGraph definition + conditional edges
│   │   │   ├── nodes.py       # router, fetcher, analyzer, synthesizer, responder
│   │   │   ├── state.py       # AgentState TypedDict
│   │   │   ├── prompts.py     # system prompts (never inlined in nodes)
│   │   │   └── llm.py         # get_llm() provider factory
│   │   └── mcp/
│   │       ├── server.py      # FastMCP server exposing the 4 tools
│   │       ├── client.py      # stdio client + PYTHONPATH injection
│   │       └── tools/         # company · financials · metrics · price
│   ├── tests/
│   └── Dockerfile             # non-root, healthcheck, cached dependency layer
├── frontend/
│   ├── app/                   # Next.js App Router
│   ├── components/            # ChatContainer, MessageList, MessageBubble, InputBar
│   ├── lib/api.ts             # fetch wrapper
│   └── types/chat.ts
└── docs/                      # architecture · decisions (ADRs) · roadmap
```

---

## Roadmap

| Phase | Focus | Status |
|---|---|---|
| 1 | MCP server + LangGraph skeleton | ✅ `v0.1-foundation` |
| 2 | Full agent, 4 tools, `POST /api/chat` | ✅ `v0.2-agent` |
| 3 | Next.js chat UI | ✅ `v0.3-frontend` |
| 4 | QA: edge cases, logging, prompt iteration | 🔄 In progress |
| 5 | Deployment: Render + Vercel (backend image ✅) | ⏳ |
| 6 | Demo recording, docs polish | ⏳ |

**Post-MVP ideas:** chat history persistence, PDF export, SEC/EDGAR filings as an extra MCP tool, a multi-company comparison node, structured output rendered as charts.

---

## Documentation

- [`docs/architecture.md`](docs/architecture.md) — system design and data flow
- [`docs/decisions.md`](docs/decisions.md) — Architecture Decision Records
- [`docs/roadmap.md`](docs/roadmap.md) — development plan

---

## Disclaimer

FinSight is a portfolio project. It reports publicly available market data and does **not** constitute financial advice.
