# Business context

## Business problem
Staff want an assistant to review service requests and propose changes, but an AI-generated tool call must never bypass role permissions or human approval.

**Scenario:** A simulated internal IT service desk. **Decision owner:** IT service operations lead. Fictional professional assignment, not a live commission.

## Decision
Can the service desk pilot a bounded agent without granting it unrestricted write access?

## Scope
One local SQLite service desk; read_ticket, list_tickets and propose_update tools; only an authorised approver can commit a status transition through a separate gate. No external integrations, shell execution, real credentials or internet-facing deployment.

## Current and future state
Current manual or inconsistent processes are a fictional baseline to investigate, not a claim of real company performance. The target is a reproducible bounded workflow with auditable source inputs, controls, measured results and a recommendation the decision owner can inspect. No live client access or real deployment. Record assumptions, stakeholder needs, data rights and limitations; do not overclaim business impact.
