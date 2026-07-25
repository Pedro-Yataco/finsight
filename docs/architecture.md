# FinSight — Technical Architecture

## System Overview

FinSight is a conversational AI agent that performs fundamental analysis of publicly traded companies. The user types a company name or a question in natural language; the agent resolves the ticker, retrieves real market data through an MCP tool server, computes derived metrics in deterministic Python, and returns a structured Markdown report.

The design principle that shapes every layer below: **the LLM never does arithmetic.** All figures in the report are computed in Python and handed to the model, which only narrates them.

> **Deployment status:** the system runs end-to-end locally. Render + Vercel deployment is a planned milestone (roadmap phase 5), not a live environment. Nothing described here is currently public.

---

## Architecture Diagram

```
┌──────────────────────────────────────────────────────────────┐
│                         FRONTEND                             │
│                   Next.js 14 + TypeScript                    │
│                   (Vercel — planned, not live)               │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  Chat Interface                                        │  │
│  │  · ChatContainer (messages + isLoading state)          │  │
│  │  · MessageList   (auto-scroll to bottom)               │  │
│  │  · MessageBubble (react-markdown + remark-gfm)         │  │
│  │  · InputBar      (free-text input + send)              │  │
│  │  · LoadingSkeleton while the agent runs                │  │
│  └────────────────────────┬───────────────────────────────┘  │
└───────────────────────────┼──────────────────────────────────┘
                            │ POST /api/chat
                            │ { messages: Message[] }
                            ▼
┌──────────────────────────────────────────────────────────────┐
│                          BACKEND                             │
│                    FastAPI + Python 3.12                     │
│                  (Render.com — planned, not live)            │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  POST /api/chat                                        │  │
│  │  · Validates request body (400 if messages is empty)   │  │
│  │  · Maps role → HumanMessage / AIMessage                │  │
│  │  · Invokes the compiled LangGraph agent                │  │
│  │  · Returns { reply: string }                           │  │
│  └────────────────────────┬───────────────────────────────┘  │
│                           │                                  │
│  ┌────────────────────────▼───────────────────────────────┐  │
│  │              LangGraph Agent                           │  │
│  │   LLM: get_llm() factory — ollama (default) · groq ·   │  │
│  │        gemini · anthropic, chosen by LLM_PROVIDER      │  │
│  │   Tracing: LangSmith (2 env vars) + structured logs    │  │
│  │                                                        │  │
│  │   router ─► fetcher ─► analyzer ─► synthesizer         │  │
│  │      │         └──────────────────► responder          │  │
│  │      └────────────────────────────► responder          │  │
│  └────────────────────────┬───────────────────────────────┘  │
│                           │ MCP protocol over stdio          │
│  ┌────────────────────────▼───────────────────────────────┐  │
│  │         MCP Server (FastMCP, Python)                   │  │
│  │   Spawned by FastAPI as a subprocess in `lifespan` —   │  │
│  │   not a separate service, no network hop               │  │
│  │                                                        │  │
│  │  · get_company_info(ticker)                            │  │
│  │  · get_financials(ticker)                              │  │
│  │  · get_key_metrics(ticker)                             │  │
│  │  · get_price_history(ticker)                           │  │
│  └────────────────────────┬───────────────────────────────┘  │
│                           │ Python library call              │
│  ┌────────────────────────▼───────────────────────────────┐  │
│  │                    yfinance                            │  │
│  │           (Yahoo Finance — no API key needed)          │  │
│  └────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

---

## LangGraph Agent: Node by Node

### State

```python
# backend/app/agent/state.py

class AgentState(TypedDict):
    messages: list[BaseMessage]   # conversation history received from the client
    ticker: str | None            # resolved stock ticker, e.g. "AAPL"
    company_name: str | None      # human-readable name, e.g. "Apple Inc."
    raw_data: dict | None         # data returned by the MCP tools
    derived_metrics: dict | None  # ratios computed in Python (CAGR, margins, …)
    analysis_complete: bool
    ticker_not_found: bool        # set by fetcher — routes to responder
    unsupported_asset: bool       # set by fetcher — routes to responder
```

`routes/chat.py` seeds the state without the two control flags; every node reads them with `state.get(...)`, so an absent key is equivalent to `False`.

### Nodes

| Node | Calls LLM | Responsibility |
|------|:---:|---|
| `router` | Yes | Classifies intent and extracts the ticker via `with_structured_output(RouterOutput)` — a Pydantic schema, not free-text parsing |
| `fetcher` | No | Calls the 4 MCP tools; detects invalid tickers and non-equity assets; aggregates `raw_data` |
| `analyzer` | No | Computes derived metrics from `raw_data` in plain Python — no model involved |
| `synthesizer` | Yes | Writes the Markdown report from raw data + computed metrics |
| `responder` | Yes | Handles off-topic questions, invalid tickers and unsupported asset types |

### Graph Edges

```
START       → router
router      → fetcher        (conditional: a ticker was extracted)
router      → responder      (conditional: no ticker)
fetcher     → analyzer       (conditional: data is usable)
fetcher     → responder      (conditional: ticker_not_found or unsupported_asset)
analyzer    → synthesizer
synthesizer → END
responder   → END
```

### Conditional Edge Logic

```python
# backend/app/agent/graph.py

