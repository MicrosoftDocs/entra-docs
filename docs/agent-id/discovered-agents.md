---
title: Agent ID for discovered agents (preview)
description: Learn how Microsoft Defender and Microsoft Agent 365 connected platforms discover AI agents and how identifiers enable visibility and runtime governance for supported agent types.
author: paparth
ms.author: paparth
ms.date: 11/23/2026
ms.topic: concept-article
ai-usage: ai-assisted
# Customer intent: As an IT administrator, I want to understand agent discovery and identifier coverage so that I can observe and govern discovered agents, whether or not they have onboarded to Microsoft Entra Agent ID.
---

# Agent ID for discovered agents (preview)

As organizations deploy AI agents at scale, agents operate on employee devices and third-party cloud platforms. Some have onboarded to Microsoft Entra Agent ID, and others haven't. As an administrator, you need to observe and govern these agents.

Microsoft Defender detects local agents, and Microsoft Agent 365 discovers cloud agents through connected platforms. Microsoft Entra assigns agent identifiers for [supported agent types and discovery scenarios](/defender-endpoint/ai-agent-support-matrix#ai-agent-discovery-support). This article explains what discovered agents are, when they get an agent identifier, and what governance that identifier makes possible.

> [!NOTE]
> Agent identifiers for discovered agents are currently in preview. Features and supported platforms might change before general availability.
>
> Local agent identifier coverage is currently limited to supported agent types on Microsoft Entra-joined devices. Not every agent detected by Microsoft Defender has a Microsoft Entra agent identifier yet.

## What are discovered agents?

AI agents run in many places, including employee devices and third-party cloud platforms such as Amazon Web Services (AWS) and Google Cloud. Some of these agents aren't onboarded to Microsoft Entra through existing paths, such as the Microsoft Agent 365 SDK. Instead, they might use a person's credentials to access Microsoft Entra-protected resources, such as SharePoint Online. Or they might use an API key, a service account, or an identity from another cloud provider to access resources that aren't integrated with Microsoft Entra.

A *discovered agent* is an AI agent found through [Microsoft Defender detection](/defender-endpoint/discover-local-ai-agents) or [Microsoft Agent 365 connected platforms](/microsoft-agent-365/admin/connected-platforms). The term describes how the agent was found, not whether it has a Microsoft Entra agent identity.

For supported agent types and discovery scenarios, Microsoft Entra automatically assigns a stable, unique agent identifier. Discovery alone doesn't guarantee that an identifier is assigned. For local agents, identifier assignment currently requires a supported agent type on a Microsoft Entra-joined device.

The identifier isn't an identity, and the agent doesn't use it to sign in. Microsoft Security products use it to recognize the same agent consistently. You don't need to change the agent's code or configuration to receive an identifier in supported discovery scenarios.

## Why do discovered agents need an agent identifier?

Microsoft Agent 365 shows local and third-party cloud agents in the **All agents** view, where you can observe their activity. Visibility is where governance starts, but it isn't where it ends. To reduce risk and apply consistent Zero Trust controls, you also need to control what an agent can do while it runs.

Onboarding an agent to Microsoft Entra Agent ID requires developer work, such as building with the [Microsoft Agent 365 SDK](/microsoft-agent-365/developer/) or the [Microsoft Entra ID Auth SDK (sidecar)](/entra/msidweb/agent-id-sdk/installation). Some discovered agents in your organization might never go through that integration. For supported discovery scenarios, an agent identifier enables governance without requiring that onboarding.

An agent identifier gives Microsoft Security products a common way to refer to each agent. For supported scenarios, you can:

- Attribute activity and risk to a specific agent instead of to a person.
- Audit at the agent level, so you can trace which actions an agent took, when, and on which resources.
- Apply runtime policies, such as risk-based Conditional Access and network controls, to the agent.
- Govern agents with and without Microsoft Entra agent identities from one place in Microsoft Agent 365.

An identifier alone doesn't enable every governance control. Available controls depend on the agent's platform, how it accesses resources, and the discovery and enforcement products you configure.

## How are agents discovered and assigned an identifier?

How an agent is discovered depends on where it runs. Local agents are detected by Microsoft Defender for Endpoint. Cloud agents are discovered when Microsoft Agent 365 imports them through connected platforms.

Microsoft Entra automatically assigns identifiers only for supported agent types and discovery scenarios. For local agents, current coverage is limited to [supported agent types](/defender-endpoint/ai-agent-support-matrix#ai-agent-discovery-support) on Microsoft Entra-joined devices.

| Agent type | Where it runs | How it's discovered |
| --- | --- | --- |
| Local agents | On managed Windows devices, such as desktop apps. | Microsoft Defender for Endpoint. |
| Third-party cloud agents | On third-party cloud platforms, such as Amazon Bedrock and Google Cloud. | Microsoft Agent 365 connected platforms. |

### Local agents

Local agents run directly on a user's device. Microsoft Defender for Endpoint detects AI agents running on managed devices and adds them to your agent inventory. For supported agent types on Microsoft Entra-joined devices, Microsoft Entra assigns an identifier that's tied to the agent instance, the device, and the user who runs it. Not every Defender-detected agent has an identifier yet.

For example, Sarah, an employee at Contoso, runs a supported GitHub Copilot instance on her managed, Microsoft Entra-joined laptop. Microsoft Entra assigns an agent identifier to that instance, on that device, for Sarah. Any agent that runs through that instance uses the same identifier.

### Third-party cloud agents

Third-party cloud agents are built and hosted on platforms outside Microsoft. When you connect a supported platform to Microsoft Agent 365 through the connected platforms experience, Microsoft Agent 365 imports that platform's agents into your agent inventory. This discovery uses the connected platform integration, rather than security signals. For supported cloud agent types, Microsoft Entra assigns an identifier linked to the agent's original identifier on the source platform, so the same agent is recognized consistently.

## What agent identifiers enable

An agent identifier lets Microsoft Security products apply agent-specific policies while the agent runs. The following table summarizes runtime governance scenarios in the preview for supported agent types that have an identifier. Discovery alone doesn't enable these controls.

| Agent type | Scenario | Runtime governance |
| --- | --- | --- |
| Local agent | Accesses Microsoft Entra-protected resources by using the user's credentials. | Risk-based Conditional Access. |
| Local agent | Accesses resources that aren't integrated with Microsoft Entra. | Global Secure Access and Conditional Access dynamic controls (currently in private preview). |
| Amazon Bedrock agent | Accesses resources that aren't integrated with Microsoft Entra. | Global Secure Access (currently in private preview). |
| Agents on other third-party platforms | Any access scenario. | Not yet available. |

### Local agent runtime governance

For supported local agent types on Microsoft Entra-joined devices that have an agent identifier, enforcement depends on whether the resource is integrated with Microsoft Entra.

#### Access to Microsoft Entra-protected resources with user credentials

This scenario requires a supported local agent with an assigned identifier. Available controls also depend on the authentication flow, target resource, and configuration of the products that enforce them. An identifier alone doesn't enable these controls.

> [!NOTE]
> This scenario is currently supported for GitHub Copilot and Claude.

A local agent, such as a coding assistant, often signs in as the user to reach resources like SharePoint Online. Without an agent identifier, the agent's requests look like the user's own activity.

With an agent identifier, Microsoft Entra recognizes when a sign-in comes from a discovered agent and tags the resulting access token as agentic. In supported scenarios, this tag lets you:

- Apply risk-based Conditional Access.
- Apply data loss prevention (DLP) controls to the agent, so it can't share or move sensitive data that the user is allowed to access.
- Respond to agent risk by blocking the agent without signing the user out of their other apps.
- See in sign-in logs which activity came from the agent and which came from the user.

Policies that target the agent apply only to the agent's activity. They don't change the user's own access.

For background on agent access policies, see [Conditional Access for agents](~/identity/conditional-access/agent-id.md).

#### Access to resources that aren't integrated with Microsoft Entra

Local agents also reach resources that Microsoft Entra doesn't protect, such as third-party software as a service (SaaS) apps and public APIs. In this case, enforcement happens on the network.

The Global Secure Access client on the device identifies traffic that comes from a discovered agent. Global Secure Access then applies the network policies you define for that agent, such as allowing, blocking, or inspecting the traffic. Combined with Conditional Access dynamic controls (currently in private preview), these policies adapt to the agent's risk level, so a risky agent can be restricted automatically.

For background on network access controls, see [Universal Conditional Access through Global Secure Access](~/global-secure-access/concept-universal-conditional-access.md).

### Third-party cloud agent runtime governance

Runtime governance for third-party cloud agents depends on the connected platform.

#### Amazon Bedrock agent runtime governance

An agent built on Amazon Bedrock might call external services and resources that aren't integrated with Microsoft Entra. When you connect Amazon Bedrock to Microsoft Agent 365 through the connected platforms experience, imported agents of supported types get an agent identifier. The Global Secure Access AI Connector (currently in private preview) uses this identifier to recognize the agent's traffic and apply your network policies at runtime.

For background on network controls for agents, see [Secure Web and AI Gateway for agents](~/global-secure-access/concept-secure-web-ai-gateway-agents.md).

#### Other third-party cloud platforms

For supported agent types discovered from connected platforms, Microsoft Entra assigns an agent identifier. This identifier lays the groundwork for runtime governance. Runtime policy enforcement isn't available yet for platforms other than Amazon Bedrock.

## License requirements

Discovery and governance capabilities require the applicable Microsoft product licenses. An agent identifier doesn't replace the licensing requirements for Microsoft Defender, Microsoft Agent 365, Conditional Access, or Global Secure Access.

[!INCLUDE [licensing-agent-id](../includes/licensing-agent-id.md)]

## Additional resources

### Documentation

- [Microsoft Agent 365 overview](/microsoft-agent-365/overview)

  Learn how Microsoft Agent 365 helps organizations discover, register, secure, and govern AI agents across Microsoft 365 and connected platforms.

- [Discover local AI agents with Microsoft Defender for Endpoint](/defender-endpoint/discover-local-ai-agents)

  Learn how to find and investigate local AI agents, including the devices and users associated with them, by using Microsoft Defender for Endpoint.

- [Conditional Access for agents](~/identity/conditional-access/agent-id.md)

  Learn how to apply Conditional Access controls to Microsoft Entra agent identities and agent activity.

<details>
<summary>Show 2 more</summary>

- [ID Protection for agents](../id-protection/concept-risky-agents.md)

  Learn how Microsoft Entra ID Protection identifies and helps you investigate risky agents.

- [AI agent discovery in Global Secure Access](~/global-secure-access/concept-ai-agent-discovery.md)

  Learn how Global Secure Access identifies AI agent traffic and helps you apply network security controls.

</details>
