# NEXUS DEAL ENGINE
### PRD / TRD / GitHub Copilot Guide

---

## PRODUCT REQUIREMENTS DOCUMENT (PRD)

### 1. Executive Summary

Nexus Deal Engine is a multi-agent AI system built on CrewAI, powered by OpenRouter's GPT-4o Mini, designed to serve small-to-medium businesses (SMBs) across the complete deal lifecycle: discovery, analysis, negotiation, quoting, and tracking. The system operates as a fully autonomous agentic network where specialized AI agents collaborate, delegate, and evaluate outcomes with zero human intervention — until the user receives a final, actionable result through a conversational terminal chat interface running as a **local Python application**.

---

### 2. Problem Statement

SMBs lack affordable, integrated tooling to handle deal intelligence. They juggle spreadsheets, disconnected CRMs, manual email negotiations, and ad-hoc quoting tools. The result is lost deals, inconsistent pricing, slow response times, and poor supplier/client relationship management. Existing enterprise solutions are prohibitively expensive and over-engineered for SMB scale.

---

### 3. Product Vision & Goals

- Automate the full deal lifecycle from lead intake to contract close for SMBs.
- Provide real-time market intelligence via web scraping, APIs, and database queries.
- Enable natural language chat as the sole user interface — no dashboards to learn.
- Operate at zero recurring infrastructure cost using open-source stack and local execution.
- Achieve autonomous agent-to-agent communication with self-improving prompt chains.
- Run entirely as a local Python project — clone, install, run. No cloud notebooks, no managed runtimes, no accounts.

---

### 4. Target Users

| User Type | Description |
|---|---|
| **Primary User** | SMB Owner / Procurement Manager negotiating supplier or client deals |
| **Secondary User** | Sales Reps generating quotes and tracking deal progress |
| **Tertiary User** | Operations teams monitoring deal pipelines and market benchmarks |
| **Technical Admin** | Developer running and extending the system locally via CLI |

---

### 5. Core Agent Architecture (Functional Overview)

The system is composed of 7 autonomous specialized agents organized in a CrewAI crew. Each agent has a defined role, goal, and backstory. Agents pass enriched context objects between each other, generating sub-prompts dynamically to produce outputs consumed downstream.

| Agent | Role | Responsibility |
|---|---|---|
| **Intake Agent** | Orchestrator | Parses user chat input, classifies intent, routes to specialist agents. Generates enriched context prompts. |
| **Data Harvester** | Researcher | Scrapes competitor pricing, market rates from web. Queries internal DBs and external APIs (supplier catalogs, forex, indices). |
| **Analysis Agent** | Analyst | Runs cost-benefit analysis, margin calculations, risk scoring. Validates data quality, flags anomalies. |
| **Negotiation Agent** | Strategist | Generates negotiation playbooks, counter-offer scripts, BATNA strategies based on analysis outputs. |
| **Quote Generator** | Producer | Produces structured, formatted quote documents with line items, terms, validity periods, and approval tiers. |
| **Deal Tracker** | Monitor | Maintains deal state machine, sends follow-up prompts, escalates stale deals, logs all interactions. |
| **Evaluator Agent** | QA / Admin | Reviews outputs from all agents, scores quality, re-routes for refinement if below threshold. Final gatekeeper. |

---

### 6. Feature Requirements

#### 6.1 Data Ingestion & Integration

- REST API connector supporting JSON/XML payloads from supplier systems.
- Web scraping module using BeautifulSoup4 and requests for competitor price intelligence.
- CSV/Excel dataset ingestion via pandas for internal pricing histories and deal records.
- SQLite database for persistent deal state, contact records, and quote history — stored locally at `data/nexus.db`.
- Configurable `.env` file for API keys, database path, output directories, and scraping parameters.

#### 6.2 Agent Interaction & Autonomy

- Agents communicate via structured JSON ContextBundle objects — not raw text — ensuring reliable parsing.
- Each agent can spawn sub-tasks and generate targeted prompts for downstream agents dynamically.
- CrewAI sequential and hierarchical process modes configurable via `config/crew_config.yaml`.
- Retry logic with exponential backoff on agent failures; maximum 3 retries before escalation.
- Evaluator Agent scores each output on a 1–10 rubric across accuracy, completeness, and actionability.

#### 6.3 Chat Interface

