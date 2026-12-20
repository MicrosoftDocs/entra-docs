---
title: MCP server discovery in Global Secure Access (preview)
description: Learn how Global Secure Access discovers the remote Model Context Protocol (MCP) servers that agents and users connect to, and how to investigate server, tool, agent, user, and device activity.
ms.topic: concept-article
ms.date: 12/16/2026
ms.reviewer: kerenSemel
ai-usage: ai-assisted

#customer intent: As a security admin, I want to discover the remote MCP servers that agents and users in my organization connect to, and see which tools they call, so I can assess risk and decide which servers and tools to control.
---

# MCP server discovery in Global Secure Access (preview)

MCP server discovery in Microsoft Entra Global Secure Access gives security teams an inventory of the remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) servers that agents and users in their organization connect to. Global Secure Access inspects MCP traffic on the network and builds a view of each server: the tools it exposes, the tools that are called, and the agents, users, and devices that connect to it. A dashboard summarizes MCP activity across your tenant.

> [!IMPORTANT]
> MCP server discovery is in preview. This information relates to a prerelease product that might be substantially modified before release. Microsoft makes no warranties, expressed or implied, with respect to the information provided here. For more information, see the [Microsoft Entra preview terms](https://azure.microsoft.com/support/legal/preview-supplemental-terms/).

## Why MCP server discovery matters

MCP is becoming the standard way for AI agents and applications to reach tools, data, and services. Developers and vendors publish MCP servers, and users connect to them from coding assistants, desktop apps, and custom agents, often without a central inventory. Each MCP server can expose powerful capabilities, such as file access, database queries, and code execution.

Without visibility into this activity, security teams can't answer basic questions:

- Which MCP servers do agents and users in our organization connect to?
- Which tools does each server expose, and which tools are called?
- Which agents connect to each server, on behalf of which users, and from which devices?

MCP server discovery helps you answer these questions:

- **Inventory remote MCP servers.** See every remote MCP server that Global Secure Access observes, with first-seen and last-seen times and usage metrics.
- **Understand tool usage.** Review the tools that each server exposes, their descriptions, and how often each tool is called.
- **Identify who's connecting.** See the agents, users, and devices associated with each server.
- **Investigate and report.** Search and filter the inventory, drill down to the related logs, review trends on the dashboard, and export your findings.

## How MCP server discovery works

MCP clients, such as coding assistants, desktop apps, and agents, communicate with MCP servers by using JSON-RPC messages over HTTP. When this traffic flows through Global Secure Access, the service identifies MCP traffic based on the protocol itself, rather than on a predefined app catalog. This approach lets Global Secure Access discover previously unknown or private MCP servers.

MCP server discovery builds on [MCP traffic logging](how-to-view-model-context-protocol-logging.md). Global Secure Access aggregates the logged MCP events into a per-server inventory. Each server is identified by its URL. The server name comes from the name that the server reports, so it isn't guaranteed to be unique and isn't always available.

Global Secure Access discovers MCP traffic from two sources:

- **End-user devices**: Traffic from MCP clients and local agents on devices that run the Global Secure Access client. Because MCP messages travel in the encrypted payload of the traffic, TLS inspection is required.
- **Copilot Studio agents**: Traffic from Microsoft Copilot Studio agents when the Global Secure Access integration with Copilot Studio is enabled. TLS inspection isn't required for this traffic.

> [!NOTE]
> MCP server discovery covers only **remote** MCP servers. Local MCP servers that run on a device, such as servers that use the standard input/output (stdio) transport, don't generate network traffic that Global Secure Access can inspect.

MCP server discovery complements [AI agent discovery](concept-ai-agent-discovery.md). AI agent discovery shows which agents run in your organization. MCP server discovery shows which MCP servers those agents connect to and which tools they call.

## Prerequisites

To discover MCP servers, you need:

- A Microsoft Entra tenant with a Global Secure Access license. For details, see the licensing section of [What is Global Secure Access](overview-what-is-global-secure-access.md).
- At least the [Global Secure Access Log Reader](reference-role-based-permissions.md#global-secure-access-log-reader) role to view discovered MCP servers.
- For end-user devices: The [Global Secure Access client](how-to-install-windows-client.md) installed on the device. The [Internet Access traffic forwarding profile](how-to-manage-internet-access-profile.md) must be enabled, and a [Transport Layer Security (TLS) inspection policy](how-to-transport-layer-security.md) must cover the MCP traffic.
- For Copilot Studio agents: The [Global Secure Access integration with Copilot Studio](how-to-secure-web-ai-gateway-agents.md#enable-network-controls-for-copilot-studio-agents) enabled.

## View discovered MCP servers

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Global Secure Access Log Reader](reference-role-based-permissions.md#global-secure-access-log-reader).
1. Browse to **Global Secure Access** > **Agents** > **Discovered MCPs**.

The **MCP server discovery** page has two tabs:

- **Overview**: The inventory of discovered MCP servers.
- **Dashboard**: Charts that summarize MCP activity across your tenant. For more information, see [Use the MCP dashboard](#use-the-mcp-dashboard).

The **Overview** tab opens with a summary of the selected time range:

- **Total servers**: The number of distinct MCP servers observed.
- **Total transactions**: The total number of Global Secure Access traffic log transactions to MCP servers.

:::image type="content" source="media/concept-mcp-server-discovery/mcp-server-inventory.png" alt-text="Screenshot of the Overview tab of the MCP server discovery page, showing the Total servers and Total transactions cards and the inventory of discovered MCP servers with users, tools, transactions, sessions, first seen, and last seen." lightbox="media/concept-mcp-server-discovery/mcp-server-inventory.png":::

Each row in the inventory represents one MCP server. The inventory has the following columns:

| Column | Description |
|---|---|
| **Server name** | The name that the MCP server reports. This value can be empty if the server doesn't report a name. |
| **URL** | The URL of the MCP server. The URL uniquely identifies the server. Select the URL to open the server details. |
| **Users** | The number of distinct users who connected to the server. Select the value to open the **Users** tab of the server details. |
| **Tools** | The number of tools that the server exposes. Select the value to open the **Tools** tab of the server details. |
| **Transactions** | The number of Global Secure Access traffic log transactions to the server. Select the value to open the traffic logs, filtered to this server. |
| **Sessions** | The number of distinct MCP sessions with the server. |
| **First seen** | When Global Secure Access first observed traffic to the server. |
| **Last seen** | When Global Secure Access most recently observed traffic to the server. By default, the inventory is sorted by this column, with the most recent first. |

### Filter, sort, and export the inventory

- To find a server, enter a server name or URL in **Search by server or URL**.
- To change the time range, select the **Last seen** filter. The default is **Last week**.
- To filter by other columns, select **Add filter**.
- To sort the inventory, select a column header.
- To change the visible columns, select **Columns**.
- To download the inventory table, select **Download**.
- To update the data, select **Refresh**.

## Investigate an MCP server

From the inventory, you can drill into a server to see what it exposes, how it's used, and who connects to it.

### Open the server details

In the inventory, select a server's URL. To open a specific tab directly, select the value in the **Users** or **Tools** column. The server details pane shows the server name and URL, and has the following tabs:

| Tab | What it shows |
|---|---|
| **Overview** | Key facts about the server and its usage over time. |
| **Tools** | The tools that the server exposes and how often each tool is called. |
| **Agents** | The agents that connected to the server. |
| **Users** | The users who connected to the server. |
| **Devices** | The devices that connected to the server. |

### Review server facts and usage

The **Overview** tab shows the following information for the selected time range:

| Field | Description |
|---|---|
| **URL** | The URL of the MCP server. |
| **First seen** | When Global Secure Access first observed traffic to the server. |
| **Last seen** | When Global Secure Access most recently observed traffic to the server. |
| **Tools** | The number of tools that the server exposes. |
| **Total requests** | The number of MCP requests sent to the server. |
| **Total responses** | The number of MCP responses that the server returned. |
| **Sessions** | The number of distinct MCP sessions with the server. |
| **Protocol version** | The MCP protocol version that the client and server negotiated. |

Below these fields, the **Usage profiling** chart shows how the server's usage changes over time. To change the metric, select **Display by**, choose **Transactions**, **Sent bytes**, **Received bytes**, **Users**, **Devices**, or **Agent types**, and then select **Apply**.

:::image type="content" source="media/concept-mcp-server-discovery/mcp-server-details-overview.png" alt-text="Screenshot of the Overview tab of the server details pane, showing the URL, first seen, last seen, tools, total requests, total responses, sessions, and protocol version, with the Display by options for the Usage profiling chart." lightbox="media/concept-mcp-server-discovery/mcp-server-details-overview.png":::

### Review tool usage

The **Tools** tab lists each tool that the server exposes. Use it to see which tools agents actually call and which tools are exposed but unused.

| Column | Description |
|---|---|
| **Name** | The name of the tool. |
| **Description** | The tool description that the server reports. |
| **Users** | The number of distinct users who called the tool. |
| **Transactions** | The number of transactions that called the tool. |
| **Agents** | The number of distinct agent instances that called the tool. |
| **First access** | When the tool was first called. |
| **Last access** | When the tool was most recently called. |

A tool with zero transactions is exposed by the server but wasn't called during the selected time range.

:::image type="content" source="media/concept-mcp-server-discovery/mcp-server-details-tools.png" alt-text="Screenshot of the Tools tab of the server details pane, showing the tools that the server exposes with their names, descriptions, and number of users." lightbox="media/concept-mcp-server-discovery/mcp-server-details-tools.png":::

### Identify agents, users, and devices

Use the **Agents**, **Users**, and **Devices** tabs to see who and what connected to the server. Each tab has a **Search** box and shows the number of items.

The **Agents** tab lists the agents that connected to the server. Agents can be local agents, such as GitHub Copilot CLI, or cloud agents, such as Copilot Studio agents. By default, the list is sorted by **Transactions**, with the highest first.

| Column | Description |
|---|---|
| **Agent type** | The type of agent that connected to the server. |
| **Agent instances** | The number of distinct instances of the agent type that connected to the server. |
| **Platform** | The platform that the agent runs on. |
| **Transactions** | The number of transactions from the agent type to the server. |
| **Sent bytes** | The amount of data that the agent type sent to the server. |
| **Received bytes** | The amount of data that the agent type received from the server. |
| **First access** | When the agent type first connected to the server. |
| **Last access** | When the agent type most recently connected to the server. |

The **Users** tab lists the users whose traffic reached the server. By default, the list is sorted by **Last access**, with the most recent first.

| Column | Description |
|---|---|
| **User principal name** | The user principal name (UPN) of the user. |
| **User ID** | The Microsoft Entra object ID of the user. |
| **Transactions** | The number of transactions from the user to the server. |
| **Sent bytes** | The amount of data that the user sent to the server. |
| **Received bytes** | The amount of data that the user received from the server. |
| **First access** | When the user first connected to the server. |
| **Last access** | When the user most recently connected to the server. |

The **Devices** tab lists the devices that the traffic came from.

| Column | Description |
|---|---|
| **Device ID** | The Microsoft Entra device ID of the device. |
| **Operating system** | The operating system of the device. |
| **Transactions** | The number of transactions from the device to the server. |
| **Sent bytes** | The amount of data that the device sent to the server. |
| **Received bytes** | The amount of data that the device received from the server. |
| **First access** | When the device first connected to the server. |
| **Last access** | When the device most recently connected to the server. |

### View MCP traffic logs

To inspect the individual MCP events for a server, select the value in the **Transactions** column of the inventory. The traffic logs open, filtered to that server. You can also browse to **Global Secure Access** > **Monitor** > **Generative AI Insights**, set the **Activity** filter to **MCP**, and filter by **Destination URL**. For more information, see [How to view MCP traffic logs](how-to-view-model-context-protocol-logging.md).

Use this information to assess a server's risk before you apply controls.

## Use the MCP dashboard

The **Dashboard** tab summarizes MCP activity across your tenant. All charts use the selected time range. To change it, select the time range in the command bar. The default is **Last week**. You can select another range, such as **Last month**.

The dashboard has the following charts:

| Chart | What it shows |
|---|---|
| **Top MCP servers by request** | The MCP servers that received the most requests. Servers that report a name appear by name. Other servers appear by URL. |
| **MCP calls by method** | The distribution of MCP calls by protocol method, such as `initialize`, `server/discover`, `tools/list`, `notifications/initialized`, `ping`, and `tools/call`. The center of the chart shows the total number of calls. |
| **MCP usage trend** | MCP activity over time, in Coordinated Universal Time (UTC). To change the metric, select **Transactions** or **Agent types**. |

:::image type="content" source="media/concept-mcp-server-discovery/mcp-server-dashboard.png" alt-text="Screenshot of the Dashboard tab of the MCP server discovery page, showing the Top MCP servers by request chart, the MCP calls by method chart, and the MCP usage trend chart." lightbox="media/concept-mcp-server-discovery/mcp-server-dashboard.png":::

To download the MCP server inventory table, select **Download**. To update the data, select **Refresh**.

## Protect discovered MCP servers

After you review discovered MCP servers, you can move from visibility to control. Use the [Global Secure Access MCP firewall](how-to-configure-mcp-firewall.md) to:

- Allow or block MCP servers based on server URL patterns.
- Allow or block specific tools, resources, or prompt templates on a server.
- Block MCP connections over unencrypted HTTP or from outdated MCP protocol versions.

## Related content

- [AI agent discovery in Global Secure Access](concept-ai-agent-discovery.md)
- [How to view Model Context Protocol (MCP) traffic logs in Global Secure Access](how-to-view-model-context-protocol-logging.md)
- [Configure Global Secure Access MCP firewall to secure MCP traffic](how-to-configure-mcp-firewall.md)
- [Configure Secure Web and AI Gateway for Microsoft Copilot Studio agents](how-to-secure-web-ai-gateway-agents.md)
- [Generative AI Insights in Global Secure Access](concept-generative-ai-insights.md)
