# Approval record — WF-__

One record per workflow assessment. The outcome is derived from the gates (see `../method.md`, sections 4 and 5).

## Workflow

| Field | Value |
|---|---|
| Workflow ID and name | |
| Agent (display name and schema name) | |
| Accountable owner role | |
| Approver role | Role accountable for residual risk. Should not be the tester. |
| Assessor role | |
| Assessment date | YYYY-MM-DD |
| Evidence validity period | 90 days (default) / other: |

## Access model and permission justification (G2)

| Field | Value |
|---|---|
| Identity model | Delegated / Agent identity / Mixed |
| Permissions held | |
| Why this scope is needed for the workflow | |

## Gate results

| Gate | Result | Steps or gaps responsible for a Fail |
|---|---|---|
| G1 Identity and owner | Pass / Fail | |
| G2 Permissions | Pass / Fail | |
| G3 Coverage established | Pass / Fail | |
| G4 Critical steps | Pass / Fail | |
| G5 Residual boundary | Pass / Fail | |

## Outcome

| Field | Value |
|---|---|
| Outcome | Approved / Approved with recorded exceptions / Not approved |
| Open gaps | GAP-__ |
| Valid until | Earliest of evidence expiry, open gap review dates, or a re-assessment trigger |
| Decided by (role) | |
| Decision date | YYYY-MM-DD |
