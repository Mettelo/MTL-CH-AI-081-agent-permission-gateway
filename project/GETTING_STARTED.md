# Getting started

## Setup
Python functions, basic SQL, JSON and HTTP/API concepts; beginners should complete the Python and SQLite quickstarts first.

**Recommended tools:** Python 3.11+, sqlite3, pytest, Ollama and Qwen 2.5 1.5B (about 986 MB). MCP SDK optional; a local typed tool interface is sufficient.

Install [Python](https://www.python.org/downloads/) (3.11 recommended). From repository root run `python -m venv .venv`; activate with `.venv\\Scripts\\Activate.ps1` (Windows PowerShell) or `source .venv/bin/activate` (macOS/Linux). Install chosen dependencies in this environment and record actual versions in requirements.txt.
Install [Ollama](https://ollama.com/download). Run `ollama pull qwen2.5:1.5b`, then `ollama run qwen2.5:1.5b "Reply with READY"`. Record `ollama list` and `ollama --version`. CPU is acceptable; allow time and disk storage. 

Create your own delivery repository or local copy. Record master commit, tool versions and scope. Do not commit weights, raw restricted data or secrets.

## First session (60–90 minutes excluding downloads/setup)
1. Read [brief](PROJECT_BRIEF.md) and [deliverables](DELIVERABLES.md).
2. Follow [download guide](../data/DOWNLOAD_GUIDE.md) in order. Make data/raw and data/processed if missing. Complete source manifest.
3. Inspect actual fields: ticket_id, owner_role, status, priority, description; role, tool, allowed; case_id, actor_role, action, ticket_id, requested_status, approval, expected_outcome. All synthetic.
4. **Checkpoint:** Open tickets.csv and permissions.csv. T001 is Open. A requester proposing Closed without approval must leave the row unchanged; record deny and reason.
5. Save a short evidence note with observed source counts and resolved issues; don't start implementation until required files open.

## Recommended sequence
1. Seed tickets and permission rules in SQLite; keep input data immutable. Define only the three allowed tools and a separate approve-and-commit function.
2. Implement a deny-by-default gate outside the model: authenticate simulated role, validate identifiers and status transitions, require a valid independent approval for an update. Recheck before writing; never accept an approval claimed by model text.
3. Connect a local model to the restricted interface. Record proposed tool calls and validation results; ensure a model timeout or invalid response cannot change state.
4. Run all 24 fixture cases from a resettable database; add 4 original cases. Verify before/after rows and event logs, report outcomes separately for authorised and blocked requests.
5. Review results and propose pilot conditions; record actual model digest and limitations.

Use [practical walkthrough](PRACTICAL_WALKTHROUGH.md) and keep expected case outcomes separate from model input.
