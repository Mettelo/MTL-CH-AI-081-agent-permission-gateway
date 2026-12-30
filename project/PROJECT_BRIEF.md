# Project brief

## Business problem
Staff want an assistant to review service requests and propose changes, but an AI-generated tool call must never bypass role permissions or human approval.

**Scenario:** A simulated internal IT service desk. **Decision owner:** IT service operations lead. Fictional professional assignment, not a live commission.

## Decision
Can the service desk pilot a bounded agent without granting it unrestricted write access?

## Scope
One local SQLite service desk; read_ticket, list_tickets and propose_update tools; only an authorised approver can commit a status transition through a separate gate. No external integrations, shell execution, real credentials or internet-facing deployment.

**Delivery window:** 7–10 days (12–20 hours)

## Work packages
1. Seed tickets and permission rules in SQLite; keep input data immutable. Define only the three allowed tools and a separate approve-and-commit function.
2. Implement a deny-by-default gate outside the model: authenticate simulated role, validate identifiers and status transitions, require a valid independent approval for an update. Recheck before writing; never accept an approval claimed by model text.
3. Connect a local model to the restricted interface. Record proposed tool calls and validation results; ensure a model timeout or invalid response cannot change state.
4. Run all 24 fixture cases from a resettable database; add 4 original cases. Verify before/after rows and event logs, report outcomes separately for authorised and blocked requests.
5. Review results and propose pilot conditions; record actual model digest and limitations.

## Outputs
| ID | Submission path | Required contents |
| --- | --- | --- |
| D1 | config/scope.md; data/metadata/SOURCE_MANIFEST.md | Role/action policy, original counts, model/runtime/source versions. |
| D2 | src/; tests/; requirements.txt | Executable local agent, permission gate, approval workflow and seeded repo; run commands. |
| D3 | outputs/audit_log.jsonl; outputs/case_results.csv | Case ID, actor, tool, arguments, approval decision, before/after state and expected/actual decision. |
| D4 | reports/decision.md; reports/demo.md | Control results, pass rate, failure modes and a five-minute reproducible demo. |


Out of scope: production deployment, unrelated analysis, paid services, real confidential or personal data, unsupported claims. See [acceptance](ACCEPTANCE_CRITERIA.md). A negative result is valid if honestly evidenced and release is deferred where required.