- Rich terminal chat loop launched via `python main.py` from the project root.
- Supports multi-turn conversation with context window maintained in a `collections.deque(maxlen=5)`.
- Intent classification supports: analyze deal, generate quote, negotiate, track deal, market research.
- Structured response cards rendered as formatted rich text panels with emoji labels for scanability.
- Slash commands: `/deals`, `/quote <id>`, `/status`, `/export <id>`, `/exit`.

#### 6.4 Quote Generation

- Dynamic quote templates with configurable line items, tax rules, discount tiers, and validity dates.
- Export to PDF via ReportLab — saved to `output/quotes/` in the project directory.
- Version-controlled quote history stored per deal ID in SQLite.

#### 6.5 Deal Tracking

- State machine: `Lead → Qualified → Quoted → Negotiating → Closed/Won → Closed/Lost`
- Automatic follow-up flag set when deals remain stale beyond `STALE_DEAL_DAYS` (configured in `.env`).
- Dashboard summary generated on demand via `/status` command.

---

### 7. Non-Functional Requirements

| Requirement | Specification |
|---|---|
| **Cost** | Zero recurring cost. OpenRouter free tier. No cloud services required. Runs on developer's own hardware. |
| **Latency** | Agent crew completion under 45 seconds for standard deal analysis on local hardware. |
| **Scalability** | Handles up to 50 concurrent deals tracked in SQLite without degradation. |
| **Resource Use** | Max 4GB RAM. No GPU required. Runs on any machine with Python 3.11+. |
| **Portability** | Fully self-contained Python project. Clone → install → configure `.env` → run. No cloud account needed. |
| **Observability** | All agent steps logged to `logs/nexus.log` (rotating JSON-structured log) with UTC timestamps. |

---

### 8. Constraints & Assumptions

- Python 3.11+ required on the developer's local machine.
- OpenRouter API key required (free tier) — stored in `.env`, never committed to version control.
- SQLite database file stored at `data/nexus.db` within the project directory.
- All generated PDFs written to `output/quotes/` — directory auto-created on first run.
- Web scraping limited to publicly accessible pages only; no authenticated scraping.
- No PII stored; all deal data treated as business-confidential internal data only.

---

## TECHNICAL REFERENCE DOCUMENT (TRD)

### 1. System Architecture Overview

Nexus Deal Engine is a local Python application structured as a standard installable package. The architecture follows a layered pipeline:

```
CLI Entry (main.py)
    └── NexusChatInterface
            └── TaskFactory → CrewAI Crew
                    ├── IntakeAgent
                    ├── DataHarvesterAgent
                    ├── AnalysisAgent
                    ├── NegotiationAgent
                    ├── QuoteGeneratorAgent
                    ├── DealTrackerAgent
                    └── EvaluatorAgent
                            └── DatabaseManager  (data/nexus.db)
                            └── PersistenceManager (local file I/O)
```

CrewAI manages agent lifecycle and inter-agent messaging. OpenRouter serves as the LLM gateway. All state is persisted in a local SQLite database at `data/nexus.db`. Generated PDFs are written to `output/quotes/`. Logs rotate in `logs/nexus.log`.

---

### 2. Project Directory Structure

```
nexus-deal-engine/
├── main.py                     # Entry point — launches NexusChatInterface
├── .env                        # API keys and runtime config (git-ignored)
├── .env.example                # Committed template for .env
├── .gitignore                  # Excludes .env, data/, output/, logs/, .venv/
├── requirements.txt            # All dependencies pinned
├── README.md
├── scripts/
│   └── setup.sh                # One-command project setup script
├── config/
│   └── crew_config.yaml        # Agent process mode, retry settings
├── nexus/
│   ├── __init__.py
│   ├── agents/
│   │   ├── __init__.py
│   │   ├── intake.py
│   │   ├── harvester.py
│   │   ├── analyst.py
│   │   ├── negotiator.py
│   │   ├── quoter.py
│   │   ├── tracker.py
│   │   └── evaluator.py
│   ├── tools/
│   │   ├── __init__.py
│   │   ├── web_scrape.py
│   │   ├── db_query.py
│   │   ├── api_fetch.py
│   │   ├── quote_builder.py
│   │   └── deal_state.py
│   ├── core/
│   │   ├── __init__.py
│   │   ├── database.py         # DatabaseManager
│   │   ├── task_factory.py     # TaskFactory + Crew assembly
│   │   ├── persistence.py      # PersistenceManager (local I/O + logging)
│   │   └── llm_config.py       # Shared LLM instance
│   ├── chat/
│   │   ├── __init__.py
│   │   └── interface.py        # NexusChatInterface
│   └── models/
│       ├── __init__.py
│       └── context_bundle.py   # ContextBundle dataclass
├── data/
│   ├── nexus.db                # SQLite database (auto-created, git-ignored)
│   └── backups/                # Auto-backup snapshots (git-ignored)
├── output/
│   └── quotes/                 # Generated PDF quotes (git-ignored)
├── logs/
│   └── nexus.log               # Rotating structured log (git-ignored)
└── tests/
    ├── conftest.py
    ├── test_database.py
    ├── test_tools.py
    ├── test_agents.py
    └── test_e2e.py
```

