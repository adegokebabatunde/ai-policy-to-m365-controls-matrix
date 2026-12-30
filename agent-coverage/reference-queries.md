# Reference queries

> **Status: reference only, not executed.** These queries are syntax and schema examples for adaptation. They were written against Microsoft's published schema and have **not** been run against a live tenant. Confirm column names in your own workspace before relying on results.

All queries are **read-only**. They require the access described in `evidence-collection.md`, section 1.

## 1. KQL (Log Analytics, `NetworkAccessTraffic`)

Prerequisite: Global Secure Access traffic logs exported to the workspace through diagnostic settings.

Columns used below are documented in the [NetworkAccessTraffic table reference](https://learn.microsoft.com/azure/azure-monitor/reference/tables/networkaccesstraffic): `TimeGenerated`, `AgentPlatform`, `AIAgentName`, `AIAgentId`, `DestinationFqdn`, `Action`, `ConnectionId`.

### 1.1 All traffic for one agent in a test window

```kusto
let testStart = datetime(2027-01-12T14:00:00Z);   // replace
let testEnd   = datetime(2027-01-12T14:30:00Z);   // replace
let agent     = "cr123_contractscout";            // replace with the agent schema name
NetworkAccessTraffic
| where TimeGenerated between (testStart .. testEnd)
| where AIAgentName == agent
| project TimeGenerated, AgentPlatform, AIAgentName, DestinationFqdn, Action, ConnectionId
| order by TimeGenerated asc
```

Use it to complete trace sections 4 and 5. If the expected destination is absent, the step is a candidate for `Not acquired` (check troubleshooting first).

### 1.2 Destinations reached by one agent, with actions

```kusto
let agent = "cr123_contractscout";                // replace
NetworkAccessTraffic
| where TimeGenerated > ago(7d)
| where AIAgentName == agent
| summarize Requests = count(), FirstSeen = min(TimeGenerated), LastSeen = max(TimeGenerated)
    by DestinationFqdn, Action
| order by Requests desc
```

Use it during scoping to find destinations that are missing from the coverage register.

### 1.3 Denied agent traffic by platform

```kusto
NetworkAccessTraffic
| where TimeGenerated > ago(7d)
| where isnotempty(AgentPlatform)
| where Action == "Denied"
| summarize Denied = count() by AgentPlatform, AIAgentName, DestinationFqdn
| order by Denied desc
```

Use it to confirm prohibited tests and to support the log-review cadence that an `Advisory` mode depends on.

## 2. Microsoft Graph (beta)

The traffic log API is in **beta** and is not supported for production applications. Least-privileged permission: `NetworkAccess-Reports.Read.All`. Results are paged at up to 1,000 entries; follow `@odata.nextLink`.

```http
GET https://graph.microsoft.com/beta/networkAccess/logs/traffic?$filter=destinationFQDN eq 'tracker.example.com'&$orderby=createdDateTime desc&$top=50
```

Replace the FQDN with the step's destination. Filter support varies by property; see the reference before adding filters.

- [List networkAccessTraffic objects (beta)](https://learn.microsoft.com/graph/api/networkaccess-logs-list-traffic?view=graph-rest-beta)
- [networkAccessTraffic resource type (beta)](https://learn.microsoft.com/graph/api/resources/networkaccess-networkaccesstraffic?view=graph-rest-beta)

## Not included

- No query for the name of the policy that made a decision. The column name was not confirmed in Microsoft's published schema at the time of writing.
- No MCP-specific query. MCP events are reviewed in Generative AI Insights.
