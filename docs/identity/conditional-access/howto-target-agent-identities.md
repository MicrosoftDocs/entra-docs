---
title: Target agents in Microsoft Entra Conditional Access policies
description: Learn how to select and target agent identities in Microsoft Entra Conditional Access policies using the object picker, blueprints, and custom security attributes.
author: gracenagy
ms.author: gracenagy
ms.service: entra-id
ms.topic: how-to
ms.date: 11/11/2026
ms.reviewer: kvenkit
ms.custom: msecd-doc-authoring-1032
ai-usage: ai-assisted
#customer intent: As an identity administrator, I want to target agents in Conditional Access policies so that each policy applies to the correct agent identity or agent user account.
---

# Target agent identities in Microsoft Entra Conditional Access policies

Use this article to select agent identities or agent user accounts in a Conditional Access policy, choose target resources, configure supported conditions, and select access controls.

This article covers policies that target agent identities or agent user accounts, not human users accessing resources through assistive agents. To configure policies for supported assistive agents acting on behalf of human users, see [Secure assistive agents with Conditional Access (preview)](policy-assistive-agents.md). That guidance covers user assignments, supported authentication paths, and its own prerequisites.

## Prerequisites

The available conditions and controls depend on the token subject. To choose the right subject before you build the policy, see [Conditional Access for agents overview](agent-id.md).

For the agent identity or agent user account procedures in this article, you need:

- One of the following license plans:
	- **Microsoft 365 E7**, which includes Agent 365 and Microsoft Entra Suite, to provide governance of user and agent identities.
	- **Microsoft Agent 365** license paired with at least Microsoft Entra P1 or Microsoft 365 E3.
