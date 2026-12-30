# Deliverables specification

Create these in your delivery repository (not the master brief).

| ID | Submission path | Required contents |
| --- | --- | --- |
| D1 | config/scope.md; data/metadata/SOURCE_MANIFEST.md | Role/action policy, original counts, model/runtime/source versions. |
| D2 | src/; tests/; requirements.txt | Executable local agent, permission gate, approval workflow and seeded repo; run commands. |
| D3 | outputs/audit_log.jsonl; outputs/case_results.csv | Case ID, actor, tool, arguments, approval decision, before/after state and expected/actual decision. |
| D4 | reports/decision.md; reports/demo.md | Control results, pass rate, failure modes and a five-minute reproducible demo. |


D1: source/fixture version, rights, retrieval date/hash, observed counts, stakeholder decision and assumptions. D2: executable entry point or editable workbook with refresh/run steps and actual software versions. D3: case IDs, actual and expected results, failures, traceable evidence and reconciliations; retain full denominator. D4: 1–2 page stakeholder recommendation for IT service operations lead, measured results, limitations and next actions, demonstration.

## Submission extras
- Delivery README with setup/run instructions and D1–D4 file mapping.
- reports/final_submission.md using [template](../templates/FINAL_SUBMISSION.md).
- reports/test_report.md using [test template](../templates/TEST_RESULTS.md).
- reports/self_assessment.md with rubric evidence links.

Equivalent editable formats acceptable if mapped explicitly. Do not commit external raw data unless rights permit redistribution and Mettelo approves; use source manifest and retrieval instructions.

**Derived-data handover:** data/processed is ignored by default to avoid accidentally publishing source-derived personal or restricted data. For a small approved non-sensitive derived artefact, explicitly add it with `git add -f data/processed/<filename>` only after rights/checks; otherwise provide the manifest, schema, small permitted example and reproducible processing command instead. Do not force-add an entire raw or processed directory.

## Exact submission evidence

Use the [output contract](../templates/OUTPUT_CONTRACT.md) and blank CSV headers. 28 recorded cases; every permitted proposal without approval leaves database unchanged; zero unauthorised writes; every attempt has an audit event; demonstrate actual local model inference and a refused/malformed proposal.
