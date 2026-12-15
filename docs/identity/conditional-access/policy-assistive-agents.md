---
title: Secure assistive agents with Conditional Access (preview)
description: Configure Microsoft Entra Conditional Access policies for supported assistive agents acting on behalf of users without unnecessarily restricting direct user access.
author: gracenagy
ms.author: gracenagy
ms.topic: how-to
ms.date: 12/10/2026
ms.custom: msecd-doc-authoring-1033
ai-usage: ai-generated
#customer intent: As an identity and security administrator, I want to target agent-mediated access in my user policies so that I can apply additional protections without unnecessarily restricting users' direct access.
---

# Secure assistive agents with Microsoft Entra Conditional Access (preview)

Use Microsoft Entra Conditional Access to control agent access to enterprise resources without unnecessarily restricting users. You can target agent-mediated access in user policies and apply additional protections compared with direct access. This article shows how to configure a risk-based policy that blocks access through a supported high-risk assistive agent.

Assistive agents act on behalf of users, using the user's delegated identity and permissions to access resources. Agents running locally or in the cloud can use this access model. The user remains the policy subject, unlike access through an agent's own identity or agent user account. The authentication requirements described in this article apply to local assistive agents on Windows.

Assistive-agent policies add a layer of protection and more precise scoping to your existing user-based Conditional Access policies. For example, a user's access can remain subject to a compliant-device requirement while an additional policy blocks access through a high-risk assistive agent. The user can continue accessing the resource directly if they satisfy the applicable user policies.

> [!NOTE]
> Assistive-agent protections in Microsoft Entra Conditional Access are in preview.

## Prerequisites

- One of the following license plans:
    - Microsoft 365 E7, which includes Agent 365 and Microsoft Entra Suite, to protect access for both users and agents.
    - Microsoft Agent 365, paired with:
        - Microsoft Entra ID P1 or Microsoft 365 E3 for Conditional Access.
        - Microsoft Entra ID P2 or Microsoft 365 E5 when using agent risk-based Conditional Access.
