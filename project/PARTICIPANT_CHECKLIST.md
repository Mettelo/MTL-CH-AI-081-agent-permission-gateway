# Start here — participant checklist

## 1. Input setup
Clone the repository or use Code → Download ZIP and extract. Open terminal in folder containing README.md. All default data available locally in this repository after clone/ZIP or local preparation. No external data download needed.

| Required file | Format | Minimum input count/check |
| --- | --- | --- |
| data/samples/tickets.csv | csv | 4 |
| data/samples/permissions.csv | csv | 13 |
| data/samples/agent_cases.csv | csv | 24 |
| data/samples/fixture_rules.md | text | 1 |


Optional Python 3.11+ standard-library helper: `python scripts/check_inputs.py`. No packages required for this input check. It opens inputs, checks required fields/counts and prints SHA-256; never overwrites. Non-coding participants can inspect files manually. A failed input check is a blocker; follow [download guide](../data/DOWNLOAD_GUIDE.md). Complete source manifest, including licence and actual counts. 

## 2. Work sequence
Read the 4 ticket rows, 13 permission rules and 24 cases. Use A01/A04/A10/A15 as first checks; reset the database before each scenario. Build deterministic gate before connecting the model. Execute 24 supplied plus 4 original cases, with independent approval and before/after comparisons.

## 3. Deliver evidence
[Detailed deliverables](DELIVERABLES.md), [exact output contract](../templates/OUTPUT_CONTRACT.md), [acceptance criteria](ACCEPTANCE_CRITERIA.md). Submit editable work and actual test results, not just screenshots or empty templates. Record errors, never invent results.

## 4. Completion gate
28 recorded cases; every permitted proposal without approval leaves database unchanged; zero unauthorised writes; every attempt has an audit event; demonstrate actual local model inference and a refused/malformed proposal.

[Assessment rubric](ASSESSMENT_RUBRIC.md). Honest below-pilot outcomes may complete the evaluation; unresolved input, mandatory safety and reproducibility failures cannot count as passes.