---

### 3. Installation & Environment Setup

#### 3.1 Prerequisites

- Python 3.11 or higher
- pip 23+
- Git

#### 3.2 Clone & Install

```bash
git clone https://github.com/your-org/nexus-deal-engine.git
cd nexus-deal-engine

# Option A: Automated setup
bash scripts/setup.sh

# Option B: Manual
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env             # Then edit .env with your API key
```

#### 3.3 requirements.txt

```
crewai>=0.28.0
crewai-tools>=0.1.0
openai>=1.0.0
beautifulsoup4>=4.12.0
requests>=2.31.0
pandas>=2.1.0
numpy>=1.26.0
httpx>=0.26.0
rich>=13.7.0
reportlab>=4.0.0
python-dotenv>=1.0.0
pyyaml>=6.0.1
pytest>=7.4.0
pytest-asyncio>=0.23.0
```

#### 3.4 Environment Variables (.env)

```ini
# .env.example — copy to .env and fill in values

# LLM
OPENROUTER_API_KEY=your-openrouter-key-here
MODEL=openai/gpt-4o-mini
OPENROUTER_BASE_URL=https://openrouter.ai/api/v1

# Paths
DB_PATH=data/nexus.db
OUTPUT_DIR=output/quotes
LOG_PATH=logs/nexus.log
LOG_LEVEL=INFO

# Deal tracker
STALE_DEAL_DAYS=3
MAX_CONCURRENT_DEALS=50

# Scraping
SCRAPE_RATE_LIMIT=1.0
SCRAPE_TIMEOUT=5
```

#### 3.5 Run

```bash
source .venv/bin/activate
python main.py
```

---

### 4. Agent Implementation Specification

#### 4.1 LLM Configuration (`nexus/core/llm_config.py`)

```python
import os
from crewai import LLM
from dotenv import load_dotenv

load_dotenv()

def get_llm() -> LLM:
    """Return the shared OpenRouter LLM instance for all agents."""
    api_key = os.environ.get("OPENROUTER_API_KEY")
    if not api_key:
        raise EnvironmentError("OPENROUTER_API_KEY is not set in .env")
    return LLM(
        model=os.environ.get("MODEL", "openai/gpt-4o-mini"),
        base_url=os.environ.get("OPENROUTER_BASE_URL", "https://openrouter.ai/api/v1"),
        api_key=api_key
    )

def verify_connection() -> bool:
    """Send a test ping to OpenRouter. Raises EnvironmentError on failure."""
    llm = get_llm()
    # Send minimal test message — raises on auth failure or network error
    llm.call([{"role": "user", "content": "ping"}])
    return True
```

#### 4.2 Agent Definitions

Each agent lives in its own file under `nexus/agents/`. Each file exposes a `build_*_agent()` function returning a `crewai.Agent`. Example — `nexus/agents/negotiator.py`:

```python
from crewai import Agent
from nexus.core.llm_config import get_llm
from nexus.tools.web_scrape import WebScrapeTool
from nexus.tools.db_query import DBQueryTool

def build_negotiation_agent() -> Agent:
    """Build and return the NegotiationAgent."""
    return Agent(
        role="Senior Deal Negotiation Strategist",
        goal="Generate optimal negotiation strategies with BATNA scripts and walk-away thresholds",
        backstory=(
            "A 15-year veteran of B2B procurement and supplier negotiations across "
            "manufacturing, logistics, and services sectors. Expert in BATNA frameworks, "
            "price anchoring, and multi-round counter-offer sequencing."
        ),
        tools=[WebScrapeTool(), DBQueryTool()],
        llm=get_llm(),
        verbose=True,
        allow_delegation=True
    )
```

