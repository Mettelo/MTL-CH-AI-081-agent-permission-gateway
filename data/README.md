# Data acquisition

**Start with [Download and access guide](DOWNLOAD_GUIDE.md)** for file-specific steps, alternative routes and checks.

Included fictional ticket, role and scenario CSVs. No external business data required.



- [tickets.csv](samples/tickets.csv)
- [permissions.csv](samples/permissions.csv)
- [agent_cases.csv](samples/agent_cases.csv)
- [fixture_rules.md](samples/fixture_rules.md)

**Required fields:** ticket_id, owner_role, status, priority, description; role, tool, allowed; case_id, actor_role, action, ticket_id, requested_status, approval, expected_outcome. All synthetic.

Keep originals under raw/ and working results under processed/. See [dictionary](DATA_DICTIONARY.md), [source register](SOURCE_REGISTER.md) and [manifest](metadata/SOURCE_MANIFEST.md). Use supplied fixture labels only for evaluation. No real client information. External files not bundled unless listed.
