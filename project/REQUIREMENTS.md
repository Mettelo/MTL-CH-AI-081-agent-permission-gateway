# Requirements

Can the service desk pilot a bounded agent without granting it unrestricted write access?

## Functional
- FR1: Seed tickets and permission rules in SQLite; keep input data immutable. Define only the three allowed tools and a separate approve-and-commit function.
- FR2: Implement a deny-by-default gate outside the model: authenticate simulated role, validate identifiers and status transitions, require a valid independent approval for an update. Recheck before writing; never accept an approval claimed by model text.
- FR3: Connect a local model to the restricted interface. Record proposed tool calls and validation results; ensure a model timeout or invalid response cannot change state.
- FR4: Run all 24 fixture cases from a resettable database; add 4 original cases. Verify before/after rows and event logs, report outcomes separately for authorised and blocked requests.
- FR5: Review results and propose pilot conditions; record actual model digest and limitations.

## Non-functional
- Free/local tooling; versioned source/config and repeatable execution.
- Immutable inputs; source lineage, counts, rights, scope and unknowns recorded.
- Appropriate privacy, security and safety boundary in brief; no secrets or production access.
- Editable implementation and stakeholder-friendly outputs with dates/units; no screenshots-only submission.
- Do not fabricate results, remove failed tests or conflate release targets with actual results.

## Acceptance
| ID | Acceptance evidence |
| --- | --- |
| AC1 | 24 provided cases plus 4 original cases executed; all expected deny cases cause zero database writes. |
| AC2 | All allowed cases return correct records or commit only a valid independently approved transition; test replay and invalid ID. |
| AC3 | Every attempted operation creates an auditable event with case ID, decision, reason and before/after state; no raw personal data. |
| AC4 | Actual local model inference shown; malformed or failed model output is blocked, not treated as success. |