def _route(state: AgentState) -> Literal["fetcher", "responder"]:
    return "fetcher" if state.get("ticker") else "responder"


def _post_fetch_route(state: AgentState) -> Literal["analyzer", "responder"]:
    if state.get("ticker_not_found") or state.get("unsupported_asset"):
        return "responder"
    return "analyzer"
```

The MCP tools are injected at graph construction time — `create_graph(tools)` binds them to the fetcher with `partial(fetcher_node, tools=tools)`, so the node stays a pure function of its state and its tools.

### `fetcher` — resilience

Each of the 4 tools is called with a **20 s timeout and up to 3 attempts**, sleeping 1 s between retries. A tool that fails permanently is recorded as `{"error": ...}` under its key and the report is generated from whatever data remains.

Two early exits are checked right after `get_company_info` returns, before the remaining three tools are called:

| Condition | Flag set | Outcome |
|---|---|---|
| `"No data found"` in the tool's `error` | `ticker_not_found` | Abort fetch → `responder` explains the likely typo |
| `quote_type` not in `("EQUITY", "")` | `unsupported_asset` | Abort fetch → `responder` explains that ETFs, crypto and funds are out of scope |

Tool output is normalized by `_parse_tool_output()`: `langchain-mcp-adapters` returns `list[TextContent]` whose `.text` holds the JSON-serialized return value, so the helper accepts a dict, a list of content objects, or a raw string and always yields a plain dict.

### `analyzer` — the metrics computed in Python

No LLM. Every value is derived defensively (`None` on missing input, NaN, or division by zero) and only added to `derived_metrics` when it could actually be computed:

| Key | Formula / source |
|---|---|
| `revenue_cagr_pct` | CAGR over up to 4 fiscal years of `revenue_history` |
| `price_cagr_3y_pct` | CAGR from `price_3y_ago` to `current_price` |
| `price_return_1y_pct` | Simple return from `price_1y_ago` to `current_price` |
| `gross_margin_pct` | `gross_margins` × 100 |
| `operating_margin_pct` | `operating_margins` × 100 |
| `net_margin_pct` | `profit_margins` × 100 |
| `net_debt` | `total_debt` − `cash_and_equivalents` |
| `fcf_yield_pct` | `free_cashflow` / `market_cap` × 100 |
| `roe_pct` | `roe` × 100 |
| `roa_pct` | `roa` × 100 |

### `synthesizer`

Formats `SYNTHESIZER_PROMPT` with the company name, ticker, `raw_data` and `derived_metrics` as indented JSON, then appends the model's reply to `messages` as an `AIMessage`. The company `description` is truncated to 400 characters first, since `longBusinessSummary` can dominate the prompt budget.

The prompt fixes an 8-section report (business overview, financial performance, valuation, balance sheet & liquidity, price action, strengths, risks, summary) and instructs the model to write *"dato no disponible"* for missing fields rather than dropping a section.

### `responder`

Selects one of three system prompts based on the state flags, then answers with the full conversation as context:

| State | Prompt |
|---|---|
| `ticker_not_found` | `INVALID_TICKER_PROMPT` |
| `unsupported_asset` | `UNSUPPORTED_ASSET_PROMPT` |
| neither (off-topic) | `RESPONDER_SYSTEM_PROMPT` |

All system prompts live in `backend/app/agent/prompts.py` and are written in Spanish — none are inlined in node code.

---

## MCP Server: Tool Specifications

Four tools exposed by a `FastMCP` server (`backend/app/mcp/server.py`). Every tool catches its own exceptions and returns `{"error": str}` instead of raising, so a failing data source degrades the report rather than breaking the request.

### `get_company_info(ticker: str) -> dict`

```python
{
    "name":        str,         # longName, falling back to shortName
    "quote_type":  str,         # "EQUITY", "ETF", "CRYPTOCURRENCY", … — drives the asset-type gate
    "sector":      str,
    "industry":    str,
    "description": str,         # longBusinessSummary
    "country":     str,
    "employees":   int | None,
    "website":     str,
}
# Source: yfinance.Ticker(ticker).info
```

### `get_financials(ticker: str) -> dict`

```python
{
    "revenue_history":      dict[str, int | None],  # {"2024": <int>, "2023": <int>, …} up to 4 fiscal years
    "gross_profit_history": dict[str, int | None],
    "net_income_history":   dict[str, int | None],
    "gross_margins":        float | None,           # decimal, e.g. 0.4652 = 46.52%
    "operating_margins":    float | None,
    "profit_margins":       float | None,
    "total_revenue_ttm":    int | None,
    "ebitda":               int | None,
    "free_cashflow":        int | None,
    "total_debt":           int | None,
    "cash_and_equivalents": int | None,
}
# Sources: yfinance.Ticker(ticker).income_stmt (history) + .info (the rest)
```

The three history dicts are built from `income_stmt` inside their own `try`/`except`; if that call fails they come back empty while the `info`-derived fields still populate.

### `get_key_metrics(ticker: str) -> dict`

```python
{
    "market_cap":       int | None,
    "enterprise_value": int | None,
    "pe_ratio":         float | None,   # trailingPE
    "forward_pe":       float | None,
    "pb_ratio":         float | None,
    "ps_ratio":         float | None,   # priceToSalesTrailing12Months
    "ev_to_ebitda":     float | None,
    "roe":              float | None,   # decimal
    "roa":              float | None,   # decimal
    "debt_to_equity":   float | None,
    "current_ratio":    float | None,
    "quick_ratio":      float | None,
    "beta":             float | None,
    "dividend_yield":   float | None,
    "payout_ratio":     float | None,
    "eps_trailing":     float | None,
    "eps_forward":      float | None,
}
# Source: yfinance.Ticker(ticker).info
```

### `get_price_history(ticker: str) -> dict`

```python
{
    "current_price":      float | None,
    "price_3y_ago":       float | None,
    "price_1y_ago":       float | None,
    "52w_high":           float | None,
    "52w_low":            float | None,
    "50d_avg":            float | None,
    "200d_avg":           float | None,
    "52w_change":         float | None,
    "ytd_return":         float | None,
    "shares_outstanding": int | None,
}
# Sources: yfinance.Ticker(ticker).history(period="3y") + .info
```

Reference prices come from the 3-year daily close series: the first and last rows give the 3-year-ago and current price, and `iloc[-252]` approximates one year ago (~252 trading days). If the history call fails, `current_price` falls back to `info["currentPrice"]` or `info["regularMarketPrice"]`, and the two reference prices stay `None` — the analyzer then simply omits the price CAGR and 1-year return.

---

## MCP Client Lifecycle

The MCP server is **not** a separate service. `backend/app/mcp/client.py` builds a `MultiServerMCPClient` that launches `python -m app.mcp.server` as a stdio subprocess, and `main.py` opens that session inside FastAPI's `lifespan` so it stays alive for the whole app lifetime:

```python
# backend/app/main.py

