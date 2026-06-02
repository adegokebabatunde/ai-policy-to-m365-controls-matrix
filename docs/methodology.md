# Methodology — running a policy-to-control mapping workshop

A repeatable, half-day workshop to produce a completed matrix.

## Before the workshop

- Collect the current AI Acceptable Use Policy (or draft).
- Confirm the tenant's licensing so enforcement options are realistic.
- Invite: a policy/compliance owner, a security engineer, an M365 admin, and a
  business stakeholder.

## Step 1 — Atomize the policy (45 min)

Break the policy into single-purpose, testable statements. Park anything vague
for rewording — you cannot map a statement you cannot test.

## Step 2 — Map controls (90 min)

For each statement, identify the Microsoft 365 control(s) that implement it from
the control catalog. Most statements need two or three controls together.

## Step 3 — Assign enforcement modes (45 min)

Apply Full / Partial / Advisory honestly. For every Partial, name the bypass and
record it in the residual-gap column.

## Step 4 — Surface licensing and gaps (30 min)

Flag controls the tenant is not licensed for. Collect residual gaps into a short
list of risk decisions.

## Step 5 — Route decisions (30 min)

For each gap: accept the risk, remediate now, or add to the roadmap. Log the
outcome in your governance decision register.

## Output

A completed `policy-to-control-matrix.csv`, a short residual-gap list with
decisions, and a prioritized list of controls to configure.
