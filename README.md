# AI IT Support Assistant — Project README

An agentic AI operations assistant for a fictional organization, built with **LangGraph**, **LangChain/OpenAI**, and **Streamlit**. It answers IT how-to questions from a local knowledge base, looks up support tickets, and creates new tickets with validation and duplicate prevention.

## Problem Statement

Employees need fast answers to common IT questions and a simple way to check or raise tickets. Without an assistant, they search documentation manually and submit duplicate tickets, while support staff handle repetitive requests. This project shows a realistic, locally runnable agent that understands a request, picks the right tool, keeps conversation state, and responds safely.

## Solution Overview

A Streamlit chat interface sends each user message to a compiled LangGraph workflow:

1. A **router LLM** turns the conversation into a structured `RouteDecision` (intent + extracted fields).
2. Conditional edges choose **Knowledge Search**, **Ticket Lookup / Duplicate Check**, or **Ticket Creation**; missing details go to **Clarification**.
3. Local `@tool` functions read/write JSON and CSV files and return tagged text (`[KB:...]`, `[EMPLOYEE]`, `[TICKET:...]`, `[CREATED]`, `[DUPLICATE]`, `[ERROR]`).
4. A **responder LLM** answers grounded strictly in the tool output.
5. `MemorySaver` checkpoints state per `thread_id`; the UI shows chat history, tokens/cost, tool logs, and a pre-filled ticket form.

## Architecture Diagram ##

```text
Streamlit app.py  (_run_graph_turn → graph.invoke with thread_id)
                │
                ▼
START → conditional_router  (router LLM → RouteDecision)
        ├─ intent=knowledge      → knowledge_node → search_knowledge_base()
        ├─ intent=lookup/create  → search_ticket_node → lookup_tickets()
        │     ├─ create + no duplicate → create_ticket_node → create_ticket()
        │     └─ lookup result or duplicate ──────────────────────┐
        └─ intent=clarify → respond_node (missing_info_prompt)  ──┤
                                                                  ▼
                                       respond_node (base LLM, grounded)
                                                                  │
                                                                 END
                  final state → app.py (answer, logs, cost, form)
```

Local data: `data/knowledge_base.json` (50 articles), `data/tickets.json` (9 tickets), `data/employees.csv` (50 employees).

## Technology Stack

| Area | Technology |
|---|---|
| Language | Python 3.10+ (Tested 3.14.5) |
| Agent orchestration | LangGraph (`StateGraph`, conditional edges, `MemorySaver`) |
| LLM integration | LangChain Core + `langchain-openai` (`ChatOpenAI`, structured output) |
| UI | Streamlit |
| Validation / config | Pydantic, PyYAML, `python-dotenv` |
| Data | Local JSON and CSV files |
| Logging | Python `logging` wrapper with aspect labels |

## Project Structure

```text
ops-assistant/
├── app.py            # Streamlit UI, session memory, ticket form, cost/log helpers
├── graph.py          # builds LLM clients and compiles the LangGraph workflow
├── nodes.py          # router, tool nodes, responder, routing & token helpers
├── tools.py          # search_knowledge_base, lookup_tickets, create_ticket (@tool)
├── schema.py         # RouteDecision, AgentState, ChatMessage, TicketDraft, SessionMemory
├── config.py         # YAML loading, _deep_merge defaults, Pydantic validation
├── config.yaml       # model, router, KB, ticket, storage and UI settings
├── logger.py         # CONFIG / TOOL / LLM / GRAPH / UI loggers and CLI flags
├── data/             # knowledge_base.json (50), tickets.json (9), employees.csv (50)
├── requirements.txt  # runtime dependencies
├── README.md         # beginner guide; tool_call.md: explicit tool-calling flow
```

## Setup Instructions

**Prerequisites:** Python 3.10+ (Tested 3.14.5) with `pip`, an OpenAI API key, and network access for LLM calls.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Create `.env` in the project root and add your key:

```dotenv
OPENAI_API_KEY=sk-proj-...
```

## Environment Variable Requirements

| Variable | Required | Purpose |
|---|---|---|
| `OPENAI_API_KEY` | Yes | Authenticates `ChatOpenAI` calls for the router and responder; loaded by `load_dotenv()` in `app.py`. |

No other environment variables are used. All non-secret settings live in `config.yaml`.

## How to Run the Application

```bash
streamlit run app.py
# optional logging flags (after --):
streamlit run app.py -- --debug
streamlit run app.py -- --no-datetime
```

Open the Streamlit URL shown in the terminal (normally `http://localhost:8501`). Use the sidebar **Clear / Reset Conversation** button to start a fresh thread.

## Sample Inputs

| Goal | Example user message |
|---|---|
| Knowledge search | “My VPN will not connect. How do I fix it?” |
| Ticket lookup | “What is the status of ticket INC-2001?” or “Show my tickets — EMP1024” |
| Ticket creation | “My VPN is not working. Please raise a ticket.” → Employee ID `EMP1001`, Category `VPN`, Priority `High`, Title `VPN disconnects every 20 minutes`, Description `VPN drops every 20 minutes on home Wi-Fi; reconnecting does not help.` |
| Clarification | “I have a VPN issue.” → assistant asks for the missing employee ID and ticket fields |

## Sample Outputs

Exact wording comes from the responder LLM; examples of grounded content with the seed data:

- **Knowledge search** — cites `[KB:KB001016] VPN will not connect (VPN)` and summarizes its troubleshooting steps (connectivity, sign-in/MFA, client settings, escalation).
- **Ticket lookup** (`INC-2001`) — “Ticket INC-2001 — Laptop battery drains rapidly (Hardware, Priority: Medium) is **In Progress**.” Owner: Ananya Rao, EMP1024, Engineering, MacBook Pro 14.
- **Ticket creation** — `[CREATED] Ticket INC-2010 opened for EMP1001 (VPN, Priority: High, Status: Open).` (next ID after seed `INC-2009`).
- **Duplicate** — `[DUPLICATE] Active VPN ticket already exists: INC-2003 (VPN is not running, Status: Open). No new ticket created.`
- **Sidebar log** — `INTENT: lookup | EMP: EMP1024 | DUPLICATE: False`, tokens, estimated USD cost, and raw `tool_output`.

## Key Design Decisions

- **Explicit LangGraph routing over a free-form agent:** predictable tool selection, clear branches, easier testing and safety.
- **Structured router output:** Pydantic `RouteDecision` with `include_raw=True` gives typed fields, reliable routing, and token accounting.
- **Grounded responses:** the responder receives `tool_output` and must not invent ticket IDs, statuses, or facts.
- **Defense in depth:** required fields are enforced in the router, Streamlit form, and `create_ticket`; employee existence, minimum lengths, and active-ticket duplicates are validated in tools.
- **State strategy:** `MemorySaver` keyed by `thread_id` keeps messages plus `employee_id`, `category`, `title`, `description`; `ticket_id` is not persisted to avoid stale lookups.
- **Safe persistence & config-first:** `tickets.json` writes use temp file + `os.replace`; tools return `[ERROR] ...` instead of crashing; `config.yaml` merges over defaults via `_deep_merge` and is validated by Pydantic (`ConfigError` on bad input).

## Limitations

- In-memory `MemorySaver` only: history is lost on restart and not shared across users.
- Requires an OpenAI API key and internet access; no offline/fallback LLM.
- Knowledge search uses keyword/term scoring, not embeddings or semantic ranking.
- JSON/CSV storage lacks multi-writer locking/database; suitable for a single-user demo only.
- Duplicate detection covers only active statuses (`Open`, `In Progress`) in the same category; token counts/costs are estimates.