@asynccontextmanager
async def lifespan(app: FastAPI):
    client = create_mcp_client()
    async with client.session(MCP_SERVER_NAME) as session:
        tools = await load_mcp_tools(session)
        app.state.graph = create_graph(tools)
        yield  # the MCP subprocess lives for as long as the app does
```

The subprocess inherits environment variables but not `sys.path`, so the client computes the `backend/` directory and injects it into the child's `PYTHONPATH` — otherwise `import app.mcp.tools.company` fails inside the server. See ADR-003 and ADR-005 in [`decisions.md`](decisions.md).

---

## Provider Abstraction Pattern

Switching LLM providers is one environment variable. Zero changes to agent code. Each branch is lazy-imported, so unused providers do not have to be installed.

```python
# backend/app/agent/llm.py

def get_llm() -> BaseChatModel:
    provider = os.getenv("LLM_PROVIDER", "ollama")

    if provider == "ollama":
        from langchain_ollama import ChatOllama
        return ChatOllama(
            model=os.getenv("OLLAMA_MODEL", "qwen2.5:7b"),
            base_url=os.getenv("OLLAMA_BASE_URL", "http://localhost:11434"),
            num_ctx=int(os.getenv("OLLAMA_NUM_CTX", "8192")),
        )

    if provider == "groq":
        from langchain_groq import ChatGroq
        return ChatGroq(model=os.getenv("GROQ_MODEL", "llama-3.3-70b-versatile"))

    if provider == "gemini":
        from langchain_google_genai import ChatGoogleGenerativeAI
        return ChatGoogleGenerativeAI(model=os.getenv("GEMINI_MODEL", "gemini-2.0-flash"))

    if provider == "anthropic":
        from langchain_anthropic import ChatAnthropic
        return ChatAnthropic(model="claude-haiku-4-5-20251001")

    raise ValueError(f"Unknown LLM_PROVIDER: '{provider}'. …")

