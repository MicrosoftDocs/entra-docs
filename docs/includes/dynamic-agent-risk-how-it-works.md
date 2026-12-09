---
author: ebasseri
ms.author: etbasser
ms.topic: include
ms.date: 12/09/2026
ai-usage: ai-assisted
---

Dynamic agent risk continuously assesses an agent's exposure, blast radius, and runtime activity using signals from Microsoft Defender, Microsoft Purview, and Microsoft Entra ID, and combines them into one overall risk level. You can view this report in the Microsoft Entra admin center, Microsoft Defender, Microsoft Purview, and Microsoft Agent 365. Each dimension answers a different question about the agent's risk:

| Dimension | What it assesses |
| ----- | --- |
| Exposure risk | How susceptible the agent is to attack, based on its configuration, authentication requirements, instructions, and guardrails. Findings appear as exposure indicators, each with a recommendation for how to fix it. |
| Blast radius | The potential impact if the agent is compromised, based on the identities, tools, data, connected systems, and agents it can reach, and the device it runs on for local agents. |
| Runtime risk | Security alerts and detections associated with the agent's activity. |

Think of a house. Exposure risk is an unlocked door. Blast radius is what's inside. Runtime risk is someone trying the handle.

For supported agent types, Dynamic agent risk combines these three dimensions into an overall level of low, medium, or high.

Exposure risk looks at the agent's configuration, such as who can use it, whether it requires authentication, and how autonomously it acts. When a configuration condition is confirmed, it becomes an exposure indicator that helps explain the risk level. For example, an agent that runs on a trigger and uses tools that make decisions on its behalf is flagged as running with high autonomy. Each indicator is weighted by the inherent risk of its condition, and the indicators add up to a starting point, so no single indicator sets the level.

Exposure also produces recommendations, such as adding human approval for impactful actions. Each recommendation has its own level, is attached to the indicators it addresses, and adds weight when those conditions combine into a risky pattern. Fixing an indicator removes its whole contribution, while fixing only another part of a combination removes just the extra weight.

Blast radius maps what an attacker could reach if the agent were compromised, including its identities, tools, data, resources, and connected agents, and for a local agent, the device it runs on. It also uses indicators, such as an agent running on a device that Microsoft Defender for Endpoint identifies as critical.

Runtime risk reflects potentially malicious activity, based on alerts and detections from across the three products. It provides evidence of possible exploitation of a weakness identified through exposure assessment, which adds confidence and urgency to an investigation. It can also reveal exposure and blast radius that configuration alone doesn't show, so runtime data feeds back into those dimensions.

An alert counts more when it lines up with a weakness the agent already has. Repeats of the same alert don't stack, and detections that have proven more reliable carry more weight. Blast radius then determines the potential impact. Risk signals help prioritize investigation; they aren't definitive proof of compromise.

Risk follows an agent through its lifecycle. When an agent is created, Dynamic agent risk evaluates its configuration and access to establish exposure risk and blast radius, and it recalculates them as the agent changes. Configuration and access changes are picked up a few times a day. A newly created agent might still be under assessment and not yet appear in every report.

Once the agent is active, Microsoft Defender, Microsoft Purview, and Microsoft Entra ID Protection monitor it for runtime risk where supported. As overall risk changes, any enabled risk-based Conditional Access policy evaluates the new level and can block agents that reach its threshold. Reaching high overall risk requires medium or high runtime risk, or an administrator's confirmation of compromise. Exposure and blast radius alone cap an agent at medium, which lets you fix a risky setup before anyone attacks it and keeps these agents from being blocked by policies that target high risk.

Review agents in priority order, starting with high-risk agents. Microsoft Defender, Microsoft Entra, Microsoft Purview, and Microsoft Agent 365 show the available risk dimensions for supported agent types, so you can start in the portal you work in.

Runtime risk calls for investigation in Microsoft Defender XDR or Microsoft Entra ID Protection. Exposure risk calls for working through the agent's recommendations with its owner. Blast radius calls for removing access, tools, and connections the agent doesn't need. In the Microsoft Entra admin center, administrators can confirm compromise, disable the agent, dismiss the risk, or confirm that the agent is safe.

Over time, an alert's effect on risk fades, and alerts that have been resolved fade faster than open ones, depending on how they are classified. If nothing new happens, the agent settles back to the level that its setup and reach justify. An alert from weeks ago doesn't keep an agent at high risk indefinitely. If the weakness behind it remains, exposure risk keeps the agent on your review list, and if the activity returns, the level rises again within minutes.

Dynamic agent risk assessment is supported for the following:

| **Agent type** | **What risk is assessed** |
| -- | ------- |
| Agents that act under their own identity (e.g., agents built with Microsoft Foundry or Copilot Studio) | ✅ Overall risk<br>✅ Exposure risk<br>✅ Runtime risk<br>✅ Blast radius |
| Local agents running on Windows devices | For each instance of the agent:<br>✅ Overall risk<br>✅ Exposure risk<br>✅ Runtime risk<br>✅ Blast radius |
| Agents that act on behalf of a user (e.g., agents built with Agent Builder in Microsoft 365 Copilot, SharePoint agents, and agents built with Microsoft 365 Agents Toolkit) | ❌ Overall risk<br>✅ Exposure risk<br>❌ Runtime risk<br>✅ Blast radius |
| Cloud agents running outside of the Microsoft cloud | Not supported |
| Local agents running on non-Windows devices | ❌ Overall risk<br>✅ Exposure risk<br>❌ Runtime risk<br>✅ Blast radius |
