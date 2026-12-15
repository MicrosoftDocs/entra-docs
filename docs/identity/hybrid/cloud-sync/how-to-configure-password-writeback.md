---
title: Microsoft Entra UPAD password writeback (Preview)
description: Configure and validate password writeback for cloud-managed Microsoft Entra ID users provisioned to AD so they can access password-based applications.
author: dhanyahk
ms.author: dhanyahk
ms.service: entra-id
ms.subservice: hybrid-cloud-sync
ms.topic: how-to
ms.date: 12/11/2026
ms.custom: msecd-doc-authoring-1033
ai-usage: ai-generated
#customer intent: As a hybrid identity administrator, I want to configure password writeback for cloud-managed users provisioned to AD so that they can access applications that require an AD password.
---

# Configure password writeback for Microsoft Entra ID users provisioned to AD (preview)

Configure password writeback for cloud-managed users provisioned from Microsoft Entra ID to on-premises Active Directory Domain Services (AD DS) through Microsoft Entra Cloud Sync. These users can then access applications that require an AD password, such as Lightweight Directory Access Protocol (LDAP) bind applications.

This article covers the user provisioning to Active Directory (UPAD) flow. Microsoft Entra ID manages the users, and Cloud Sync provisions their accounts to AD. This differs from the flow where AD manages users and synchronizes them to Microsoft Entra ID. In both flows, self-service password reset (SSPR) handles password writeback for supported resets and changes in Microsoft Entra ID, separately from user provisioning.

Use protected LDAP connections, such as LDAP over TLS (LDAPS), for password-based binds. Password writeback and user provisioning don't themselves enforce Microsoft Entra multifactor authentication (MFA) or Conditional Access on direct LDAP binds. Continue to use passwordless authentication where the application supports it.

> [!IMPORTANT]
> In the current UPAD experience, users who are provisioned to AD and can't access on-premises resources that require their AD password need to complete a supported password reset or change. With password writeback enabled, the operation writes the new password from Microsoft Entra ID to the provisioned AD account. Users then retry access with the new password. Provisioning the AD account alone doesn't synchronize its password. If access still fails, investigate the application's authentication and authorization requirements.

## Prerequisites

Before you configure password writeback:

- Complete the [prerequisites for provisioning to AD](how-to-prerequisites-provision-entra-to-active-directory.md), including licensing and service account permissions.
- Use provisioning agent build version [1.1.2334.0](reference-version-history.md#1123340) or later.
- Complete the [common Cloud Sync password writeback prerequisites](../../authentication/tutorial-enable-cloud-sync-sspr-writeback.md#prerequisites) for the Microsoft Entra ID to AD flow. Enabling SSPR and registering users for SSPR aren't prerequisites for UPAD password writeback.
- [Configure provisioning to AD](how-to-configure-entra-to-active-directory.md), then [test and enable provisioning](how-to-test-and-enable-provisioning-entra-to-active-directory.md). Confirm that the AD accounts exist before you validate password writeback.

> [!NOTE]
> In UPAD, password writeback is configured at the tenant level, not per user. When enabled, it applies to users provisioned to AD; provisioning scoping filters don't provide a per-user password writeback setting.

If you use staged rollout for cloud authentication, check [password writeback support during staged rollout](how-provisioning-to-active-directory-works.md#password-writeback).

## Enable password writeback

UPAD uses the common Cloud Sync password writeback enablement procedure. The same procedure also applies to AD-managed users synchronized to Microsoft Entra ID.

To enable password writeback for your provisioned users:

1. Verify the [Cloud Sync service account permissions for password writeback](../../authentication/tutorial-enable-cloud-sync-sspr-writeback.md#configure-microsoft-entra-cloud-sync-service-account-permissions). Permissions to create and update user objects don't replace password writeback permissions.
1. Follow the common procedure to [enable password writeback in SSPR](../../authentication/tutorial-enable-cloud-sync-sspr-writeback.md#enable-password-writeback-in-sspr). The **Write back passwords with Microsoft Entra Connect cloud sync** checkbox is required for UPAD; it isn't optional.

## Supported password operations

Password writeback updates the provisioned AD account when a supported password reset or change succeeds in Microsoft Entra ID. UPAD supports voluntary password changes in **My Account / My Sign-ins**. An end user's forced password change is supported after an administrator reset, and an administrator's forced change of their own password is supported after a reset. Don't assume that a forced change solely at first sign-in or password expiration is supported. For support by operation and interface, see the [password operation support matrix](../../authentication/tutorial-enable-cloud-sync-sspr-writeback.md#password-operation-support-matrix).

The **Reset password** flow in SSPR is one validation and recovery option when SSPR is configured for the user. You can also use another supported password operation, such as an administrator reset in the Microsoft Entra admin center.

## Validate password writeback

Successful user provisioning alone doesn't verify password writeback. Validate the password flow after provisioning:

1. Choose a test user whose AD account was successfully provisioned from Microsoft Entra ID.
1. Complete a supported password operation, such as an administrator reset in the Microsoft Entra admin center. If the reset requires a password change at next sign-in, have the test user complete that change.
1. Have the test user sign in to the password-based application with their AD account and new password. Verify authentication as well as group-based authorization.

If validation fails, confirm that the AD account was provisioned successfully, password writeback is enabled, and the selected password operation succeeded. If you use an SSPR reset, also check the user's SSPR configuration. Then review [Cloud Sync password writeback troubleshooting](../../authentication/tutorial-enable-cloud-sync-sspr-writeback.md#troubleshooting).

For Kerberos applications that support passwordless authentication, users can continue to use [cloud Kerberos trust](tutorial-users-groups-provisioning-walkthrough.md#how-cloud-managed-users-sign-in-to-the-application).

## Disable password writeback

- To disable password writeback, follow the [common password writeback cleanup procedure](../../authentication/tutorial-enable-cloud-sync-sspr-writeback.md#clean-up-resources).

## Related content

- [Overview of Microsoft Entra ID to AD provisioning](overview-provision-entra-id-to-active-directory.md)
- [How provisioning to AD works](how-provisioning-to-active-directory-works.md)
