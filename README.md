# Agentic AI Labs

Hands-on study materials and small Python projects covering MCP servers, context engineering, and agent evaluation.

## Repository contents

- `AltEdge_Agentic_AI_Webinar_1.html` - MCP and agent-to-agent protocols.
- `AltEdge_Agentic_AI_Webinar_2.html` - context engineering, retrieval, memory, and a small knowledge graph.
- `AltEdge_Agentic_AI_Webinar_3.html` - agent evaluations, traces, and LLM-as-judge.
- `AI_code/` - an additional copy of the Webinar 1 study guide.
- `context-lab/` - support-context MCP server and policy-search demo.
- `orders-lab/` - order-lookup MCP server.
- `eval-lab/` - deterministic agent, task datasets, evaluation scripts, and saved traces.

The labs are independent projects. Each MCP lab has its own virtual environment and must be run from its own directory. Do not share virtual environments between labs.

## Setup

Use Python and create a separate environment for each MCP server. From PowerShell:

```powershell
cd D:\context-lab
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install mcp

cd D:\orders-lab
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install mcp
```

The `.venv/` directories are ignored by Git. The `.mcp.json` files use local Windows paths; update their `command` paths if the checkout is not located under `D:\`.

## Context lab

The MCP server exposes:

- `search_policy(question)` - searches the active policy knowledge base.
- `remember(customer_id, note)` - saves a customer note for 90 days.
- `order_context(order_id)` - follows the in-memory order/customer/tier graph and returns applicable policy and saved notes.

`search.py` includes basic full-document search and smart retrieval. Smart search filters by effective and expiration dates, selects the newest document for each topic, scores paragraphs, and preserves source metadata. `make_kb.py` regenerates the Markdown files in `kb/` from its `DOCS` data; run it from `context-lab/`.

Run the MCP server:

```powershell
cd D:\context-lab
.\.venv\Scripts\python.exe server.py
```

Search from the command line:

```powershell
cd D:\context-lab
.\.venv\Scripts\python.exe search.py
.\.venv\Scripts\python.exe search.py smart "Can I return headphones after 20 days?"
.\.venv\Scripts\python.exe search.py naive "Can I return headphones after 20 days?"
```

Policy files in `context-lab/kb/` start with `topic`, `effective`, and `expires` metadata, followed by a blank line and Markdown body. `memory.json` stores notes with ISO `YYYY-MM-DD` dates.

## Orders lab

The MCP server exposes `get_order(order_id)`. It validates the `ORD-` plus four-digit format and then checks the in-memory order records.

```powershell
cd D:\orders-lab
.\.venv\Scripts\python.exe server.py
```

Example IDs: `ORD-1001`, `ORD-1002`, and `ORD-1003`.

Each MCP lab has a `.mcp.json` for stdio launch. The configurations currently point to `D:\context-lab` and `D:\orders-lab`; update them if those paths differ on your machine.

## Evaluation lab

`eval-lab/agent.py` implements three deterministic support-agent versions without an external model or API key. `run_eval.py` runs task CSVs through a version, checks selected tool, source, and required answer text, then writes JSONL traces under `traces/`. The release gate is 87.5% of tasks passing. `agreement.py` compares saved judge verdicts with human labels using the rubric in `RUBRIC.md`.

Run commands from `eval-lab/` with Python available on `PATH`:

```powershell
cd D:\eval-lab
py run_eval.py v1
py run_eval.py v2
py run_eval.py v3
```

Run a single task CSV, inspect a saved trace, or compare versions:

```powershell
py run_eval.py v3 my_tasks.csv
py run_eval.py show v1 T01
py run_eval.py compare v1 v2
```

Compare a saved AI-judge result with the human labels:

```powershell
py agreement.py judge_1.csv
py agreement.py judge_2.csv
```

Evaluation runs write or overwrite the corresponding file in `traces/`. The repository also contains saved task datasets, judge results, human labels, and example traces.

## Validation

There is no configured test suite, build step, linter, or formatter. Run Python syntax checks with each lab's environment:

```powershell
cd D:\context-lab
.\.venv\Scripts\python.exe -m py_compile server.py search.py make_kb.py

cd D:\orders-lab
.\.venv\Scripts\python.exe -m py_compile server.py
```

The evaluation lab uses only the Python standard library:

```powershell
cd D:\eval-lab
py -m py_compile agent.py agreement.py run_eval.py
```

## Repository conventions

- MCP tools use `@mcp.tool()` and return simple serializable values; use `ToolError` for domain errors.
- Keep policy search results' `source` metadata, and `effective` metadata where present.
- Resolve `context-lab` persisted files relative to `server.py`, not the caller's current directory.
- When changing evaluation behavior, keep the task CSV columns (`id`, `kind`, `question`, `tool`, `source`, `must_say`) and trace checks aligned.
- `.gitignore` excludes virtual environments, Python caches, `.exe` files, and MSI installers directly under `Softwares/`.
