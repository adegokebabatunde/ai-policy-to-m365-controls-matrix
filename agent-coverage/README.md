# Agent Enforcement Coverage Assessment

Part of [ai-policy-to-m365-controls-matrix](../README.md) · v1.1.0

## The question this module answers

The policy-to-control matrix tells you which Microsoft 365 control implements a policy statement and how strongly it enforces. For AI agents, a second question decides whether that answer holds:

> **Did this agent's traffic actually reach the control — and what happens to the traffic that did not?**

An agent can have a valid identity, approved tools, and a correctly configured network policy, and still complete a step that no control inspected. This module records, for each step of an agent workflow, what is enforced, how that was proven, and what remains outside coverage.

## When to use it

- Before approving an agent workflow for production.
- After enabling agent traffic forwarding, to establish what forwarding actually covers.
- When an agent adds a connector, knowledge source, MCP server, or tool.
- When a referenced capability moves from preview to general availability, or its documented limitations change.

## When not to use it

- To configure controls. This is an assessment method, not a runbook.
- To decide licensing. Licensing is recorded as a dependency only.
- To certify an agent as secure or compliant.

## How the artifacts link

```
Policy statement (matrix)                     optional policy_statement_id
        │
        ▼
Coverage register ── one row per workflow step
        │                     │
        ▼                     ▼
Transaction trace        Residual gap log ── risk-acceptance or roadmap decision
(evidence for            (every step that is not
 Enforced tested)         Enforced tested or Out of scope)
        │                     │
        └──────────┬──────────┘
                   ▼
           Approval record ── five gates → outcome
```

## Quick start

1. Read `status-vocabulary.md`. The coverage statuses sit alongside, not instead of, Full / Partial / Advisory.
2. Read `evidence-collection.md`: roles, where the logs are, and **test safety**.
3. Pick **one** agent workflow. Break it into steps and mark business-critical steps using `method.md`, section 1.
4. Identify each step's traffic path using `traffic-paths.md`, and confirm the referenced limitations are still current.
5. Fill in `templates/coverage-register.csv`. Every step starts as `Unknown`. Allowed values are in `templates/allowed-values.csv`.
6. Run an **approved** and a **prohibited** test for each step you intend to claim as enforced. Record each in a copy of `templates/transaction-trace.md`.
7. Record every step that is not enforced in `templates/residual-gap-log.csv`, with an owner, a decision and a review date.
8. Apply the five gates and derive the outcome in `templates/approval-record.md` (`method.md`, sections 4 and 5).

See `examples/worked-example-fictional.md` for one workflow assessed end to end, including a failed first pass and an approved second pass.

## Files

| File | Purpose |
|---|---|
| `method.md` | Scoping rule, business-critical steps, seven areas, five gates, approval outcome, field reference |
| `status-vocabulary.md` | Coverage statuses and enforcement-mode mapping |
| `evidence-collection.md` | Assessor roles, log locations, correlation, test safety, troubleshooting, evidence expiry |
| `traffic-paths.md` | Traffic path reference with Microsoft Learn links, last-validated dates and validation depth |
| `reference-queries.md` | Read-only KQL and Microsoft Graph examples (not executed) |
| `templates/coverage-register.csv` | Coverage register template |
| `templates/transaction-trace.md` | Transaction trace worksheet |
| `templates/residual-gap-log.csv` | Residual gap log template |
| `templates/approval-record.md` | Gate results and approval outcome |
| `templates/allowed-values.csv` | Allowed values for every enumerated field |
| `examples/worked-example-fictional.md` | Fictional worked example |

## Limitations

- Several referenced capabilities are in preview. Their behavior and limitations may change.
- Microsoft's documented limitations are linked, not reproduced. Each entry shows a last-validated date and how deeply it was validated.
- Evidence expires after 90 days by default, or sooner when the agent, its tools, or the policies change.
- The reference queries have not been executed against a live tenant.
- A coverage status records what was observed in a test at a point in time. It is not a compliance determination.
- Network enforcement complements application permissions and tool-level authorization. It does not replace them.

## Related guidance

Microsoft's Zero Trust Workshop guidance validates individual features with approved and prohibited tests and log correlation. This module applies the same discipline across a whole workflow. See `traffic-paths.md` for links.
