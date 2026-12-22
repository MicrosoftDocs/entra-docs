---
title: Microsoft Entra private network connector for Linux version release notes
description: Review Linux releases of the Microsoft Entra private network connector, including preview availability, deployment changes, and upgrade guidance.
ms.topic: reference
ms.date: 12/22/2026
ms.reviewer: katabish
ai-usage: ai-generated
# Customer intent: As an administrator, I want to review Linux connector releases so that I can plan deployments and upgrades.
---

# Microsoft Entra private network connector for Linux: version release history

This article lists the Linux container releases of the Microsoft Entra private network connector for Microsoft Entra Private Access. For the Windows connector, see [Windows connector version release history](reference-version-history.md).

> [!NOTE]
> The Linux connector is in preview. This information relates to a prerelease product that might be substantially modified before release. Microsoft makes no warranties, expressed or implied, with respect to the information provided here. For more information, see the [Microsoft Entra preview terms](https://azure.microsoft.com/support/legal/preview-supplemental-terms/).

Download the Linux connector package from **Global Secure Access** > **Connect** > **Connectors** in the [Microsoft Entra admin center](https://entra.microsoft.com/). Linux connectors use a separate package and manual upgrade script, not the Windows connector updater service.

For prerequisites, deployment, verification, and recovery instructions, see [Configure Linux connectors](how-to-configure-linux-connectors.md).

## Version 1.5.5195.0

### Release status

Preview. Available as a downloadable Linux connector package. This version replaces the retired private preview version 1.5.5093.0. Use the updated package for new deployments and upgrade existing private preview connectors.

### New features and improvements

- **Registration compatibility:** Supports registration through the perimeter-protected registration service.
- **Persistent host logging:** Uses a dedicated `systemd-journald` namespace to retain logs across container recreation. Existing Docker log history isn't migrated.
- **Simpler upgrades:** Coordinates image acquisition, in-place upgrade, and persistent journal configuration while preserving connector identity, registration, certificates, customer settings, container name, and Compose project. Skips container recreation when the selected effective configuration already matches.
- **Simpler deployment:** Provides `deploy-linux-connector-all-in-one.sh` as the entry point for image acquisition, version-matched tool extraction, host preparation, registration, logging configuration, and startup. Application creation and permission configuration remain a separate administrator step.
- **Support diagnostics:** Provides optional support-assisted diagnostics separately from normal deployment.

### Required action

New connector registrations require the updated connector. Version 1.5.5093.0 can no longer complete registration after the registration-service security change.

Existing registered, running connectors aren't affected by this registration-service change. Upgrade them in place with `upgrade-linux-connector-all-in-one.sh`; don't register them again.

Container recreation briefly interrupts traffic on that connector. Upgrade redundant connectors one at a time and verify each connector before proceeding. See [Upgrade a Linux connector](how-to-configure-linux-connectors.md#upgrade-a-connector).

## Related content

- [Configure Linux connectors](how-to-configure-linux-connectors.md)
- [Microsoft Entra private network connectors](concept-connectors.md)
- [Windows connector version release history](reference-version-history.md)