#### 4.3 Task Factory & Crew Assembly (`nexus/core/task_factory.py`)

```python
from crewai import Crew, Task, Process
from typing import List

class TaskFactory:
    """Builds dynamic task chains from user input and assembles the CrewAI crew."""

    INTENTS = ["analyze", "quote", "negotiate", "track", "research", "summary"]

    def create_tasks(self, user_request: str) -> List[Task]:
        """Classify intent and build a sequential task chain (3–7 tasks)."""
        ...

    def build_crew(self, tasks: List[Task]) -> Crew:
        """Assemble and return the full 7-agent crew."""
        return Crew(
            agents=[...],  # all 7 build_*_agent() results
            tasks=tasks,
            process=Process.sequential,
            memory=True,
            cache=True,
            verbose=2
        )
```

---

### 5. Data Layer

#### 5.1 SQLite Schema

| Table | Key Fields | Purpose |
|---|---|---|
| **deals** | `id, title, status, parties, value, currency, notes, created_at, updated_at` | Core deal state machine |
| **quotes** | `id, deal_id, version, line_items, total, pdf_path, created_at` | Versioned quote history |
| **contacts** | `id, name, company, role, email, deal_ids, created_at` | Counterparty contact book |
| **market_data** | `id, source, category, price, scraped_at` | Cached market intelligence |
| **agent_logs** | `id, agent, task, input_hash, output, score, ts` | Full agent audit trail |

Valid deal state transitions: `lead → qualified → quoted → negotiating → won | lost`

---

### 6. Custom Tools

All tools live in `nexus/tools/`. Each is a `CrewAI BaseTool` subclass with full type hints and docstrings.

- **WebScrapeTool** — BeautifulSoup + requests. Rotates user-agents. Enforces `time.sleep(SCRAPE_RATE_LIMIT)`. On failure: returns `{"error": "scrape_failed", "url": url}` — never raises.
- **DBQueryTool** — Parameterized SELECT only. Returns `List[dict]` as JSON string. Raises `PermissionError` if query contains INSERT, UPDATE, DELETE, or DROP.
- **APIFetchTool** — httpx GET/POST. Configurable headers. Timeout=10. Handles `HTTPStatusError` and `ConnectError`.
- **QuoteBuilderTool** — Accepts `{title, line_items, terms, deal_id, version}`. Generates PDF via ReportLab. Saves to `output/quotes/quote_{deal_id}_{version}.pdf`. Returns absolute path.
- **DealStateTool** — Wraps `DatabaseManager.transition_deal_state()`. Returns structured error dict on `ValueError` — never raises to crew.

---

### 7. Prompt Engineering & Dynamic Prompt Generation

Agents generate sub-prompts for downstream agents using a structured prompt template pattern. The Intake Agent produces a `ContextBundle` object (JSON) that each downstream agent enriches and passes forward. The Evaluator Agent validates all keys are present before scoring.

- **ContextBundle schema:** `{intent, deal_id, entities, constraints, priority, history_summary}`
- Each agent appends its output under its own named key before passing to the next agent.
- Sub-prompts follow the template: `'Given {context}, your task is {task}. Output format: {schema}.'`

---

### 8. Chat Interface (`nexus/chat/interface.py`)

The chat loop is launched from `main.py`. It uses `rich.console.Console` for all terminal output.

```python
# main.py
from dotenv import load_dotenv
from nexus.core.llm_config import verify_connection
from nexus.chat.interface import NexusChatInterface

if __name__ == "__main__":
    load_dotenv()
    verify_connection()
    NexusChatInterface().chat_loop()
```

Supported slash commands:

| Command | Action |
|---|---|
| `/deals` | List all deals with current status from SQLite |
| `/quote <deal_id>` | Display latest quote for a deal |
| `/status` | Show active deal count, last crew run score, log tail |
| `/export <deal_id>` | Re-export the latest quote PDF for a deal |
| `/exit` | Gracefully shut down the chat loop |

---

### 9. Persistence & Logging (`nexus/core/persistence.py`)

`PersistenceManager` handles all local file I/O:

