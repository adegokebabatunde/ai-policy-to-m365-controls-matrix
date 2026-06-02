# Architecture

How the mapping kit layers policy, controls, and enforcement evidence.

## Layers

```mermaid
flowchart TD
    A[AI Acceptable Use Policy<br/>statements] --> B[Policy-to-Control Matrix<br/>(this repo)]
    B --> C{Enforcement mode}
    C -->|Full| D[Preventive M365 controls<br/>DLP block / CA grant]
    C -->|Partial| E[Mitigating controls<br/>+ documented residual gap]
    C -->|Advisory| F[Detective / awareness<br/>policy tips, training, audit]
    D --> G[Audit + evidence]
    E --> G
    F --> G
    E --> H[Risk decision<br/>accept / remediate / roadmap]
```

## Design principles

1. **Every statement maps to something.** If a policy line cannot be mapped, it
   is either unenforceable (make it advisory and train) or the policy needs to
   change.
2. **Honesty over green.** Partial and Advisory are first-class outcomes, not
   failures — they make residual risk visible.
3. **Licensing is part of the design.** A control you are not licensed for is
   not a control; the matrix surfaces that early.
4. **Gaps route to decisions.** Residual gaps are not dead ends — they feed a
   risk-acceptance or roadmap record.

## Where this connects

- **Sensitivity labels** (companion repo `microsoft-purview-sensitivity-label-
  starter`) provide the classification the DLP and access rows depend on.
- **DLP policy** is the natural downstream artifact for the `Full` rows.
- **Governance decision register** (companion repo) is where residual-gap risk
  decisions get logged.
