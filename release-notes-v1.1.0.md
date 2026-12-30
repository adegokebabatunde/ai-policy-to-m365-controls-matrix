# Release notes — v1.1.0

**Release type:** Minor (additive). One existing file changed: `matrix/enforcement-modes.md` gains a short pointer section; its definitions are unchanged. Matrices built on v1.0.0 remain valid.

## What shipped

A new module, `agent-coverage/`, the **Agent Enforcement Coverage Assessment**.

v1.0.0 answers *"which control implements this policy statement, and how strongly?"* v1.1.0 adds the question that matters once AI agents act on that policy: *"did this agent's traffic actually reach the control?"*

| Artifact | Purpose |
|---|---|
| `method.md` | Scoping rule, business-critical steps, seven areas, five gates, rule-derived approval outcome, field reference |
| `status-vocabulary.md` | Six coverage statuses and their mapping to Full / Partial / Advisory |
| `evidence-collection.md` | Assessor roles, log locations, correlation, test safety, troubleshooting, evidence expiry |
| `traffic-paths.md` | Five traffic paths, linked to Microsoft Learn, with last-validated dates and validation depth |
| `reference-queries.md` | Read-only KQL and Microsoft Graph examples (not executed) |
| `templates/` | Coverage register, transaction trace, residual gap log, approval record, allowed values |
| `examples/worked-example-fictional.md` | One fictional agent, five steps, a failed first pass and an approved second pass |

## Why

Enabling an agent network control does not establish that every request in an agent workflow is inspected. Traffic must be forwarded to the enforcement point, use a supported protocol, and match a linked policy. A single workflow can contain enforced, uninspected, and invisible steps at the same time.

## How it relates to v1.0.0

- **Enforcement modes:** `matrix/enforcement-modes.md` remains canonical. Two module-specific values, `None` and `Not assignable`, are used only in `agent-coverage/`.
- **Residual gap:** the residual gap log is the step-level extension of the matrix's *Residual gap* column, routed to the same risk-acceptance or roadmap decision.
- **Traceability:** each coverage register row can reference a `policy_statement_id` from `matrix/policy-to-control-matrix.csv`.

## Alignment with the source article

This module grew out of the article *Securing AI Agents Beyond Identity: What Microsoft Entra's Network Controls Actually Cover*. Where the module is more precise, the module takes precedence:

- **TLS inspection depends on the path.** It is required for MCP traffic from devices. For Copilot Studio agents with the integration enabled, MCP traffic is logged without TLS inspection; logging alone does not establish enforcement.
- **MCP firewall prerequisites.** On devices, it also requires the GSA client on an Entra-joined or hybrid-joined device, and policy linking through a security profile and Conditional Access.
- **Dropbox scenario.** Microsoft's scenario uses an in-house agent run from a local app (device path), not a Copilot Studio agent. Microsoft's wording is that the agent can read the folder but cannot delete anything.
- **Licensing.** Microsoft's guidance states agent network controls require Microsoft Entra Internet Access (included in Microsoft Entra Suite or licensed separately) with appropriate Microsoft Agent 365 licensing.

## Related Microsoft guidance

The test-based validation builds on Microsoft's Zero Trust Workshop guidance, which asks for approved and prohibited tests with log correlation for individual features:

- [Enable Global Secure Access for Copilot Studio agents (AI_022)](https://microsoft.github.io/zerotrustassessment/docs/workshop-guidance/AI/AI_022)
- [Activate baseline security policies for Copilot Studio agent traffic (AI_027)](https://microsoft.github.io/zerotrustassessment/docs/workshop-guidance/AI/AI_027)
- [Restrict remote MCP servers and tools with Global Secure Access MCP firewall (AI_191)](https://microsoft.github.io/zerotrustassessment/docs/workshop-guidance/AI/AI_191)

This module adds the **workflow-level** view: coverage per step across several traffic paths, with every uncovered step owned, decided, and reflected in a rule-derived approval outcome.

## Known limitations

- Several referenced capabilities, including the MCP firewall, MCP logging, and AI agent discovery, are in preview.
- Copilot Studio's individual documented exclusions are `Not validated` in `traffic-paths.md`. Confirm them before use.
- Reference queries have not been executed against a live tenant. The policy-decision column is not assumed.
- Licensing is recorded as a dependency only.
- Coverage status and approval outcome are not compliance determinations.