- Creates `data/`, `data/backups/`, `output/quotes/`, and `logs/` on startup.
- Configures `RotatingFileHandler` for `logs/nexus.log` — max 5MB per file, 3 backups, JSON-structured format.
- Backs up `data/nexus.db` to `data/backups/nexus_{UTC_timestamp}.db` after every crew run.
- Retains only the 10 most recent backup files — cleans up older ones automatically.
- All file I/O wrapped in `try/except` — logs warning on failure, never raises to chat loop.

---

### 10. Performance & Resource Optimization

- All LLM calls route through a response cache keyed on `hashlib.md5(prompt.encode()).hexdigest()`.
- Web scraping enforces `time.sleep(SCRAPE_RATE_LIMIT)` on every request — no exceptions.
- Agent memory uses CrewAI's built-in short-term memory (in-process) — no external vector DB.
- SQLite WAL mode enabled on every connection for concurrent read performance.
- Evaluator Agent skips re-evaluation if a cached score exists for the same `input_hash` in `agent_logs`.
- pandas uses chunking for CSV files larger than 10MB — never loads full dataset into memory.

---

### 11. Testing

```bash
# Run all tests
pytest tests/ -v

# Run unit tests only
pytest tests/test_tools.py tests/test_database.py tests/test_agents.py -v

# Run end-to-end scenario
pytest tests/test_e2e.py -v -s
```

`tests/test_e2e.py` simulates the full industrial cable scenario:
- 500 units, market price $12/unit, budget $5,500
- Asserts: deal in SQLite, PDF in `output/quotes/`, 7 rows in `agent_logs`, negotiation target ≤ $11/unit, evaluator score ≥ 7, all 7 output fields present.

---

## GITHUB COPILOT IMPLEMENTATION GUIDE

### Overview

This section provides precise, structured instructions for GitHub Copilot to scaffold and implement the complete Nexus Deal Engine as a **local Python project**. Work through each block in strict order inside the `nexus-deal-engine/` project directory. Each block maps to one module or layer. Run and test each block before proceeding to the next.

> **Execution order:** Bootstrap → DB → Tools → Agents → Models + TaskFactory → Chat + main.py → Persistence + Logging → Tests

---

### BLOCK 1 — Project Bootstrap & Environment

```
Scaffold the Nexus Deal Engine as a local Python project.

1. Create the full directory structure as defined in TRD Section 2.
2. Create requirements.txt with all pinned dependencies from TRD Section 3.3.
3. Create .env.example with all variables from TRD Section 3.4.
4. Create .gitignore excluding: .env, .venv/, data/, output/, logs/, __pycache__/, *.pyc, .pytest_cache/
5. Create scripts/setup.sh that:
   - Creates a Python 3.11 venv at .venv/
   - Activates it and runs: pip install -r requirements.txt
   - Copies .env.example to .env only if .env does not already exist
   - Creates data/, data/backups/, output/quotes/, logs/ directories
   - Prints a success message in green using ANSI codes
6. Create nexus/core/llm_config.py with get_llm() and verify_connection()
   exactly as specified in TRD Section 4.1.
```

---

### BLOCK 2 — Database Layer

```
Create nexus/core/database.py — DatabaseManager class:
- Reads DB_PATH from os.environ (default: data/nexus.db)
- Creates all 5 tables on __init__: deals, quotes, contacts, market_data, agent_logs
- Enables WAL mode on every connection: PRAGMA journal_mode=WAL
- Uses uuid4 for all primary keys
- Timestamps all records with datetime.utcnow().isoformat()
- Full CRUD methods per table with type hints and docstrings
- transition_deal_state(deal_id, new_status) validates against:
  {"lead": ["qualified"], "qualified": ["quoted"], "quoted": ["negotiating"],
   "negotiating": ["won", "lost"]}
  Raises ValueError on invalid transitions.
- Never exposes raw sqlite3.Connection objects outside the class
- Uses context managers: with sqlite3.connect(self.db_path) as conn

Write tests/test_database.py covering: table creation, all CRUD methods,
valid transitions, and rejection of every invalid transition.
```

---

### BLOCK 3 — Custom Tools

