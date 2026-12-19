---
title: Include file
description: Include file
author: dhanyahk
ms.author: dhanyahk
manager: teeearls
ms.service: entra-id
ms.subservice: hybrid-cloud-sync
ms.topic: include
ms.date: 12/15/2026
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1033
---

Supported password resets and changes write back to AD for both provisioning flows, with the differences shown in the matrix. For UPAD, an end user's forced password change is supported after an administrator reset, and an administrator's forced change of their own password is supported after a reset. Forced password changes solely at first sign-in or due to password expiration aren't supported for UPAD.

| **Password operation and where it happens** | **AD-managed users synced to Microsoft Entra ID** | **Cloud-managed users provisioned to AD (UPAD, preview)** |
| --- | --- | --- |
| End user resets their own password in the **self-service password reset (SSPR) portal**. | Supported | Supported |
| End user voluntarily changes their password in **My Account / My Sign-ins**. | Supported | Supported |
| End user completes a **forced password change** at **Microsoft Entra sign-in**: at first sign-in, after an administrator reset, or when the password expires. | Supported | **Supported (after an administrator reset)** |
| Administrator resets their own password in the **SSPR portal**. | Supported | Supported |
| Administrator voluntarily changes their own password in **My Account / My Sign-ins**. | Supported | Supported |
| Administrator completes a **forced change of their own password** at **Microsoft Entra sign-in**: at first sign-in, after a reset, or when the password expires. | Supported | **Supported (after a reset)** |
| Administrator resets an end user's password in the **Microsoft Entra admin center**. | Supported | Supported |
| Administrator resets an end user's password through **Microsoft Graph**. | Supported | Supported |
| End user resets their own password through **PowerShell or Microsoft Graph**. | Not supported | Supported |
| Administrator resets an end user's password through **PowerShell**. | Not supported | Supported |
| Administrator resets an end user's password in the **Microsoft 365 admin center**. | Not supported | N/A |
| Administrator resets their own or another administrator's password with the **administrator password-reset tool**. | Not supported | N/A |

Operation support doesn't grant permission to reset an account's password. The caller must meet the selected interface's authorization requirements, and the password operation must succeed before writeback can occur. Password writeback must be enabled, and the UPAD user's AD account must exist. An SSPR reset also requires the user to meet SSPR requirements; those requirements don't apply to other supported UPAD password operations.
