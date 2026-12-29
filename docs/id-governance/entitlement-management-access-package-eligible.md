---
title: Assign eligible group membership and ownership in access packages via Privileged Identity Management for Groups
description: This how-to article describes how to assign eligible membership and ownership to a group via Privileged Identity Management in an access package.
ms.subservice: entitlement-management
ms.topic: how-to #Required; leave this attribute/value as-is
ms.date: 12/28/2026
ms.custom: msecd-doc-authoring-1034
ai-usage: ai-assisted
#Customer Intent: As an IT Administrator I want to assign eligible roles for a group within an access package.
---

# Assign eligible group membership and ownership in access packages via Privileged Identity Management for Groups

You can use access packages to provide identities with eligible membership and ownership in groups through [Privileged Identity Management (PIM) for Groups](privileged-identity-management/concept-pim-for-groups.md). Eligible group members and owners can activate their membership or ownership when needed. This article describes how to create a group, enable PIM for the group, and add eligible group membership and ownership as resource roles in an access package.

## Prerequisites

[!INCLUDE [Microsoft Entra ID Governance license](../includes/entra-entra-governance-license.md)]

## Create a group

This section walks you through creating a group to use with PIM. If you've already created the group, skip to [Make group PIM-enabled](#make-group-pim-enabled).

To create a group, you'd do the following steps:

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least an [User Administrator](~/identity/role-based-access-control/permissions-reference.md#user-administrator).

1. Browse to **Entra ID** > **Groups** > **All groups**.

1. Select **New group**.

1. Give the group a name and description and then complete the other required options:
   - **Group Type:** Security
   - **Membership type:** Select *Assigned*.
   :::image type="content" source="media/entitlement-management-access-package-eligible/create-group-eligible.png" alt-text="Picture of creating the group for the access package." lightbox="media/entitlement-management-access-package-eligible/create-group-eligible.png":::
1. Select **Create**.


<a name='enable-management-of-group-with-pim'></a>

## Make group PIM-enabled

Before you add eligible group membership or ownership to an access package, enable the group in PIM by doing either of the following:

- Add the group's first eligible member or owner directly through PIM interfaces. Follow the steps in [Assign an owner or member of a group](privileged-identity-management/groups-assign-member-owner.md#assign-an-owner-or-member-of-a-group).
- Change the group's PIM policy. Follow the steps in [Update role settings](privileged-identity-management/groups-role-settings.md#update-role-settings).

Either action automatically enables the group in PIM. For more information, see [Groups enabled in Privileged Identity Management](privileged-identity-management/concept-pim-for-groups.md#groups-enabled-in-privileged-identity-management).

## Add the resource to an access package

To add eligible group membership and ownership as resource roles in an access package, follow these steps:

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least an [Identity Governance Administrator](../identity/role-based-access-control/permissions-reference.md#identity-governance-administrator).
    > [!TIP]
    > Other least privileged roles that can complete this task include the Catalog owner and the Access package manager.
1. Browse to **ID Governance** > **Entitlement management** > **Access package**.

1. On the **Access packages** page, open the access package you want to add resource roles to.

1. In the left menu, select **Resource roles**.

1. Select **Add resource roles** to open the Add resource roles to access package page.

1. On the resource roles page, select **Groups and Teams**.

1. Select the group you want to add, and choose an eligible membership or ownership role. Select **Next**.
    :::image type="content" source="media/entitlement-management-access-package-eligible/eligible-roles-list.png" alt-text="Screenshot of eligible roles list for a group." lightbox="media/entitlement-management-access-package-eligible/eligible-roles-list.png":::
1. When you're finished filling in required **Requests** information, go to **Lifecycle**.

1. Ensure the Access Package expiration period doesn't exceed the **Expire eligible assignments after** setting in the group's PIM policy.

> [!NOTE]
> If an Access Package expiration period exceeds the "*Expire eligible assignments after*" setting in the group's PIM policy, it can cause discrepancies between Entitlement Management and Privileged Identity Management, leading to identities losing access while EM shows they're still assigned. For more information, see: [Using eligible group memberships/ownerships with Privileged Identity Management in access packages](entitlement-management-access-package-pim-reference.md).


## Next steps

- [Review access of access packages](entitlement-management-access-reviews-review-access.md)
- [Change resource roles for an access package in entitlement management](entitlement-management-access-package-resources.md)
