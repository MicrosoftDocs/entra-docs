---
title: Risky agents (preview)
description: Learn how Dynamic agent risk combines security signals to help you prioritize, investigate, and respond to risky agents in Microsoft Entra ID Protection.
ms.topic: concept-article
ms.date: 12/10/2026
author: ebasseri
ms.author: etbasser
ms.reviewer: celestedg
ai-usage: ai-assisted
# Customer intent: As a security administrator, I want to understand agent risk so that I can investigate and protect risky agent identities.
---

# Risky agents (preview)

Microsoft Security provides a comprehensive agent risk assessment with Dynamic agent risk (preview), combining correlated signals from Microsoft Entra ID Protection, Microsoft Defender, and Microsoft Purview. Instead of evaluating alerts in isolation, it evaluates related runtime alerts alongside an agent's exposure and blast radius to identify attack patterns that individual alerts might miss. This helps you prioritize investigation, remediation, and triggers any enabled risk-based Conditional Access policies configured for agentic flows.

**In this article**

- [Prerequisites](#prerequisites).
- [How Dynamic agent risk works](#how-dynamic-agent-risk-works).
- [ID Protection agent risk detections](#id-protection-agent-risk-detections).
- [View the report](#view-the-report).
- [Investigate risk](#investigate-risk).
- [Risk-based Conditional Access for agents](#risk-based-conditional-access-for-agents).
- [Microsoft Graph and export](#microsoft-graph-and-export).
- [Related content](#related-content).

## Prerequisites

### Local agents

For supported agents that run locally on Windows devices, enable [AI agent runtime protection with Microsoft Defender for Endpoint (preview)](/defender-endpoint/ai-agent-runtime-protection-overview). It detects malicious prompts and risky actions and raises alerts for investigation.

### Licensing

- Dynamic agent risk requires **Microsoft 365 E7**.
- ID Protection for Agents requires one of the following license plans:
  - **Microsoft 365 E7**, which includes Microsoft Agent 365 and Microsoft Entra Suite.
  - **Microsoft Agent 365** license paired with at least Microsoft Entra ID P2 or Microsoft 365 E5.

For more information, see [Microsoft Agent 365 plans and pricing](https://www.microsoft.com/microsoft-agent-365#plans-and-pricing).

### Roles

The following roles apply to tasks in the Microsoft Entra admin center:

| Task | Required role |
| --- | --- |
| View the Risky agents report. | [Security Reader](../identity/role-based-access-control/permissions-reference.md#security-reader), [Security Operator](../identity/role-based-access-control/permissions-reference.md#security-operator), [Security Administrator](../identity/role-based-access-control/permissions-reference.md#security-administrator), [Compliance Administrator](../identity/role-based-access-control/permissions-reference.md#compliance-administrator), [AI Administrator](../identity/role-based-access-control/permissions-reference.md#ai-administrator), [AI Reader](../identity/role-based-access-control/permissions-reference.md#ai-reader), [Global Reader](../identity/role-based-access-control/permissions-reference.md#global-reader), or [Global Administrator](../identity/role-based-access-control/permissions-reference.md#global-administrator) |
| Confirm compromise, confirm safe, or dismiss risk. | [Security Administrator](../identity/role-based-access-control/permissions-reference.md#security-administrator) |
| Configure risk-based Conditional Access policies. | [Conditional Access Administrator](../identity/role-based-access-control/permissions-reference.md#conditional-access-administrator) |

## How Dynamic agent risk works

[!INCLUDE [dynamic-agent-risk-how-it-works](~/includes/dynamic-agent-risk-how-it-works.md)]

<a id="activities-contributing-to-risk"></a>

## ID Protection agent risk detections

Microsoft Entra ID Protection generates its own agent risk detections in addition to signals from other Microsoft security products. These detections are calculated offline and apply to autonomous agent activity. In on-behalf-of flows, risky activity contributes to the user's risk instead.

| Agent risk detection | Description | `riskEventType` |
| --- | --- | --- |
| Confirmed compromised | Admin confirmed agent compromised | `adminConfirmedAgentCompromised` |
| Early life malicious activity | Newly created agent immediately exhibited multiple suspicious behavior patterns, acting like an attacker. | `earlyLifeMaliciousActivity` |
| Microsoft Entra directory reconnaissance | Agent performed suspicious reconnaissance or high-risk directory operations. | `entraDirectoryReconnaissance` |
| Failed access attempt | Agent attempted and failed to access resources for which it isn't authorized. This detection can indicate an attacker is attempting to replay an agent's token against an unauthorized resource. | `failedAccessAttempt` |
| Microsoft Entra threat intelligence | Microsoft identified activity that is consistent with known attack patterns based on its internal and external threat intelligence sources. | `threatIntelligenceAccount` |
| Sign-in spike | Agent made a higher number of sign-ins compared to its usual sign-in frequency. This spike can be an indicator that an attacker is using automation or a toolkit. | `signInSpike` |
| Suspicious credential usage | This detection flags when new credentials are added to agent blueprints and then actually used. | `suspiciousCredentialUsage` |
| Unfamiliar resource access | Agent targeted resources that it doesn't usually access. This detection can mean that an attacker is trying to access sensitive resources beyond the agent's intended purpose. | `unfamiliarResourceAccess` |

To avoid false positives, Microsoft Entra ID Protection runs a learning mode period that suppresses behavioral alerts for agents with insufficient activity history, except for the Early life malicious activity detection, which can still fire during that time.

## View the report

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a Security Reader.
1. Browse to **ID Protection** > **Risky agents**.
1. Filter and sort agents by risk level or risk state.

Select an agent to view its overall risk, exposure, blast radius, runtime risk, and supporting evidence.

## Investigate risk

[!INCLUDE [dynamic-agent-risk-investigate](~/includes/dynamic-agent-risk-investigate.md)]

## Risk-based Conditional Access for agents

Use [Conditional Access for agents](../identity/conditional-access/agent-id.md) to block agent access based on overall risk. Start with the [agent risk policy template](https://aka.ms/CreateAgentRiskPolicy).

Existing policies now evaluate compounded Dynamic agent risk, so more agents might meet their thresholds. Review results in report-only mode before enforcing policies.

## Microsoft Graph and export

Use the [Microsoft Graph ID Protection APIs](/graph/api/resources/identityprotection-overview):

- [`/identityProtection/riskyAgents`](/graph/api/riskyagent-list?view=graph-rest-beta&preserve-view=true): Query Dynamic agent risk.
- [`/identityProtection/agentRiskDetections`](/graph/api/identityprotectionroot-list-agentriskdetections?view=graph-rest-beta&preserve-view=true): Query Microsoft Entra ID Protection runtime detections.

Configure [diagnostic settings](howto-export-risk-data.md) to export `RiskyAgents` and `AgentRiskEvents` data to Log Analytics, a storage account, an event hub, or a partner SIEM.

> [!NOTE]
> Some details on dynamic agent risk are not included in these endpoints or tables.

## Related content

- [Observability in Microsoft Agent 365](/microsoft-agent-365/admin/monitor-agents).
- [Understand AI agent risk in Microsoft Defender](/defender-xdr/security-for-ai/ai-agent-risk-assessment).
- [Monitoring agents with Insider Risk Management](/purview/insider-risk-management-monitoring-agents).
- [Manage agent identities in your organization](../agent-id/manage-agent-identities-admin.md).
- [Conditional Access for agents](../identity/conditional-access/agent-id.md).