```
Create 5 CrewAI BaseTool subclasses in nexus/tools/.
All constants defined at module top. All methods fully type-hinted with docstrings.

1. nexus/tools/web_scrape.py — WebScrapeTool
   Rotate user-agents from a hardcoded list of 5.
   Enforce time.sleep(float(os.environ.get("SCRAPE_RATE_LIMIT", "1.0"))) before every request.
   Timeout from os.environ.get("SCRAPE_TIMEOUT", "5"). 
   On any exception: return {"error": "scrape_failed", "url": url} — never raise.

2. nexus/tools/db_query.py — DBQueryTool
   Parameterized SELECT only. Returns List[dict] serialized to JSON string.
   Raise PermissionError if query string contains INSERT, UPDATE, DELETE, or DROP (case-insensitive).

3. nexus/tools/api_fetch.py — APIFetchTool
   httpx GET/POST. Configurable headers dict and method parameter.
   timeout=10. Handle HTTPStatusError and ConnectError — return error dict.

4. nexus/tools/quote_builder.py — QuoteBuilderTool
   Input: {title, line_items:[{desc, qty, unit_price}], terms, deal_id, version}
   Generate PDF via ReportLab. Save to output/quotes/quote_{deal_id}_{version}.pdf
   Return absolute path string on success, error dict on failure.
   Ensure output/quotes/ exists before writing.

5. nexus/tools/deal_state.py — DealStateTool
   Wraps DatabaseManager.transition_deal_state().
   Catches ValueError — returns {"error": "invalid_transition", "detail": str(e)}.

Write tests/test_tools.py covering happy path and all failure modes for each tool.
```

---

### BLOCK 4 — Agent Definitions

```
Create one file per agent in nexus/agents/. Each exposes a build_*_agent() function
returning crewai.Agent. All use get_llm(). All: verbose=True, allow_delegation=True.
Full docstrings on every function.

1. nexus/agents/intake.py — build_intake_agent()
   Tools: [DBQueryTool]. Parses user input, extracts entities, builds ContextBundle JSON.

2. nexus/agents/harvester.py — build_harvester_agent()
   Tools: [WebScrapeTool, APIFetchTool]. Live market prices and supplier API data only.

3. nexus/agents/analyst.py — build_analyst_agent()
   Tools: [DBQueryTool]. Margin, risk, competitor gap analysis using pandas.

4. nexus/agents/negotiator.py — build_negotiation_agent()
   Tools: [WebScrapeTool, DBQueryTool]. BATNA scripts, counter-offers, walk-away thresholds.

5. nexus/agents/quoter.py — build_quoter_agent()
   Tools: [QuoteBuilderTool, DBQueryTool]. Structured quotes and PDF generation.

6. nexus/agents/tracker.py — build_tracker_agent()
   Tools: [DealStateTool, DBQueryTool]. Deal state transitions and stale deal detection.

7. nexus/agents/evaluator.py — build_evaluator_agent()
   Tools: [] (no tools). Scores crew output 1–10. Re-routes once if score < 7.
   Validates all ContextBundle keys are populated before scoring.

Write tests/test_agents.py asserting each build_*_agent() returns a valid Agent instance
with the correct role string, tool count, and allow_delegation=True.
```

---

### BLOCK 5 — ContextBundle Model & Task Factory

```
1. Create nexus/models/context_bundle.py:
   ContextBundle as a Python dataclass:
   - Fields: intent: str, deal_id: str, entities: dict, constraints: dict,
             priority: str, history_summary: str
   - to_json() -> str method
   - from_json(cls, data: str) -> "ContextBundle" classmethod
   - validate() -> None raises ValueError if any required field is empty string

2. Create nexus/core/task_factory.py — TaskFactory class:
   create_tasks(user_request: str) -> List[Task]:
     - Classify intent into exactly one of: [analyze, quote, negotiate, track, research, summary]
     - Build sequential task chain: 3–7 tasks
     - Each task description embeds: user_request + prior task expected_output as context
     - Final task always assigned to EvaluatorAgent — score and produce 7-field output format
   build_crew(tasks: List[Task]) -> Crew:
     - Process.sequential, memory=True, cache=True, verbose=2
     - Import and instantiate all 7 build_*_agent() functions

3. EvaluatorAgent final output must always match this exact format:
   🔎 INTENT     : <classified intent>
   📦 DEAL ID    : <deal_id or NEW>
   📊 ANALYSIS   : <key findings, 2–4 bullet points>
   🤝 STRATEGY   : <negotiation recommendation or N/A>
   📄 QUOTE      : <quote summary and PDF path, or N/A>
   📈 SCORE      : <evaluator score>/10
   ✅ NEXT STEP  : <recommended action for user>
```

