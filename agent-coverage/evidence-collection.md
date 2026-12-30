# Evidence collection and test safety

How to produce the evidence the method depends on. Portal paths, roles and log fields reflect Microsoft documentation as of the date in `traffic-paths.md`; confirm them before use.

## 1. Prerequisites for the assessor

| Need | Detail |
|---|---|
| Read traffic logs | **Global Secure Access Log Reader** is the least-privileged role for traffic logs. Do not use an administrator role to read logs. |
| Configure test policies | **Global Secure Access Administrator**, held by the person or team that owns the change, not by the assessor |
| Check Copilot Studio forwarding | **Power Platform Administrator** (read the configuration; do not change it during an assessment) |
| Query logs with KQL (optional) | Traffic logs exported to a Log Analytics workspace through diagnostic settings, and read access to that workspace |
| Query logs through Microsoft Graph (optional) | `NetworkAccess-Reports.Read.All`. The traffic log API is in **beta** and not supported for production applications. |
| Test environment | A non-production Power Platform environment, an approved test destination, and a rollback owner (section 4) |

Links:
- [How to use the Global Secure Access traffic logs](https://learn.microsoft.com/entra/global-secure-access/how-to-view-traffic-logs)
- [View MCP traffic logs in Global Secure Access (preview)](https://learn.microsoft.com/entra/global-secure-access/how-to-view-model-context-protocol-logging)

## 2. Where the evidence is

| Evidence | Location |
|---|---|
| Network transactions and policy actions | Microsoft Entra admin center > **Global Secure Access** > **Monitor** > **Traffic logs** |
| MCP sessions and operations | Global Secure Access **Generative AI Insights** (MCP logging, preview) |
| Policy and forwarding changes | Microsoft Entra audit logs (Global Secure Access categories) |
| Copilot Studio forwarding status | Power Platform admin center > **Security** > **Identity & access** > **Global Secure Access for Agents** |
| Exported logs | Log Analytics table `NetworkAccessTraffic` (see `reference-queries.md`) |

Links:
- [Global Secure Access logs and monitoring](https://learn.microsoft.com/entra/global-secure-access/concept-global-secure-access-logs-monitoring)
- [NetworkAccessTraffic table reference](https://learn.microsoft.com/azure/azure-monitor/reference/tables/networkaccesstraffic)

## 3. Correlating a test with a log entry

For each test, record these values in the transaction trace:

| Value | Where to find it |
|---|---|
| Test window | Start and end time of the test, in UTC |
| Agent | For Copilot Studio agents, logs record the agent's **schema name**, not its display name. Look it up before testing. |
| Agent platform | `AgentPlatform` in `NetworkAccessTraffic` (for example `MicrosoftCopilotStudio`, `Local`) |
| Destination | Destination FQDN |
| Action | `Allowed`, `Denied`, or other value shown in the log |
| Policy | The policy shown in the log details. Record the exact column or field name your workspace uses; this module does not assume one. |
| Connection or transaction ID | From the log details, so the entry can be found again |

**A test is correlated** when exactly the expected request appears for the agent, destination and window, with the expected action. **A step is `Not acquired`** when the agent's request succeeded or failed at the destination, but no matching log entry exists after the propagation window (section 5).

## 4. Test safety

Prohibited tests deliberately attempt an action the policy should block. Run them safely.

- **Policies linked to the baseline profile apply to the whole tenant.** A test policy added there can affect other agent and Internet Access traffic, not only the test environment. A non-production Power Platform environment does not isolate a baseline-profile change.
- **Prefer existing policies.** Test against policies that are already approved and linked. Do not create or relax a policy only to run a test unless its owner approves the change.
- **Use safe destinations.** Prohibited tests use a test destination or a harmless request in a blocked category. Never use real sensitive data, production credentials, or destinations you are not authorized to reach.
- **Read before write.** Where a write or delete must be tested, use test records the data owner has approved.
- **Name a rollback owner** for any policy change, and record the change and its removal in the trace.
- **Record expected errors.** Microsoft's guidance notes that blocked HTTP actions can return `502 Bad Gateway` and connectors can return `403 Forbidden`. Record what the agent received.

Links:
- [Zero Trust Workshop: Activate baseline security policies for Copilot Studio agent traffic (AI_027)](https://microsoft.github.io/zerotrustassessment/docs/workshop-guidance/AI/AI_027)
- [Zero Trust Workshop: Enable Global Secure Access for Copilot Studio agents (AI_022)](https://microsoft.github.io/zerotrustassessment/docs/workshop-guidance/AI/AI_022)

## 5. Troubleshooting

| Symptom | Check |
|---|---|
| A Copilot Studio request does not appear in the logs | Is forwarding enabled for this environment or environment group? Was the custom connector created before enablement and never edited and saved? Is the connector on the supported list? Is the request type a documented exclusion? |
| No agent shows by name | Search by the Copilot Studio **schema name**, not the display name |
| A policy is linked but not applied | Is it linked to the **baseline profile** and enabled? Has the change had time to propagate? |
| A device-based request does not appear | Is the GSA client installed and connected, and is Internet Access forwarding enabled? |
| MCP traffic shows the connection but not the tool or resource | Is TLS inspection enabled for device traffic (`TP-03`)? Is the server local (`TP-04`)? |
| Results are inconsistent between runs | Wait for propagation and repeat. Record each run as a separate trace. |

If none of these explains the result, record the step as `Unknown` with the finding in `notes`. Do not assign a status you cannot evidence.

## 6. Evidence expiry and re-assessment

**Default validity:** a trace is valid for **90 days** from its test date. An organization may set a shorter or longer period; record it in the approval record.

**Expire evidence immediately** when any of the following occurs for an affected step:
- a connector, MCP server, knowledge source or tool is added, removed, or reconfigured;
- a network policy, security profile link, or forwarding setting changes;
- a referenced capability moves between preview and general availability, or a documented limitation changes;
- the agent's identity model or permissions change.

When evidence expires, the step returns to `Enforced untested` and the approval outcome must be re-derived.