# Every node that needs a model calls get_llm() — there is no shared singleton.
```

| Provider | Default model | Role |
|---|---|---|
| `ollama` | `qwen2.5:7b` | Local development default — zero cost, no rate limits, works offline |
| `groq` | `llama-3.3-70b-versatile` | Intended cloud target — free tier, fast |
| `gemini` | `gemini-2.0-flash` | Free tier with strict rate limits |
| `anthropic` | `claude-haiku-4-5` | Paid, highest quality |

`get_llm()` reads `os.environ` directly rather than the `Settings` object, because LangChain providers also read their API keys from `os.environ`. That is why `load_dotenv()` is the first statement in `main.py` — `pydantic-settings` populates `Settings` but not the process environment (ADR-004).

> Structured-output reliability varies by model. `router` depends on `with_structured_output()`, so a provider switch should always be re-tested against it.

---

## Observability

Two environment variables enable full LangSmith tracing — every node execution, LLM call and token count. No other code required.

```bash
# backend/.env
LANGCHAIN_TRACING_V2=true
LANGCHAIN_API_KEY=ls_...        # from smith.langchain.com (free tier)
LANGCHAIN_PROJECT=finsight
```

Independently of LangSmith, `main.py` configures root logging at INFO and each node emits structured logs with per-node latency:

```
INFO  app.agent.nodes — [router] ticker=NVDA intent=analyze (1.84s)
INFO  app.agent.nodes — [fetcher] get_financials → ok (0.91s)
INFO  app.agent.nodes — [analyzer] derived_metrics keys: ['revenue_cagr_pct', …]
INFO  app.agent.nodes — [synthesizer] report ready for NVDA (12.37s)
```

---

## API Surface

| Endpoint | Request | Response |
|---|---|---|
| `POST /api/chat` | `{ "messages": [{ "role": "user" \| "assistant", "content": str }] }` | `{ "reply": str }` — 400 if `messages` is empty |
| `GET /health` | — | `{ "status": "ok", "version": "0.1.0" }` |

CORS origins come from the `ALLOWED_ORIGINS` env var (comma-separated) via `settings.origins_list`.

**Current client behaviour:** `frontend/lib/api.ts` sends only the latest user message per request, so there is no multi-turn context in practice today. The API and `AgentState` already accept a full history — closing the gap is a frontend change, not a backend one.

---

## Key Design Decisions

Full rationale in [`decisions.md`](decisions.md).

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Deterministic math | Computed in `analyzer`, never by the LLM | Removes an entire class of hallucinated figures in a domain where a wrong number is the worst possible failure |
| LLM abstraction | `get_llm()` factory returning `BaseChatModel` | One env var switches between 4 providers; lazy imports keep unused SDKs optional |
| Dev LLM | Ollama `qwen2.5:7b` | Zero cost, no rate limits, offline; Gemini's free tier was exhausted by a single test request |
| Agent framework | LangGraph | Stateful graph → explicit routing, debuggable, extensible |
| Data source | yfinance | No API key, covers MVP fundamentals |
| MCP placement | stdio subprocess inside FastAPI's `lifespan` | No network hop between agent and tools; session lives as long as the app |
| Tool error contract | Return `{"error": ...}`, never raise | A failing data source degrades the report instead of breaking the request |
| Persistence | Stateless, no database | Conversation state travels in the request body, keeping free-tier deployment simple |
| Prompt placement | Centralized in `prompts.py` | Prompts can be iterated without touching graph or node logic |
| Output format | Markdown | Rendered client-side by react-markdown; no extra backend work |
| Container | Non-root user, `HEALTHCHECK`, cached dependency layer | Deployment-ready image; `docker-compose` bind-mounts the source for hot reload in dev |

---

## Testing

`backend/tests/test_mcp_tools.py` holds 7 integration tests that validate each MCP tool against live tickers, including the invalid-ticker path. They hit the real Yahoo Finance API, so they require a network connection and can fail for reasons outside this codebase.

Not currently covered by tests: the `analyzer` math, graph routing, the nodes, and the HTTP layer.

---

## Post-MVP Extensions

| Feature | What to add |
|---------|-------------|
| Multi-turn context | Send the full `messages[]` from the frontend — the backend already accepts it |
| Chat history | Persistence layer + session ID in the API request |
| PDF export | `WeasyPrint` or `reportlab` endpoint in FastAPI |
| SEC filings | EDGAR API → new MCP tool `get_sec_filing(ticker)` |
| News context | News API → new MCP tool `get_recent_news(ticker)` |
| Structured output | Return the report as structured data and render charts in the frontend |
| Multi-company comparison | New comparison node in the graph |
