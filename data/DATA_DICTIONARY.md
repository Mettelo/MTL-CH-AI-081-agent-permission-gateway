# Data dictionary — initial contract

**Grain and source:** Included fictional ticket, role and scenario CSVs. No external business data required.

**Expected fields:** ticket_id, owner_role, status, priority, description; role, tool, allowed; case_id, actor_role, action, ticket_id, requested_status, approval, expected_outcome. All synthetic.

Confirm the actual source columns and types. Complete this table for every required and derived field before implementation.

| Observed field | Meaning / unit | Source type | Working type | Null / unknown rule | Key / join role | Non-sensitive example |
|---|---|---|---|---|---|---|
| | | | | | | |

Profile counts, unique keys, missingness, unexpected types and exclusions. Distinguish source baseline exceptions from injected defects. Test oracle fields are never model inputs. See [metric definitions](../project/ACCEPTANCE_CRITERIA.md).
