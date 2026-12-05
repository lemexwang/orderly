# Orderly — Architecture (public overview)

A high-level view of how Orderly is put together. Internal deployment details are intentionally omitted.

## Components

- **Backend** — Python service: REST APIs for the apps, an MCP server surface for AI agents, PostgreSQL for data.
- **Desktop web app** — the project workspace (work orders, calendar, inspections, PPM, assets, contractor KPIs) and, for operator accounts only, a separate operator console.
- **Mobile web app** — field workflows: reporting with voice and photos, check-ins, on-site handling.
- **Agent layer** — MCP tools grouped by audience: customer-side tools (intake and project operations) and operator-side tools (provisioning and governance). A decision model assists intake triage (classification, urgency, multi-fault splitting) in shadow mode before it may act.

## The permission model (three walls)

1. **Tool surface**: the customer-side MCP exposes only customer workflows. Operator capabilities are never packaged into customer tools or customer Skills.
2. **Server-side enforcement**: operator APIs reject non-operator accounts regardless of what the client asks for.
3. **Runtime accounts**: every agent session runs under a named runtime account with the same permissions as that account's web login — scoped, auditable, revocable. Customer work never runs under an operator account.

## Change discipline

- Two-stage confirmation for agent-initiated writes: prepare/preview → human approval → commit, with an audit record at each step.
- Intake never auto-merges duplicates: the reporter (or the agent, with the reporter) explicitly chooses "new" vs "add to existing".
- Plans confirmed with a customer are frozen for their contract period; corrections go through correction records, never silent edits.
