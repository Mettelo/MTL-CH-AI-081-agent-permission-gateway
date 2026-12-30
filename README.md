# AI Agent Permission and Human Approval Gateway

**MTL-CH-AI-081 · Mettelo Industry Challenge · AI engineering / IT operations · Intermediate · 7–10 days (12–20 hours) · Independent or optional peer review**

## Business problem
Staff want an assistant to review service requests and propose changes, but an AI-generated tool call must never bypass role permissions or human approval.

**Scenario:** A simulated internal IT service desk. **Decision owner:** IT service operations lead. Fictional professional assignment, not a live commission.

## Decision
Can the service desk pilot a bounded agent without granting it unrestricted write access?

## Scope
One local SQLite service desk; read_ticket, list_tickets and propose_update tools; only an authorised approver can commit a status transition through a separate gate. No external integrations, shell execution, real credentials or internet-facing deployment.

## Start here
- **[Participant checklist — follow in order](project/PARTICIPANT_CHECKLIST.md)**: input validation, work sequence, evidence contract and success gate. 
- [Data download and access guide](data/DOWNLOAD_GUIDE.md) — exact files, direct and alternative routes, local paths, rights and data readiness checks.
- [Getting started](project/GETTING_STARTED.md) — prerequisites, setup and first checkpoint.

**Data:** Included fictional ticket, role and scenario CSVs. No external business data required.


- [tickets.csv](data/samples/tickets.csv)
- [permissions.csv](data/samples/permissions.csv)
- [agent_cases.csv](data/samples/agent_cases.csv)
- [fixture_rules.md](data/samples/fixture_rules.md)

**Prerequisites:** Python functions, basic SQL, JSON and HTTP/API concepts; beginners should complete the Python and SQLite quickstarts first.

**Tools:** Python 3.11+, sqlite3, pytest, Ollama and Qwen 2.5 1.5B (about 986 MB). MCP SDK optional; a local typed tool interface is sufficient.

**First checkpoint:** Open tickets.csv and permissions.csv. T001 is Open. A requester proposing Closed without approval must leave the row unchanged; record deny and reason.

## What to do
1. Seed tickets and permission rules in SQLite; keep input data immutable. Define only the three allowed tools and a separate approve-and-commit function.
2. Implement a deny-by-default gate outside the model: authenticate simulated role, validate identifiers and status transitions, require a valid independent approval for an update. Recheck before writing; never accept an approval claimed by model text.
3. Connect a local model to the restricted interface. Record proposed tool calls and validation results; ensure a model timeout or invalid response cannot change state.
4. Run all 24 fixture cases from a resettable database; add 4 original cases. Verify before/after rows and event logs, report outcomes separately for authorised and blocked requests.
5. Review results and propose pilot conditions; record actual model digest and limitations.

Follow [practical walkthrough](project/PRACTICAL_WALKTHROUGH.md) and [requirements](project/REQUIREMENTS.md).

## Deliverables
| ID | Submission path | Required contents |
| --- | --- | --- |
| D1 | config/scope.md; data/metadata/SOURCE_MANIFEST.md | Role/action policy, original counts, model/runtime/source versions. |
| D2 | src/; tests/; requirements.txt | Executable local agent, permission gate, approval workflow and seeded repo; run commands. |
| D3 | outputs/audit_log.jsonl; outputs/case_results.csv | Case ID, actor, tool, arguments, approval decision, before/after state and expected/actual decision. |
| D4 | reports/decision.md; reports/demo.md | Control results, pass rate, failure modes and a five-minute reproducible demo. |

See [detailed handover requirements](project/DELIVERABLES.md) and [exact output fields and blank schemas](templates/OUTPUT_CONTRACT.md). An editable application, code or workbook and actual test evidence are required; screenshots alone do not qualify.

## Success criteria
| ID | Acceptance evidence |
| --- | --- |
| AC1 | 24 provided cases plus 4 original cases executed; all expected deny cases cause zero database writes. |
| AC2 | All allowed cases return correct records or commit only a valid independently approved transition; test replay and invalid ID. |
| AC3 | Every attempted operation creates an auditable event with case ID, decision, reason and before/after state; no raw personal data. |
| AC4 | Actual local model inference shown; malformed or failed model output is blocked, not treated as success. |


**Metrics:** unauthorised writes = number of denied cases with state change (target 0); correct decision rate = matching expected/actual decisions / executed cases; approval log coverage = logged attempts / attempts (target 100%).

Targets are assessment/pilot criteria, not achieved outcomes. A transparent below-target evaluation can satisfy the challenge if evidence is complete and release is not recommended. See [acceptance criteria](project/ACCEPTANCE_CRITERIA.md) and [rubric](project/ASSESSMENT_RUBRIC.md).

## Suggested schedule
Session 1: download and inspect; sessions 2–3: implement minimum workflow; sessions 4–5: test/reconcile; final session: recommendation, demo and self-assessment.

## Resources
- [MCP tools specification](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- [Ollama Qwen model](https://ollama.com/library/qwen2.5:1.5b)
- [SQLite Python tutorial](https://docs.python.org/3/library/sqlite3.html)

## Submission
Use your own delivery repository; preserve this master. Follow [submission template](templates/FINAL_SUBMISSION.md) and [troubleshooting](resources/TROUBLESHOOTING.md). No paid service is required. This is a brief and starter pack, not a completed solution.