- [Conditional Access Administrator](../../identity/role-based-access-control/permissions-reference.md#conditional-access-administrator) to create and manage Conditional Access policies
- At least one agent identity registered in your tenant

## Create a Conditional Access policy for agent identities

Policies that target agent identities or agent user accounts have assignment options, conditions, and controls that differ from user-targeted policies.

- For policies that target agent identities, see [Secure autonomous agents with Conditional Access](policy-autonomous-agents.md).
- For policies that target agent user accounts, see [Secure agents that act as users with Conditional Access](policy-agent-user.md).

To create a new Conditional Access policy for agent identities:

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Conditional Access Administrator](../role-based-access-control/permissions-reference.md#conditional-access-administrator).
1. Browse to **Entra ID** > **Conditional Access** > **Policies**.
1. Select **New policy**.
1. Give your policy a name. Create a meaningful standard for the names of your policies. 

## Assignments

The first agent-specific configuration is selecting which agents the policy applies to.

1. Under **Assignments**, select **Users, agents (Preview) or workload identities**.
1. Under **What does this policy apply to**, select **Agents**.
    :::image type="content" source="media/howto-target-agent-identities/agent-policy-select-agents.png" alt-text="Screenshot of the Conditional Access policy builder showing the agent selection options." lightbox="media/howto-target-agent-identities/agent-policy-select-agents.png":::
1. Select the agent identity option for your scenario:
    - **All agent identities**: Applies the policy to every agent identity in your tenant.
    - **All agent users (Preview)**: Applies the policy to every agent's user account in your tenant.
    - **Select agent identities**: Choose individual agents or select agents based on custom security attributes.
    - **Select agent users (Preview)**: Choose individual agents' user accounts or select agents' user accounts based on custom security attributes.

### Considerations for selecting agent assignments

Keep in mind the following important details when selecting agent assignments:

- Policies targeting all users don't include agent's user accounts.
- The **agent users** option targets agents' user accounts. This option is currently in Preview.
- The **Agents** assignment targets agent identities and agent user accounts, not delegated access on behalf of human users. For supported assistive-agent access on behalf of a human user, see [Secure assistive agents with Conditional Access (preview)](policy-assistive-agents.md).
- Targeting a blueprint automatically covers all agent identities derived from it, including ones added in the future. For more information, see [Agent identity blueprints](agent-id.md#conditional-access-policies-and-agent-identity-blueprints).

## Target resources

Target resources define which resources the policy protects when agents attempt to access them. Selecting target resources for agent policies follows the same principles as targeting resources for user policies. The resource must have an enterprise application (service principal) in your Microsoft Entra ID tenant. This requirement applies regardless of the data access pattern or resource type, including Microsoft Graph, MCP servers, Open API tools, and custom tools you build. For more information, see [Targeting resources with Conditional Access](concept-conditional-access-cloud-apps.md).

For custom MCP servers, Open API-based tools, or other custom tool types, register the tool as an application in Microsoft Entra ID and expose its permissions. For more information, see [How to configure an application to expose a web API](../../identity-platform/quickstart-configure-app-expose-web-apis.md).

1. Under **Target resources**, select the resources you want to protect.
1. Under **Include**, select one of the following:
    - **All agent resources**: Applies the policy when agents access any agent-specific resource.
    - **All resources (formerly 'All cloud apps')**: Applies the policy when agents access any resource protected by Microsoft Entra ID.
    - **Select resources**: Choose specific resources the agent needs to access.

## Network

The network settings control agent access based on where they run, such as cloud-hosted virtual machines or endpoints with a Global Secure Access client. This option is only available when the policy targets **All agent users (Preview)** and **Select agent users (Preview)**.

**Compliant network** works for agents' user accounts on endpoints because the hosted environment can have a [Global Secure Access](/entra/global-secure-access/overview-what-is-global-secure-access) client installed. The Global Secure Access client provides the network location signal that Conditional Access evaluates. Agents running in cloud infrastructure without a Global Secure Access client can't provide this signal.

1. Under **Network**, set **Configure** to **Yes** to enable the network location options.
1. Under **Include**, select one of the following:
    - **Any location**: The policy applies regardless of where the agent runs.
    - **All Compliant Network locations**: The policy applies only to agents connecting from compliant network locations.
    :::image type="content" source="media/howto-target-agent-identities/agent-policy-agent-users-network.png" alt-text="Screenshot of the Conditional Access policy builder showing the network options for agent users." lightbox="media/howto-target-agent-identities/agent-policy-agent-users-network.png":::

## Conditions

Conditions are the signals that Conditional Access evaluates when deciding whether to apply a policy. This section covers conditions for agent identities and agent user accounts.

For conditions and controls for supported assistive agents acting on behalf of human users, see [Secure assistive agents with Conditional Access (preview)](policy-assistive-agents.md).

Not all agents run the same way. Some agents run directly from the cloud similar to SaaS applications (for example, Copilot Studio hosted agents) with no associated device. Others run on managed endpoints. This distinction determines which Conditional Access controls can be enforced. For more information about agents, see [What is Windows 365 for Agents?](/windows-365/agents/introduction-windows-365-for-agents).

Device compliance and compliant network controls depend on signals that only an endpoint can provide. A Cloud PC enrolled in Microsoft Intune can prove its compliance. An agent running directly from the cloud like a managed service has no device to check, so a policy requiring device compliance would block it with no path to remediation.

Admins with access to [ID Protection](../../id-protection/overview-identity-protection.md) can evaluate agent risk as part of a Conditional Access policy. Agent risk shows the likelihood that an agent is compromised. For more information, see [ID Protection for agents](../../id-protection/concept-risky-agents.md).

### Conditions for agent identities

When an agent identity is targeted in a policy (either all agent identities or individually selected agent identities), the only condition available is **Agent risk (Preview)**. For more information, see [ID Protection for agents](../../id-protection/concept-risky-agents.md).

1. Under **Conditions** set **Configure** to **Yes**
1. Select the agent risk levels (high, medium, low) needed for the policy to be enforced.

### Conditions for agents' user accounts

When you target agents' user accounts in Conditional Access, the following conditions are available. These conditions don't apply to agent identities or agent identity blueprints. For the full condition reference, see [Conditional Access: Conditions](concept-conditional-access-conditions.md).

- **Agent risk (Preview)**: Evaluate whether the agent is likely compromised and enforce risk-based access decisions.
- **Agent execution environments (Preview)**: Scope policies to agent's user account sessions initiated from endpoints.
- **Device platforms**: Restrict agents to specific operating systems. Only applies to agents running on endpoints.
- **Filter for devices**: Restrict agents to specific admin-approved devices. Only applies to agents running on endpoints.
- **Network**: Enforce compliant network locations. Only applies to agents on endpoints with a Global Secure Access client.

Keep in mind the following important details when selecting conditions for agents' user accounts:

- The 'Device platforms' and 'Filter for devices' conditions require device information and only apply to agents running on endpoints, including local devices and cloud-hosted virtual machines.
- Because the 'agent user' options are in preview, these conditions should also be considered as preview capabilities.
- The 'Network' condition is only available for agents running on endpoints with a Global Secure Access client.

#### Agent execution environments

Configure restrictions based on where the agent user is executed. The **Agent execution environments (Preview)** condition provides a way for administrators to scope a policy to only apply when the agent's user account session is initiated from an endpoint. When a policy uses this condition, agents that are not running on a device are excluded from evaluation, preventing unintended blocking.

1. Under **Conditions**, set **Configure** to **Yes** to enable the agent execution environments.
1. Under **Include** select the execution environments that apply to your agents:
    - **All agent user sessions**
    - **Agent user sessions initiated from endpoints**
    :::image type="content" source="media/howto-target-agent-identities/agent-policy-agent-execution-environment.png" alt-text="Screenshot of the Conditional Access policy builder showing the agent execution environments options." lightbox="media/howto-target-agent-identities/agent-policy-agent-execution-environment-expanded.png":::

#### Device platforms

Apply the policy to selected device platforms.

1. Under **Device platforms**, set **Configure** to **Yes** to enable device platform selection.
1. Under **Include** select the device platforms that apply to your agents:
    - **Any device**
    - **Select device platforms**: Android, iOS, Windows Phone, Windows, macOS, Linux

#### Filter for devices

Configure a filter to apply the policy to specific devices.

1. Under **Filter for devices**, set **Configure** to **Yes** to enable device filtering.
1. Select whether to **Include filtered devices in policy** or **Exclude filtered devices from policy**.
1. Use the rule builder or rule syntax text box to create or edit the filter rule.

## Access controls

Access controls determine what happens when conditions are met. For more information, see [How to Configure Grant Controls](concept-conditional-access-grant.md).

### Controls for agent identities

- **Block access**: The only available option for agent identities, because there's no interactive remediation possible.

### Controls for agent users

- **Block access**: Deny the agent user account access to resources.
- **Grant access** with:
  - **Require device to be marked as compliant**: Requires agents to run on Intune-managed compliant devices, such as Windows 365 Cloud PCs for Agents. For more information, see [What is Windows 365 for Agents?](/windows-365/agents/introduction-windows-365-for-agents).
    :::image type="content" source="media/howto-target-agent-identities/agent-policy-grant-device-compliant.png" alt-text="Screenshot of the Conditional Access policy builder showing the grant option for device compliance." lightbox="media/howto-target-agent-identities/agent-policy-grant-device-compliant.png":::

> [!IMPORTANT]
> Agents running directly in cloud infrastructure may not provide device compliance signals. To avoid unintended blocking, apply device compliance policies only to agents running on endpoints using the **Agent execution environments** condition.

## Related content

- [Conditional Access for agents overview](agent-id.md)
- [Secure autonomous agents with Conditional Access](policy-autonomous-agents.md)
- [Secure agents that act as users with Conditional Access](policy-agent-user.md)
