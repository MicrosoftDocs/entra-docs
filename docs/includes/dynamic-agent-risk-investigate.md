---
author: ebasseri
ms.author: etbasser
ms.topic: include
ms.date: 12/06/2026
ai-usage: ai-assisted
---

1. **Prioritize agents to investigate:** Start with high-risk agents.
1. **Investigate exposure risk and blast radius:**
    1. In **Microsoft Defender** > **Assets** > **AI Agents**, select an agent.
    1. Open the contributing findings, then follow links to Microsoft Defender for full details and a map of what the agent can reach. Work through recommendations with the agent's owner.
1. **Investigate runtime risk:** If runtime activity drives the risk level, you can investigate in Microsoft Defender XDR or Microsoft Entra ID Protection.
1. **Contain and mitigate:**
    1. In **Microsoft Entra ID Protection** > **Risky Agents**, select one or more agents.
    1. **Confirm compromise** to mark the agent as compromised and raise overall risk to **High** pending resolution.
    1. **Disable** the agent if you want to temporarily block all its sign-ins.
1. **Remediate:**
    1. In **Microsoft Entra ID Protection** > **Risky Agents**, select one or more agents.
    1. **Dismiss risk** clears all risk for the agent. Similar runtime risk can be flagged again, but exposure risk indicators won't be flagged again.
    1. **Confirm safe** clears risk after a false-positive finding and helps prevent similar false positives.
