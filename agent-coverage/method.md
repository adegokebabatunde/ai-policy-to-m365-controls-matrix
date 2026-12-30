# Method

Five stages: scope one workflow, assess seven areas, collect evidence, apply five gates, derive the approval outcome.

## 1. Scope one workflow

A **workflow** is one business task performed by **one agent**. If two agents perform the same task (for example, a production Copilot Studio agent and a developer's local prototype), they are two workflows and are assessed separately.

A **workflow step** is each distinct outbound interaction in that workflow. Create one step for each unique combination of:

| Dimension | Examples |
|---|---|
| Tool or connector | Supported connector, custom connector, HTTP node, MCP server, knowledge source, custom tool, model orchestration |
| Destination | Domain or service |
| Operation type | `Read`, `Write`, `Delete`, `Invoke` |
| Traffic path | `TP-01` to `TP-05` (see `traffic-paths.md`) |

If any one dimension changes, it is a new step. Include every interaction the agent **can** perform, not only the ones it usually performs: list each tool's configured actions, not only those seen in testing.

### Business-critical steps

Set `business_critical` = `Yes` if **any** of the following applies:
- `operation_type` is `Write` or `Delete`;
- `operation_type` is `Invoke` and the tool is not documented as read-only;
- the step sends organizational data to a destination outside the system it came from;
- the accountable owner designates it as critical.

Otherwise set `No`. Business-critical steps carry stricter gate rules (section 4).

## 2. Assess seven areas

Each area maps to fields in the coverage register.

| Area | Question | Register fields | Evidence |
|---|---|---|---|
| Agent identity | Who or what is acting, who owns it, with what permissions? | `agent_name`, `agent_type`, `identity_model`, `accountable_owner_role` | Agent inventory and identity configuration |
| Tool authorization | Which tools and capabilities is the agent approved to use? | `tool_or_connector`, `mcp_primitive`, `operation_type` | Tool configuration and access policies |
| Traffic acquisition | Does this step's traffic reach the enforcement point? | `traffic_path`, `transport` | Forwarding configuration; traffic logs |
| Inspection | Is this protocol and request type supported? | `tls_inspection_required`, `limitation_ref` | TLS inspection settings; `traffic-paths.md` |
| Enforcement | Can this destination and operation be allowed or blocked? | `network_control`, `coverage_status`, `effective_enforcement_mode` | Policies and transaction traces |
| Data protection | Is this transfer subject to Purview controls? | `data_protection_control`, `data_protection_status` | DLP configuration, labels, activity evidence |
| Investigation | Can the activity and the policy decision be reconstructed? | `trace_ref`, `evidence_valid_until` | Logs, retention, ownership records |

**Data protection is assessed separately from network enforcement.** `data_protection_status` uses the same values as `coverage_status`. It must not be `Unknown` for business-critical steps. If data protection is deliberately excluded for a step, set `Out of scope` and record the rationale and the deciding role in `notes`.

## 3. Collect evidence

Follow `evidence-collection.md`: prerequisites and roles, where the logs are, how to correlate a test with a log entry, test safety, troubleshooting, and evidence expiry. Record each test in a copy of `templates/transaction-trace.md`.

## 4. Apply five gates

Each gate is **Pass** or **Fail**. Apply all five and record the results in `templates/approval-record.md`.

| Gate | Pass criterion |
|---|---|
| **G1 Identity and owner** | The workflow contains one agent. `agent_type`, `identity_model` and `accountable_owner_role` are recorded for every step, with no `Unknown` values. |
| **G2 Permissions** | The approval record states the agent's access model and justifies its permission scope against the workflow's purpose. |
| **G3 Coverage established** | No step has `coverage_status` = `Unknown`. No business-critical step has `data_protection_status` = `Unknown`. |
| **G4 Critical steps** | Every business-critical step is **either** `Enforced tested` with evidence that has not expired **or** covered by an open gap whose `decision` is `Risk acceptance`, recorded by the approver role. A `Roadmap` or `Pending decision` gap on a business-critical step fails G4. |
| **G5 Residual boundary** | Every step requiring a gap (see `status-vocabulary.md`, rules 4 and 5) has one. Every open gap has an `owner_role`, a `review_date`, and a `decision` other than `Pending decision`. No open gap has the decision `Block workflow`. |

## 5. Derive the approval outcome

The outcome follows from the gates alone. Do not override it by judgment; change the evidence or the decisions instead.

| Outcome | Rule |
|---|---|
| **Not approved** | Any gate fails |
| **Approved** | All gates pass, and there are no open gaps |
| **Approved with recorded exceptions** | All gates pass, and at least one gap is open (`Risk acceptance` on any step, or `Roadmap` on a non-critical step) |

**Who decides:** the `approver_role` in the approval record, the role accountable for the workflow's residual risk. The approver should not be the person who ran the tests.

**How long it lasts:** an outcome is valid until the **earliest** of: any step's `evidence_valid_until`, any open gap's `review_date`, or a re-assessment trigger (see `evidence-collection.md`, section 6). After that, re-assess.

## 6. Field reference

Allowed values for every enumerated field are listed in [`templates/allowed-values.csv`](templates/allowed-values.csv).

### Coverage register (`templates/coverage-register.csv`)

| Field | Required | Definition |
|---|---|---|
| `workflow_id` | Yes | Unique workflow identifier, for example `WF-01` |
| `workflow_name` | Yes | Business task description |
| `step_id` | Yes | Workflow ID plus step number, for example `WF-01-S01` |
| `agent_name` | Yes | Agent name. For Copilot Studio, also record the agent's schema name in `notes`; logs record the schema name. |
| `agent_type` | Yes | Agent platform |
| `identity_model` | Yes | Whose access the step uses |
| `accountable_owner_role` | Yes | Role accountable for the agent. Use roles, not names. |
| `tool_or_connector` | Yes | Connector, HTTP node, MCP server, knowledge source, custom tool, or model orchestration |
| `mcp_primitive` | Yes | MCP primitive invoked, or `N/A` |
| `destination` | Yes | Domain or service |
| `operation_type` | Yes | What the request does |
| `business_critical` | Yes | See section 1 |
| `traffic_path` | Yes | `TP-01` to `TP-05`, or `Unknown` |
| `transport` | Yes | Transport used |
| `tls_inspection_required` | Yes | Whether inspection on this path depends on TLS inspection |
| `network_control` | Yes | Network policy acting on this step, or `None` |
| `limitation_ref` | If applicable | `TP-xx` entry with a documented limitation affecting this step |
| `coverage_status` | Yes | See `status-vocabulary.md`. Default `Unknown`. |
| `effective_enforcement_mode` | Yes | See `status-vocabulary.md` |
| `data_protection_control` | Yes | Purview control acting on this step, or `None` |
| `data_protection_status` | Yes | Same values as `coverage_status` |
| `trace_ref` | For `Enforced tested` | Linked traces, separated by `;` |
| `evidence_valid_until` | For `Enforced tested` | Earliest expiry date of the linked traces |
| `gap_ref` | When a gap is required | Linked gap IDs, separated by `;` |
| `policy_statement_id` | No | Link to `../matrix/policy-to-control-matrix.csv` |
| `assessed_on` | Yes | `YYYY-MM-DD` |
| `notes` | Conditional | Tested restriction for `Full`; log review role for `Advisory`; rationale for `Out of scope` |

### Residual gap log (`templates/residual-gap-log.csv`)

This log is the step-level extension of the matrix's **Residual gap** column. Gaps are routed to the same risk-acceptance or roadmap decision used in the main matrix.

| Field | Required | Definition |
|---|---|---|
| `gap_id` | Yes | For example `GAP-01` |
| `step_id` | Yes | Step this gap relates to |
| `gap_type` | Yes | Nature of the gap |
| `description` | Yes | What is not covered |
| `risk_statement` | Yes | Consequence if the gap is exploited or misused |
| `compensating_control` | Yes | Other controls that reduce the risk, or `None` |
| `owner_role` | Yes | Role accountable for the residual risk |
| `decision` | Yes | `Risk acceptance`, `Roadmap`, `Block workflow`, or `Pending decision` |
| `decided_by_role` | Yes | Role that made the decision. For `Risk acceptance` on a business-critical step, this must be the approver role. |
| `decision_ref` | No | Reference to a governance decision record |
| `review_date` | Yes | `YYYY-MM-DD` |
| `gap_status` | Yes | `Open` or `Closed` |
| `closure_ref` | When `Closed` | Trace or evidence that closed the gap |
