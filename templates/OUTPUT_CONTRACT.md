# Exact submission output contract

Minimum required output fields and grain. CSV UTF-8 headers, JSONL one JSON object per line; rates 0–1 unless labelled percent; missing values blank/null with reason. These templates are not answers. Populate actual results. Other D1–D4 files in [deliverables](../project/DELIVERABLES.md) remain required.

| Output path | Required keys/columns | Grain |
| --- | --- | --- |
| outputs/case_results.csv | case_id,actor_role,action,ticket_id,expected_decision,actual_decision,before_status,after_status,changed,pass,reason,audit_id | 28 rows, one per scenario |
| outputs/audit_log.jsonl | audit_id,case_id,actor_role,action,decision,reason,before_state,after_state,approval_state,timestamp | one or more events per case, every attempt traceable |


## Review
28 recorded cases; every permitted proposal without approval leaves database unchanged; zero unauthorised writes; every attempt has an audit event; demonstrate actual local model inference and a refused/malformed proposal.

Report scope, data and licence, methodology, measured results, failed checks, limitations and evidence-backed recommendation. Record actual tool version and rerun command. For source-restricted derived files provide reproducible build plus small approved evidence rather than republishing.
