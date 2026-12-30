# Traffic paths

Coverage depends on the path an agent's traffic takes. Controls that apply on one path do not automatically apply on another.

The register field `traffic_path` uses the IDs below exactly (`TP-01` to `TP-05`, or `Unknown`). **`traffic_path` records how the traffic is acquired**, not what protocol it carries.

**Rule for MCP:** an MCP server called by a Copilot Studio agent is `TP-01`, because Copilot Studio forwarding covers custom MCP servers. `TP-03` is remote MCP from a device. On `TP-01`, MCP logging does not by itself establish primitive-level enforcement, so test it explicitly.

## Maintenance rule

This file **links** to Microsoft's documented prerequisites and limitations. It does not reproduce them, because they change. Before relying on an entry, open the linked pages and confirm the limitation is still current. Then update `Last validated` and `Validation depth`.

| Validation depth | Meaning |
|---|---|
| `Full page` | The complete linked page was read |
| `Excerpt` | Only part of the page could be read; the listed points were confirmed, others were not |
| `Secondary` | Confirmed in Microsoft guidance other than the primary product page (for example, Zero Trust Workshop guidance) |
| `Not validated` | Not confirmed against any source |

## Summary

| ID | Path | Status | Last validated | Validation depth |
|---|---|---|---|---|
| TP-01 | Copilot Studio agent traffic | Mixed (some connector support in preview) | 2026-12-29 | `Excerpt` + `Secondary`. Individual exclusions: `Not validated`. |
| TP-02 | GSA client device (local agents) | See entry | 2026-12-29 | `Excerpt` |
| TP-03 | Remote MCP from a GSA client device | Preview | 2026-12-29 | `Excerpt` + `Secondary` |
| TP-04 | Local MCP / stdio | Not inspectable by network controls | 2026-12-29 | `Excerpt` |
| TP-05 | Not routed | Not applicable | Not applicable | Not applicable |

---

## TP-01 Copilot Studio agent traffic

**What it covers:** Copilot Studio agent traffic forwarded to Global Secure Access from the Power Platform admin center, per environment or environment group. Forwarding covers HTTP node and tool-generated connectors, custom connectors, custom MCP servers, custom tools, and the supported connector list.

**Assessment points:**
- Enforcement uses the tenant-level **baseline profile**. Security profiles linked to Conditional Access are not currently supported for this integration. Changes to the baseline profile affect the whole tenant (see `evidence-collection.md`, section 4).
- Existing custom connectors must be **edited and saved** after forwarding is enabled, or their traffic is not routed. Connectors created afterwards are routed automatically. A connector created before enablement and never re-saved is a `Not acquired` step.
- Forwarding and policy enforcement are separate steps. Forwarding alone does not block anything.
- Microsoft documents request types that are not covered. Check the **Known limitations** and **Supported connectors** sections for every step.

**Validation note:** the individual exclusions in Microsoft's Known limitations section are `Not validated` for this release. Confirm them against the linked pages before assigning a status that depends on them.

**Links:**
- [Configure Secure Web and AI Gateway for Microsoft Copilot Studio agents (Microsoft Entra)](https://learn.microsoft.com/entra/global-secure-access/how-to-secure-web-ai-gateway-agents)
- [Global Secure Access for Copilot Studio agents (Power Platform)](https://learn.microsoft.com/power-platform/admin/security/secure-web-ai-gateway-agents)
- [Zero Trust Workshop: Enable Global Secure Access for Copilot Studio agents (AI_022)](https://microsoft.github.io/zerotrustassessment/docs/workshop-guidance/AI/AI_022)
- [Zero Trust Workshop: Activate baseline security policies for Copilot Studio agent traffic (AI_027)](https://microsoft.github.io/zerotrustassessment/docs/workshop-guidance/AI/AI_027)

---

## TP-02 GSA client device (local agents)

**What it covers:** traffic from agents running on a device with the Global Secure Access client and Internet Access traffic forwarding enabled, such as local desktop or command-line agents.

**Assessment points:**
- No client, no acquisition. Record devices without the client as `TP-05`.
- Inspection of encrypted payloads depends on TLS inspection.
- In Microsoft's Entra Suite scenario, an in-house agent run from a local app can read a team's Dropbox folder but cannot delete anything. That scenario uses this path. Do not assume the same control applies on `TP-01`.

**Links:**
- [Holiday how-to, Part 3: Secure access to AI apps and agents in 2027 with Microsoft Entra Suite](https://techcommunity.microsoft.com/blog/microsoft-entra-blog/holiday-how-to-part-3-secure-access-to-ai-apps-and-agents-in-2027-with-microsoft/4583090)
- [AI agent discovery in Global Secure Access (preview)](https://learn.microsoft.com/entra/global-secure-access/concept-ai-agent-discovery)

---

## TP-03 Remote MCP from a GSA client device

**What it covers:** MCP traffic between an agent on a device and a **remote** MCP server.

**Assessment points:**
- The MCP firewall is in **preview**.
- Inspection covers JSON-RPC 2.0 over streamable HTTP and Server-Sent Events. JSON-RPC batches are not inspected.
- The MCP firewall requires the GSA client on an Entra-joined or hybrid-joined device, Internet Access forwarding, and TLS inspection. The policy is linked through a security profile and Conditional Access.
- Approving a server is not the same as approving every tool it exposes. Record `mcp_primitive` for each step.

**Links:**
- [Configure Global Secure Access MCP firewall (preview)](https://learn.microsoft.com/entra/global-secure-access/how-to-configure-mcp-firewall)
- [View MCP traffic logs in Global Secure Access (preview)](https://learn.microsoft.com/entra/global-secure-access/how-to-view-model-context-protocol-logging)
- [Zero Trust Workshop: Restrict remote MCP servers and tools (AI_191)](https://microsoft.github.io/zerotrustassessment/docs/workshop-guidance/AI/AI_191)

---

## TP-04 Local MCP / stdio

**What it covers:** MCP servers running locally on a device, including stdio and other non-HTTP transports.

**Assessment points:**
- Local MCP traffic has no network footprint that Global Secure Access can inspect. Steps on this path are `Not acquired`.
- Any compensating control sits elsewhere: endpoint controls, application permissions, or not approving the workflow. Record it in the residual gap log.

**Links:**
- [View MCP traffic logs in Global Secure Access (preview)](https://learn.microsoft.com/entra/global-secure-access/how-to-view-model-context-protocol-logging)

---

## TP-05 Not routed

Traffic with no forwarding configured. Examples: an agent on a device without the GSA client, or a Copilot Studio environment where forwarding is not enabled. Steps on this path are `Not acquired`.

---

## Licensing

Licensing is recorded as a dependency, not determined here. Microsoft's guidance states that network controls for Copilot Studio agents require Microsoft Entra Internet Access (included in Microsoft Entra Suite or licensed separately) together with appropriate Microsoft Agent 365 licensing. The MCP firewall requires Microsoft Entra Internet Access. Purview Network Data Security has its own entitlement requirements. Validate each capability against the organization's subscriptions using current Microsoft documentation, and record anything unresolved as a `Licensing dependency` gap.

- [Zero Trust Workshop: Protect Microsoft Copilot Studio agents (NET_104)](https://microsoft.github.io/zerotrustassessment/docs/workshop-guidance/network/NET_104)
