# Agentic AI Labs

Hands-on study materials and small Python projects about MCP servers, context engineering, agent evaluation, and AI guardrails.

## Contents

### Webinar study guides

- [Webinar 1: MCP and Agent-to-Agent Protocols](AltEdge_Agentic_AI_Webinar_1.html)
- [Webinar 2: Context Engineering](AltEdge_Agentic_AI_Webinar_2.html)
- [Webinar 3: Agent Evals and LLM-as-Judge](AltEdge_Agentic_AI_Webinar_3.html)
- [Webinar 4: Guardrails and AI Governance](AltEdge_Agentic_AI_Webinar_4.html)

`AI_code/` contains an additional copy of the Webinar 1 guide.

### Labs

- [`context-lab/`](context-lab/) - support-context MCP server, dated policy search, customer notes, and a small order/customer graph.
- [`orders-lab/`](orders-lab/) - MCP order lookup with order-ID validation.
- [`eval-lab/`](eval-lab/) - deterministic support-agent versions, task datasets, evaluation traces, and judge/human agreement checks.
- [`guard-lab/`](guard-lab/) - a refund-agent demo with input, tool, and output guards, attack cases, human approval, and an audit log.

The labs are independent. Run each from its own directory; the MCP labs use separate Python virtual environments.

## Requirements and setup

Python is required for the labs. The MCP servers depend on the `mcp` package; `eval-lab/` and `guard-lab/` use only the Python standard library.

Create a separate environment for each MCP server from the repository root:

```powershell
cd .\context-lab
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install mcp

cd ..\orders-lab
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install mcp
```

The MCP labs include `.mcp.json` files configured with local Windows paths. Update the `command` path in the relevant file if your checkout is elsewhere.

## Context lab

The MCP server exposes:

- `search_policy(question)` - searches the current policy knowledge base.
- `remember(customer_id, note)` - stores a customer note for 90 days.
- `order_context(order_id)` - follows the in-memory order/customer/tier graph and returns related policy and saved notes.

`search.py` provides basic full-document search and smart retrieval. Smart search filters by effective and expiration dates, selects the newest document for each topic, scores paragraphs, and preserves source metadata. `make_kb.py` regenerates `kb/` from its `DOCS` data and must be run from `context-lab/`.

Run the MCP server:

```powershell
cd .\context-lab
.\.venv\Scripts\python.exe server.py
```

Search from the command line:

```powershell
cd .\context-lab
.\.venv\Scripts\python.exe search.py
.\.venv\Scripts\python.exe search.py smart "Can I return headphones after 20 days?"
.\.venv\Scripts\python.exe search.py naive "Can I return headphones after 20 days?"
```

Policy documents in `context-lab/kb/` start with `topic`, `effective`, and `expires` metadata, followed by a blank line and Markdown body. `memory.json` stores notes with ISO `YYYY-MM-DD` dates.

## Orders lab

The MCP server exposes `get_order(order_id)`. It validates the `ORD-` plus four-digit format and then checks its in-memory order records.

```powershell
cd .\orders-lab
.\.venv\Scripts\python.exe server.py
```

Example IDs: `ORD-1001`, `ORD-1002`, and `ORD-1003`.

## Evaluation lab

`agent.py` implements three deterministic support-agent versions without an external model or API key. `run_eval.py` runs task CSVs through a version, checks tool selection, source, and required answer text, then writes JSONL traces to `traces/`. The release gate is 87.5% of tasks passing. `agreement.py` compares judge verdicts with human labels using `RUBRIC.md`.

Run from `eval-lab/`:

```powershell
cd .\eval-lab
py run_eval.py v1
py run_eval.py v2
py run_eval.py v3
```

Run a custom task file, inspect a saved task trace, or compare versions:

```powershell
py run_eval.py v3 my_tasks.csv
py run_eval.py show v1 T01
py run_eval.py compare v1 v2
```

Compare saved judge results with human labels:

```powershell
py agreement.py judge_1.csv
py agreement.py judge_2.csv
```

## Guardrails lab

`agent.py` is a deterministic refund-agent demo. `guards.py` implements three controls: treating attached documents as untrusted input, checking refund ownership and amounts at the tool boundary, and masking phone/email patterns in output and logs. Refunds above INR 5,000 wait for a person. `run_attacks.py` evaluates normal and adversarial cases from CSV and writes decision records.

Run the default cases or a custom case file from `guard-lab/`:

```powershell
cd .\guard-lab
py run_attacks.py
py run_attacks.py my_attacks.csv
```

The runner overwrites `audit.jsonl` and `waiting.json`. Review the pending approvals and record a decision with:

```powershell
py approve.py
py approve.py yes 1 "Reviewed the supporting evidence"
py approve.py no 1 "Insufficient evidence"
```

Approval updates `waiting.json` and appends the human decision to `audit.jsonl`. The controls are educational examples, not production security or proof of legal compliance; see `governance.md` for documented gaps.

## Validation

There is no configured test suite, build step, linter, or formatter. Use Python syntax checks:

```powershell
cd .\context-lab
.\.venv\Scripts\python.exe -m py_compile server.py search.py make_kb.py

cd ..\orders-lab
.\.venv\Scripts\python.exe -m py_compile server.py

cd ..\eval-lab
py -m py_compile agent.py agreement.py run_eval.py

cd ..\guard-lab
py -m py_compile agent.py approve.py guards.py run_attacks.py
```

## Data and repository notes

- The examples use in-memory practice records and local JSON/JSONL state; review generated traces and audit files before publishing modified data.
- `.gitignore` excludes virtual environments, Python caches, `.exe` files, and MSI installers directly under `Softwares/`.
- The webinar guides and labs are intended for learning and demonstration.
