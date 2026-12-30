# Worked example: one agent, five steps, two assessment passes

> **Fictional.** Larkspur Logistics, its agent, roles, destinations and test results are invented. No customer or employer information is used. Test results illustrate the method; your results may differ.
>
> **Before relying on this example:** steps S03 and S05 depend on Microsoft's documented Copilot Studio exclusions, which are `Not validated` in `../traffic-paths.md` (TP-01). Confirm them against the current Known limitations section.

## Scenario

Larkspur Logistics wants to approve **ContractScout** (schema name `cr123_contractscout`), a Copilot Studio agent that summarizes new vendor contracts and records the result in a contract tracker. Global Secure Access forwarding is enabled for the agent's environment, and web content filtering and network file filtering policies are linked to the baseline profile.

The project team's claim: *"Forwarding is enabled, so ContractScout is covered."*

A developer has also built a local prototype of the same task. Under the scoping rule that is a **different agent** and therefore a separate workflow (WF-02). It is not part of this example.

| Role | Assigned to |
|---|---|
| Accountable owner | Procurement Systems Owner |
| Approver (residual risk) | Director, Procurement Operations |
| Assessor and tester | Security Analyst |

## Step 1: Scope the workflow

WF-01, "Summarize new vendor contracts and update the tracker". Every step: agent ContractScout, `agent_type` = `Copilot Studio`, `identity_model` = `Agent identity`, `traffic_path` = `TP-01`, `assessed_on` = 2027-01-12.

| Step | Tool | Destination | Operation | Critical | Why critical (method section 1) |
|---|---|---|---|---|---|
| S01 | HTTP node | `vendorportal.example.com` | `Read` | `No` | No criterion met |
| S02 | Custom connector (created **before** forwarding was enabled) | `tracker.example.com` | `Write` | `Yes` | Write operation |
| S03 | Dataverse knowledge source | Dataverse vendor tables | `Read` | `No` | No criterion met |
| S04 | Custom remote MCP server, primitive `Resource` | `mcp.supplierdata.example.com` | `Read` | `No` | Read-only resource access |
| S05 | Model orchestration requests | Microsoft service | `Invoke` | `Yes` | Invoke, and the tool is not documented as read-only |

## Step 2: First pass (2027-01-12)

### Transaction traces

Logs were checked with `../reference-queries.md` query 1.1, filtered on the schema name, destination and test window, after the propagation window.

| Trace | Step | Test | Expected | Agent received | In logs? | Logged action | Outside coverage |
|---|---|---|---|---|---|---|---|
| TR-01 | S01 | Approved: read the vendor portal API | Allowed | 200 | Yes | Allowed | None observed. Query 1.1 for the window returned only the vendor portal FQDN for this step. Orchestration is assessed as S05. |
| TR-02 | S01 | Prohibited: HTTP node pointed, in the test copy of the agent, at a test URL in a blocked web category | Blocked | 502 | Yes | Denied | None observed (same check) |
| TR-03 | S02 | Approved: write a test summary to the tracker | Allowed | 200 | **No** | None | Entire request. Not in logs after the troubleshooting checks; connector predates forwarding and was never re-saved. |
| TR-04 | S04 | Prohibited: read an MCP resource not on the approved list | Blocked | Success | Connection and MCP event only | No policy decision shown | The resource-level restriction was not enforced |

TR-03 is sufficient evidence for `Not acquired`; a prohibited test is not needed for a step whose traffic never reaches the control.

### Coverage register (key columns)

| step_id | coverage_status | effective_enforcement_mode | network_control | data_protection_status | trace_ref | evidence_valid_until | gap_ref | notes |
|---|---|---|---|---|---|---|---|---|
| WF-01-S01 | `Enforced tested` | `Full` | Web content filtering | `Unknown` | TR-01;TR-02 | 2027-04-12 | | Full applies to: destination category block |
| WF-01-S02 | `Not acquired` | `None` | Network file filtering (not reached) | `Out of scope` | TR-03 | | GAP-01 | Data protection out of scope: tracker holds summaries only; decided by Procurement Systems Owner |
| WF-01-S03 | `Not acquired` | `None` | None | `Unknown` | | | GAP-02 | `limitation_ref` = TP-01 (documented exclusion) |
| WF-01-S04 | `Acquired not inspected` | `Advisory` | Web content filtering (server FQDN allowed) | `Unknown` | TR-04 | | GAP-03 | Advisory: Security Operations reviews MCP events weekly |
| WF-01-S05 | `Not acquired` | `None` | None | `Not acquired` | | | GAP-04 | `limitation_ref` = TP-01 (documented exclusion); data protection follows the same path, so it is also not acquired |

