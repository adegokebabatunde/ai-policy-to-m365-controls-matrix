# ai-policy-to-m365-controls-matrix

A public-safe mapping kit that turns an **AI Acceptable Use Policy (AUP)** into
**concrete Microsoft 365 technical controls** — with an explicit enforcement
mode and licensing dependency for every policy statement. It answers the
question that stalls most AI-governance programs: *"the policy says we must do
X — so what do we actually configure, and can we enforce it?"*

> **Status:** v1.1.0 · MIT licensed · Documentation + mapping templates only
> (no secrets, no client data).

## Problem statement

AI policy documents fail when they stop at intent. A sentence like *"staff must
not paste regulated data into AI tools"* is a goal, not a control. Without a
mapping from each policy statement to a specific Microsoft 365 capability — and
an honest label of whether that capability **fully enforces**, **partially
enforces**, or only **advises** — the policy is unauditable and unenforceable.
This repo provides the mapping model, a worked control matrix, and the
enforcement-mode vocabulary to make an AUP real.

AI agents add a further problem: a control can be correctly mapped and correctly
configured, yet still have no effect on agent traffic that never reaches it. The
`agent-coverage/` module applies the same honesty to each step of an agent
workflow.

## Audience

- M365 / security administrators implementing AI governance
- Compliance and risk practitioners translating policy into controls
- MSP and partner technical leads delivering Copilot data-governance work
- Architects who need a defensible policy-to-control traceability artifact
- AI platform owners and reviewers who approve agents for production

## What is included

| Path | What it is |
| --- | --- |
| `matrix/policy-to-control-matrix.csv` | The core mapping: policy statement → control → enforcement mode → licensing |
| `matrix/enforcement-modes.md` | Definitions for Full / Partial / Advisory and how to assign them |
| `matrix/control-catalog.md` | The Microsoft 365 control buckets referenced by the matrix |
| `matrix/policy-statement-library.md` | Reusable, public-safe AUP statements you can adopt or adapt |
| `docs/architecture.md` | How the mapping layers across policy, controls, and enforcement |
| `docs/examples.md` | Three worked policy statements mapped end to end |
| `docs/faq.md` | Common questions and pitfalls |
| `docs/methodology.md` | How to run a policy-to-control mapping workshop |
| `agent-coverage/README.md` | Agent Enforcement Coverage Assessment: purpose, when to use it, and how its artifacts link |
| `agent-coverage/method.md` | Workflow scoping, business-critical steps, seven assessment areas, five gates, approval outcome, field reference |
| `agent-coverage/status-vocabulary.md` | Coverage statuses and how they map to Full / Partial / Advisory |
| `agent-coverage/evidence-collection.md` | Assessor roles, log locations, test safety, troubleshooting, and evidence expiry |
| `agent-coverage/traffic-paths.md` | Agent traffic paths with Microsoft Learn links, last-validated dates, and validation depth |
| `agent-coverage/reference-queries.md` | Read-only KQL and Microsoft Graph query examples (not executed) |
| `agent-coverage/templates/` | Coverage register, transaction trace, residual gap log, approval record, and allowed values |
| `agent-coverage/examples/worked-example-fictional.md` | One fictional agent workflow assessed end to end, across two assessment passes |
| `release-notes-v1.0.0.md` | What shipped in the first release |
| `release-notes-v1.1.0.md` | What shipped in the agent coverage release |

## The mapping model

Every row in the matrix follows the same chain:

```
Policy statement → M365 control(s) → Enforcement mode → Licensing dependency → Residual gap
```

- **Policy statement** — a single, testable requirement from the AUP.
- **M365 control(s)** — the specific capability that implements it (Purview
  sensitivity labels, DLP, Endpoint DLP, Conditional Access, Defender for Cloud
  Apps, Teams admin policy, browser/MAM controls, etc.).
- **Enforcement mode** — `Full`, `Partial`, or `Advisory` (see
  `matrix/enforcement-modes.md`).
- **Licensing dependency** — what entitlement the control requires, so cost is
  visible up front.
- **Residual gap** — what the control does *not* cover, so risk is explicit.

For AI agents, `agent-coverage/` extends this chain to each **agent workflow
step**, adding the traffic path and a coverage status that records whether the
step's traffic actually reached the control. Residual gaps found at step level
are recorded in the same way and routed to the same risk-acceptance or roadmap
decision.

## Quick start

1. **Read** `matrix/enforcement-modes.md` so the Full/Partial/Advisory labels
   mean the same thing to everyone.
2. **Adopt or adapt** statements from `matrix/policy-statement-library.md` —
   keep each one single-purpose and testable.
3. **Open** `matrix/policy-to-control-matrix.csv` in Excel and map your own
   policy statements row by row.
4. **Mark honest enforcement modes.** Resist labeling something `Full` when it
   is really `Advisory` — the value of this artifact is its honesty.
5. **Record residual gaps** and route them to a risk-acceptance or roadmap
   decision.

Assessing AI agents? Continue with the quick start in `agent-coverage/README.md`.

## Repository structure

```
ai-policy-to-m365-controls-matrix/
├── README.md
├── LICENSE
├── CHANGELOG.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── .gitignore
├── release-notes-v1.0.0.md
├── release-notes-v1.1.0.md
├── matrix/
│   ├── policy-to-control-matrix.csv
│   ├── enforcement-modes.md
│   ├── control-catalog.md
│   └── policy-statement-library.md
├── docs/
│   ├── architecture.md
│   ├── examples.md
│   ├── faq.md
│   └── methodology.md
├── agent-coverage/
│   ├── README.md
│   ├── method.md
│   ├── status-vocabulary.md
│   ├── evidence-collection.md
│   ├── traffic-paths.md
│   ├── reference-queries.md
│   ├── templates/
│   │   ├── coverage-register.csv
│   │   ├── transaction-trace.md
│   │   ├── residual-gap-log.csv
│   │   ├── approval-record.md
│   │   └── allowed-values.csv
│   └── examples/
│       └── worked-example-fictional.md
└── .github/
    ├── ISSUE_TEMPLATE/
    │   ├── bug_report.md
    │   └── feature_request.md
    ├── PULL_REQUEST_TEMPLATE.md
    └── workflows/
        ├── link-check.yml
        └── link-check-config.json
```

## Limitations and assumptions

- This is a **mapping framework**, not a deployment script. You configure the
  controls in your own tenant after reviewing each one.
- Control availability and exact behavior vary by license and region — always
  confirm against current Microsoft Learn documentation.
- Enforcement modes are a planning aid, not a compliance certification. Validate
  every `Full` claim by testing in a pilot tenant.
- Several agent network capabilities referenced by `agent-coverage/` are in
  preview and may change. Each referenced limitation carries a last-validated
  date and validation depth; recheck it before relying on it.
- An agent coverage status records what was observed in a test. It is not a
  compliance determination and does not certify an agent as secure.
- `agent-coverage/` links to Microsoft's documented limitations rather than
  reproducing them.

## Roadmap / future enhancements

- A companion DLP policy starter mapped from the `Full`-enforcement rows
- Conditional Access design snippets for the identity-related statements
- A scoring rubric to report overall AUP enforceability as a percentage
- Agent coverage: validated log queries, including the policy-decision field,
  once tested against a live tenant
- Agent coverage: an ownership RACI for agent approval, exceptions, and residual
  risk

## Contribution relevance

This repository is a reusable, public artifact in the **Security** and
**Microsoft 365 Apps & Services** categories. It converts real AI-governance
delivery experience into a community asset that helps practitioners move from
unenforceable policy prose to auditable Microsoft 365 controls.
