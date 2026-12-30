# Transaction trace — TR-__

Copy this file once per test. One trace records one test.
A step needs at least one valid **Approved** and one valid **Prohibited** trace to reach `Enforced tested`.
Before testing, read `../evidence-collection.md`, sections 3 and 4.

## Header

| Field | Value |
|---|---|
| Trace ID | TR-__ |
| Step ID | WF-__-S__ |
| Test type | Approved / Prohibited |
| Tester role | |
| Test window (UTC) | YYYY-MM-DD HH:MM to HH:MM |
| Environment | Non-production Power Platform environment (required) |
| Traffic path | TP-__ |
| Evidence valid until | Test date + validity period |

## Safety check

| Field | Value |
|---|---|
| Policy changed for this test? | No / Yes (describe) |
| If yes: change owner, approval, and rollback owner | |
| Test destination and data are approved and non-sensitive? | Yes / No (do not proceed if No) |

## 1. Identity

| Field | Value |
|---|---|
| Agent (display name and schema name) | |
| Identity model | Delegated / Agent identity / Mixed |
| Accountable owner role | |

## 2. Tool invoked

| Field | Value |
|---|---|
| Tool or connector | |
| MCP primitive | Tool / Resource / Prompt / N/A |

## 3. Destination and operation

| Field | Value |
|---|---|
| Destination | |
| Operation attempted | Read / Write / Delete / Invoke |
| Response received by the agent | For example 200, 403, 502 |

## 4. Acquisition

| Field | Value |
|---|---|
| Did the request appear in Global Secure Access logs? | Yes / No |
| How checked | Log source, filter (agent schema name, destination, window), query reference if used |
| Connection or transaction ID | |

If **No**, after the propagation window and the troubleshooting checks: the step is `Not acquired`. Record a residual gap.

## 5. Policy decision

| Field | Value |
|---|---|
| Expected result | Allowed / Blocked |
| Actual result | Allowed / Blocked / Error |
| Logged action | Value shown in the log |
| Policy shown in the log | Name and field as shown, or "none shown" |
| Expected and actual match? | Yes / No |

## 6. Evidence retained

| Field | Value |
|---|---|
| Fields correlated | For example agent, destination, action, policy, time |
| Evidence location | Where exports or screenshots are stored. Never store secrets or customer data in a public repository. |

## 7. Outside coverage — mandatory

Record anything in this transaction that was **not** observed or not covered, such as a sub-request that did not appear in the logs or a knowledge-source call.

Write **"None observed"** only if you checked, and state how you checked. If something was not checked, say so; do not write "None observed".

## Result

| Field | Value |
|---|---|
| Result | Pass / Fail / Inconclusive |
| Rationale | |
| Gap raised | GAP-__ / None |