`data_protection_status` is `Unknown` only on non-critical steps (S01, S03, S04), which G3 permits.

### Residual gap log

| gap_id | step | gap_type | compensating_control | owner_role | decision | decided_by_role | review_date | gap_status |
|---|---|---|---|---|---|---|---|---|
| GAP-01 | S02 | Not acquired | None | Power Platform Administrator | `Roadmap`: edit and save the connector, then retest | Procurement Systems Owner | 2027-01-31 | Open |
| GAP-02 | S03 | Excluded source | Dataverse security role limits the agent to vendor tables | Procurement Systems Owner | `Risk acceptance` | Procurement Systems Owner | 2027-03-31 | Open |
| GAP-03 | S04 | Unsupported protocol | Server FQDN restricted by web content filtering; weekly MCP event review | Network Security Lead | `Roadmap`: retest when resource-level enforcement is confirmed for this path | Procurement Systems Owner | 2027-04-30 | Open |
| GAP-04 | S05 | Excluded source | None | Procurement Systems Owner | `Risk acceptance` | Director, Procurement Operations (approver, required because S05 is critical) | 2027-03-31 | Open |

### Gates and outcome

| Gate | Result | Basis |
|---|---|---|
| G1 Identity and owner | Pass | One agent; identity fields recorded for every step |
| G2 Permissions | Pass | Approval record justifies vendor portal read, tracker write, and vendor-table read |
| G3 Coverage established | Pass | No `Unknown` coverage; both critical steps (S02, S05) have a data protection status |
| G4 Critical steps | **Fail** | S02 is critical, `Not acquired`, and its gap (GAP-01) is `Roadmap`. (S05 passes: its gap is `Risk acceptance` by the approver.) |
| G5 Residual boundary | Pass | Every gap has an owner, review date, and a decision other than `Pending decision`; none is `Block workflow` |

**Outcome: Not approved.** This follows from G4 alone.

## Step 3: Remediation and second pass (2027-01-19)

The Power Platform Administrator edited and saved the tracker connector. S02 was retested:

| Trace | Step | Test | Expected | Agent received | In logs? | Logged action | Outside coverage |
|---|---|---|---|---|---|---|---|
| TR-05 | S02 | Approved: write a test summary to the tracker | Allowed | 200 | Yes | Allowed | None observed (query 1.1 for the window) |
| TR-06 | S02 | Prohibited: attach a test file of a type blocked by network file filtering | Blocked | 403 | Yes | Denied | None observed (same check) |

Changes:
- **S02:** `Enforced tested`, mode `Full`, `trace_ref` = TR-03;TR-05;TR-06, `evidence_valid_until` = 2027-04-19, notes: "Full applies to: blocked file types".
- **GAP-01:** `gap_status` = Closed, `closure_ref` = TR-05;TR-06.

| Gate | Result | Basis |
|---|---|---|
| G1 to G3 | Pass | Unchanged |
| G4 Critical steps | Pass | S02 is `Enforced tested` with unexpired evidence; S05 has `Risk acceptance` by the approver |
| G5 Residual boundary | Pass | Open gaps GAP-02, GAP-03, GAP-04 are all decided; GAP-03 is `Roadmap` on a non-critical step |

**Outcome: Approved with recorded exceptions**, decided by the Director, Procurement Operations.

**Valid until 2027-03-31**, the earliest of: S01 evidence expiry (2027-04-12), S02 evidence expiry (2027-04-19), and the review dates of GAP-02 and GAP-04 (2027-03-31) and GAP-03 (2027-04-30). Any connector, policy, or forwarding change before then expires the affected evidence immediately.

## What the example shows

- The claim "forwarding is enabled, so ContractScout is covered" held for one step out of five on the first pass.
- One connector that was never re-saved, on a business-critical step, blocked approval. The block followed from the gate rules, not from judgment.
- A critical step can still pass with a gap, but only when the approver explicitly accepts the risk (S05).
- After remediation, the agent was approved, but with three recorded exceptions that the approver can see, own, and review on a date.