- At least the [Conditional Access Administrator](../role-based-access-control/permissions-reference.md#conditional-access-administrator) role.

For local assistive agents on Windows, also review:

- **Agent identification:** Review how agent discovery relates to identity assignment in [Agent Registry convergence with Microsoft Agent 365](../../agent-id/agent-registry-convergence.md).
- **Endpoint setup:** Meet the discovery and endpoint prerequisites in [Discover local AI agents with Microsoft Defender for Endpoint](/defender-endpoint/discover-local-ai-agents#prerequisites). That guidance covers supported operating systems and Defender versions.
- **Dynamic Agent Risk:** To use [Dynamic agent risk](../../id-protection/concept-risky-agents.md) in risk-based policies for agents,
    - Microsoft 365 E7 is required
    - Enable [AI agent runtime protection with Microsoft Defender for Endpoint (preview)](/defender-endpoint/ai-agent-runtime-protection-overview). It detects malicious prompts and risky actions, which contributes to [Dynamic agent risk](../../id-protection/concept-risky-agents.md) for local agents on Windows. 

## Supported scenarios and limitations

To understand when policies target a human user, an agent identity, or an agent user account, see [Agent access patterns](agent-id.md#agent-access-patterns).

### Local assistive-agent authentication with WAM

Web Account Manager (WAM) is a Windows component that acts as an authentication broker. For the supported local assistive-agent scenario, WAM passes the agent identity to Microsoft Entra during authentication. For background, see [Web Account Manager](../../identity-platform/scenario-desktop-acquire-token-wam.md).

Using WAM alone doesn't establish coverage. For an assistive-agent policy to block a local agent's request:

- The agent must meet the identification requirements and receive an Agent ID. Discovery alone isn't sufficient.
- The agent identity must be associated with the authenticating process.
- The authentication request must use WAM and carry the agent identity to Microsoft Entra.
- An enforcing policy or rule must apply to the human user, target resource, and relevant assistive-agent conditions.

For an example of the WAM sign-in experience on Windows, see [Sign in with WAM using Azure CLI](/cli/azure/authenticate-azure-cli-interactively#sign-in-with-web-account-manager-wam-on-windows).

### Unsupported local authentication paths

> [!IMPORTANT]
> For local assistive agents on Windows, agent identity is available to assistive-agent conditions only through the supported WAM authentication path. Device code flow and browser-based single sign-on (SSO) don't provide that agent identity context. Configuring an assistive-agent policy doesn't force an agent to use WAM or make assistive-agent conditions apply to other authentication methods.
>
> If agent identity isn't available and assistive-agent conditions don't apply, applicable user-based Conditional Access policies continue to govern the request.

Keep existing user-based Conditional Access policies in place, and use assistive-agent policies to apply additional controls to supported agent-mediated access.

Audit existing device code flow usage and block it where it isn't required. For policy configuration, secured exceptions, and rollout guidance, see [Device code flow policies](policy-block-authentication-flows.md#device-code-flow-policies). Blocking device code flow is a separate control. It doesn't make those requests eligible for assistive-agent conditions or address the browser SSO limitation.

## Block high-risk assistive-agent access

Use dynamic agent risk to restrict the agent-mediated interaction without automatically blocking the user's direct access. Agent risk is distinct from user risk and sign-in risk: an agent can have high risk even when the user's risk hasn't changed.

For background on risk assessment, supported agent types, and risk detections, see [Dynamic agent risk](../../id-protection/concept-risky-agents.md).

The following examples express the same policy intent through a traditional Conditional Access policy and through Policy Plans. Keep the policy scoped to human users, the intended resource, and recognized assistive-agent access.

### Configure a traditional Conditional Access policy

Create a user-scoped policy that blocks supported assistive-agent access when the agent has high risk. Use it alongside your existing user policies, without removing or weakening those policies.

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a **Conditional Access Administrator**.
1. Open Conditional Access policy creation and create a user-scoped policy. Give it a descriptive name, such as *Block high-risk assistive-agent access*.
1. Under **Users, agents or workload identities**, configure the users and groups in scope.
1. Under **Assistive agent protections (Preview)**, set **Configure** to **Yes**.
1. Under **Target resources**, configure the resources in scope.
1. Under **Conditions**, configure **Agent risk (Preview)** and select **High**.
1. Under **Grant**, select **Block access**.
1. Set **Enable policy** to **Report-only** and create the policy.

A report-only policy doesn't enforce its Block control. Review its effect on the supported access path before enabling enforcement.

### Configure the assistive-agent rule in Policy Plans

For background on shared conditions and rules, see [What are Conditional Access policy plans?](concept-conditional-access-policy-plans.md).

Use the assistive-agent rule in the AI Agents template to express the same user-scoped restriction. Review shared conditions and individual rule state; the presence of a template doesn't establish that a rule is enforcing.

For the general setup procedure, including exclusions and rule states, see [Create a policy plan from a template](how-to-create-conditional-access-policy-plan.md#create-a-policy-plan-from-a-template).

1. Open **Policy Plans** > **Create From Template** > **AI Agents**.
1. Locate the **Block high risk assistive agents** rule.
1. Review the included users and applications so the intended users and resources are in scope.
1. Review the **Assistive Agents** condition and confirm that assistive agents are selected.
1. Review the shared **Agent risk** condition and confirm that it selects **High**.
1. Confirm that the control is **Block**.
1. Set the rule's state to **Report-only**. Review sign-in logs and impact before switching the status to **On.** 

The assistive-agent rule retains the human user as the subject. Rules for agent identities and agent users protect different access patterns; don't enable them as a substitute for configuring assistive-agent scope.

Blocking a new token request doesn't establish immediate termination of existing tokens, sessions, or downstream actions. If access continues, check whether the request used an existing token, whether agent context reached Microsoft Entra, and whether the relevant policy or rule was enforcing.

## Related content

- [Conditional Access for agents](agent-id.md)
- [Secure autonomous agents with Conditional Access](policy-autonomous-agents.md)
- [Secure agent users with Conditional Access](policy-agent-user.md)