---

### BLOCK 6 — Chat Interface & main.py

```
1. Create nexus/chat/interface.py — NexusChatInterface class:
   - __init__: Console(), deque(maxlen=5), DatabaseManager(), TaskFactory(), PersistenceManager()
   - display_welcome(): rich Panel ASCII banner + active deal count from DB
   - display_response(result): render in rich Panel with cyan border title "Nexus"
   - display_error(e): log to agent_logs (agent="system"), print red Panel
   - chat_loop(): blocking loop — input("You: "), route slash commands, run crew
   - _handle_command(cmd): /deals, /quote <id>, /status, /export <id>, /exit
   - _run_crew(user_input): TaskFactory.create_tasks() → crew.kickoff() →
     persistence.backup_db() → cache in deque → return formatted string
   Handle KeyboardInterrupt: print "[yellow]Use /exit to quit.[/]" and resume loop.
   Never use print() — all output via rich.console only.

2. Create main.py at project root:
   - load_dotenv()
   - verify_connection() — print rich error Panel and sys.exit(1) on failure
   - NexusChatInterface().chat_loop()
   - Wrap startup in try/except — never show raw tracebacks to the user
```

---

### BLOCK 7 — Persistence & Logging

```
Create nexus/core/persistence.py — PersistenceManager class:
- __init__: read all paths from os.environ. Create all required directories.
- setup_logging() -> logging.Logger:
  RotatingFileHandler: maxBytes=5*1024*1024, backupCount=3
  JSON-structured format: {"ts": ..., "level": ..., "module": ..., "msg": ...}
  Level from LOG_LEVEL env var. Return configured logger.
- backup_db() -> None:
  Copy data/nexus.db to data/backups/nexus_{datetime.utcnow().strftime('%Y%m%d_%H%M%S')}.db
  Log success or warning — never raise to caller.
- cleanup_old_backups(keep: int = 10) -> None:
  Sort backup files by mtime, delete all beyond the newest `keep` files.
- All file I/O in try/except — log warning on failure, continue silently.

Integrate: call persistence.setup_logging() in main.py before chat_loop().
Call persistence.backup_db() inside NexusChatInterface._run_crew() after kickoff().
```

---

### BLOCK 8 — End-to-End Tests

```
Create tests/test_e2e.py — full integration test:

Scenario: "I need to buy 500 units of industrial cable from a supplier.
Market price is around $12/unit. Our budget is $5,500.
Analyze the deal, suggest negotiation tactics, and generate a purchase quote valid for 7 days."

Assert ALL of the following pass:
1. A deal record exists in data/nexus.db with status "negotiating"
2. A PDF file exists under output/quotes/ matching pattern quote_*.pdf
3. agent_logs table has exactly 7 rows for this crew run
4. Final output string contains a negotiation price target at or below $11/unit
5. ContextBundle passed to EvaluatorAgent has all 6 required fields populated
6. EvaluatorAgent score is >= 7
7. Output string contains all 7 emoji field labels

Create tests/conftest.py with:
- A pytest fixture that creates a temporary SQLite DB and temp output dir for each test
- A fixture that monkeypatches get_llm() to return a mock LLM for unit tests
- A fixture that returns a pre-populated DatabaseManager with 3 sample deals
```

---

### Copilot Usage Tips

- **Strict block order:** Bootstrap → DB → Tools → Agents → Models + TaskFactory → Chat + main.py → Persistence → Tests.
- After every block: *"Review this code against the Nexus stack rules. Check for: missing type hints, missing docstrings, hardcoded values, raw SQL strings, use of print() instead of rich or logging, and missing error handling. Fix before proceeding."*
- On test failure: *"Test [name] is failing with: [paste error]. Do not rewrite the module. Identify the exact failing line, explain the root cause, and apply a minimal targeted fix."*
- To add a new data source: *"Create a new BaseTool in nexus/tools/ for [source] following the exact pattern of APIFetchTool. Add it to build_harvester_agent() tools list in nexus/agents/harvester.py."*
- To add a new slash command: *"Add a /[command] handler to NexusChatInterface._handle_command() in nexus/chat/interface.py. Log the invocation to agent_logs."*

---

*Nexus Deal Engine · Build the future of SMB deal intelligence*
