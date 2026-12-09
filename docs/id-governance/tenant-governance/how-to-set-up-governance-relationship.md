---
title: Set up a governance relationship
titleSuffix: Microsoft Entra ID Governance
description: Learn how to set up a governance relationship between a governing and governed tenant using the handshake process in Microsoft Entra
ms.topic: how-to
ms.date: 11/30/2026
ai-usage: ai-assisted
---

<!-- source: How to set up a governance relationship.docx -->

# Set up a governance relationship

Governance relationships enable centralized, cross-tenant administration and multitenant application management. A governance relationship is a directional relationship between two tenants: one tenant acts as the *governing tenant*, and the other acts as the *governed tenant*.

Establish a governance relationship between any two Microsoft Entra tenants by using the three-step handshake process, or the two-step handshake if tenants meet certain criteria. This article describes both options.

## Prerequisites
- You need the **Tenant Governance Administrator** role.

- Review license requirements for sending governance requests in [Microsoft Entra licensing](~/fundamentals/licensing.md#microsoft-entra-tenant-governance).

- You must create a governance policy template in the governing tenant before you initiate the handshake process.

- If you're using the three-step handshake, you must enable governance invitations in the governing tenant.

## Create a governance policy template
Before you can set up a governance relationship, you must create a governance policy template in the governing tenant. The policy template defines the type of relationship and the level of access the governing tenant has over the governed tenant. Reuse templates across distinct relationships.

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a **Tenant Governance Administrator** in the governing tenant.

1. Browse to **Tenant governance** > **Templates**.

1. Create a new policy template and configure these options as needed:

    - **Delegated administration**: Select one or more Microsoft Entra built-in roles and assign them to a role assignable security group in the governing tenant. Members of this group can use their governing tenant credentials to sign in to the governed tenant without needing an account in the governed tenant. Each group can have multiple role assignments, and each policy template can have multiple groups defined.

    - **Tenant configuration**: Add application and delegated permissions for Tenant Configuration Management. Application permissions support snapshots and monitoring; delegated permissions support configuration deployments on behalf of the signed-in administrator. For workload-specific requirements, see [Configure configuration management service permissions](how-to-set-up-permissions-tenant-monitoring.md).

    - **Multitenant application management**: Select a custom, multitenant application. The governed tenant creates a service principal with the same permissions when you establish the relationship.

    - **Relationship lifetime (Preview)**: Optionally set a whole number from 1 to 730 days. The governed tenant reviews and approves the lifetime with the request. Leaving it unset creates a non-expiring relationship. For details, see [Manage relationship expiration and renewal](how-to-manage-relationship-expiration.md).

## Set up a governance relationship using a three-step handshake
Use the three-step handshake when there's no preexisting billing signal or active relationship between the two tenants.

### Enable governance invitations in the governing tenant

Before you start the handshake, enable governance invitations in the governing tenant to receive invitations from other tenants. By default, this setting is turned off.

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a **Tenant Governance Administrator** in the governing tenant.

1. Browse to **Tenant governance** > **Settings**.

1. Enable the invitations setting to allow governance invitations. Disable this setting after you receive the invitation.

### Step 1: Send a governance invitation from the governed tenant
1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a **Tenant Governance Administrator** in the future governed tenant.

1. Browse to **Tenant governance** > **Governing tenants** > **Sent invitations**.

1. Send a governance invitation to the future governing tenant. The future governing tenant receives an email notification about the invitation.

> [!NOTE]
> Governance invitations are valid for 30 days.

### Step 2: Send a governance request from the governing tenant
1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a **Tenant Governance Administrator** in the governing tenant.

1. Browse to **Tenant governance** > **Governed tenants** > **Received invitations**.

1. Review the received governance invitation.

1. Send a governance request to the governed tenant, selecting the appropriate governance policy template. The future governed tenant receives an email notification that a request is pending.

> [!NOTE]
> Governance requests are valid for 14 days.

### Step 3: Accept the governance request in the governed tenant
1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a **Tenant Governance Administrator** in the governed tenant.

1. Browse to **Tenant governance** > **Governing tenants** > **Received requests**.

1. Select a request ID to review the governance request.

1. Accept the governance request to create the governance relationship. The governing tenant receives an email notification that you accepted the request and created the relationship.

## Set up a governance relationship using a two-step handshake
Use the two-step handshake when either of these conditions is met:

- A billing signal identifies the target tenant as a related tenant.

- There's an existing, active governance relationship between the two tenants, and you're seeking to establish another relationship between them.

### Step 1: Send a governance request from the governing tenant
1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a **Tenant Governance Administrator** in the governing tenant.

1. Browse to **Tenant governance** > **Governed tenants** > **Send governance request**.

1. Send a governance request to the governed tenant, selecting the appropriate governance policy template.

> [!NOTE]
> Governance requests are valid for 14 days.

### Step 2: Accept the governance request in the governed tenant
1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a **Tenant Governance Administrator** in the governed tenant.

1. Browse to **Tenant governance** > **Governing tenants** > **Received requests**.

1. Review the governance request.

1. Accept the governance request to create the governance relationship.

## Verify the governance relationship
When you successfully create a governance relationship, Tenant Governance provisions these resources:

- A governance relationship object in both the governing and governed tenants.

- In the governed tenant:

    - If you configured delegated administration, Tenant Governance updates the partner-specific configuration for cross-tenant access and creates cross-tenant role assignments.

    - If you configured multitenant application management, Tenant Governance creates the corresponding service principal and its permissions.

## Related content
- [Manage relationship expiration and renewal](how-to-manage-relationship-expiration.md)

- [Set up multi-tier governance relationships](how-to-set-up-multi-tier-governance.md)

- [Update a governance relationship](how-to-update-governance-relationship.md)

- [Terminate a governance relationship](how-to-terminate-governance-relationship.md)

- [Use delegated administration](how-to-delegated-administration.md)
