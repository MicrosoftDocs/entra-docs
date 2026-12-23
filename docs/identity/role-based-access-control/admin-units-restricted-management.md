---
title: Restricted management administrative units in Microsoft Entra ID
description: Use restricted management administrative units for more sensitive resources in Microsoft Entra ID.
ms.service: entra-id
ms.topic: concept-article
ms.subservice: role-based-access-control
ms.date: 12/23/2026
ms.custom: oldportal, it-pro;, sfi-ga-nochange
ai-usage: ai-assisted
---


# Restricted management administrative units in Microsoft Entra ID

Organizations have resources that need strict security, like the CEO's user account. Currently, a Helpdesk Administrator can potentially gain access to a CEO's account by resetting its password, and a tenant-level Groups Administrator can add users to security groups with financial data access on SharePoint.


Restricted management administrative units allow you to protect specific objects in your tenant from modification by anyone other than a specific set of people that you designate. This allows you to meet security or compliance requirements without having to remove tenant-level role assignments from your administrators.

## Why use restricted management administrative units?

Here are some reasons why you might use restricted management administrative units to help manage access in your tenant.

- **Protect your executive accounts and their devices**

    You want to protect your C-level executive accounts and their devices from Helpdesk Administrators who would otherwise be able to reset their passwords or access BitLocker recovery keys. You can add your C-level user accounts to a restricted management administrative unit and enable a specific trusted set of administrators who can reset their passwords and access BitLocker recovery keys when needed.

- **Implement compliance control to only local administrators**

    You want to implement a compliance control to ensure that certain resources can only be managed by administrators in a specific country/region. You can add those resources in a restricted management administrative unit and assign local administrators to manage those objects. Even Global Administrators won't be allowed to modify the objects unless they assign themselves explicitly to a role scoped to the restricted management administrative unit (which is an auditable event).

- **Restrict management of sensitive security groups to specific administrators**

    You're using security groups to control access to sensitive applications in your organization, and you don't want to allow your tenant-scoped administrators who can modify groups to be able to control who can access the applications. You can add those security groups to a restricted management administrative unit and then be sure that only the specific administrators you assign can manage them.

## Example scenario

The following diagram shows an example executive restricted management administrative unit (shown in the purple box) with objects that can only be modified by executive support. Tenant-level administrators and local administrators cannot modify the objects in the Executive administrative unit.

:::image type="content" source="./media/admin-units-restricted-management/admin-unit-restricted.png" alt-text="Diagram of an example executive restricted management administrative unit with objects that can only be modified by executive support." lightbox="./media/admin-units-restricted-management/admin-unit-restricted.png":::

> [!NOTE]
> Placing objects in a restricted management administrative unit severely restricts who can make changes to the objects. This restriction can cause existing workflows to break.

## What objects can be members?

Here are the objects that can be members of restricted management administrative units.

| Microsoft Entra object type | Administrative unit | Restricted management administrative unit |
| --- | :---: | :---: |
| Users | Yes | Yes |
| Devices | Yes | Yes |
| Groups (Security) | Yes | Yes |
| Groups (Microsoft 365) | Yes | No |
| Groups (Mail enabled security) | Yes | No |
| Groups (Distribution) | Yes | No |

## What types of operations are blocked?

For administrators not explicitly assigned at the restricted management administrative unit scope, operations that directly modify the Microsoft Entra properties of objects in restricted management administrative units are blocked, whereas operations on related objects in Microsoft 365 services aren't affected.

| Operation type | Blocked | Allowed |
| --- | :---: | :---: |
| Read standard properties like user principal name, user photo |  | :white_check_mark: |
| Modify any Microsoft Entra properties of the user, group, or device | :x: |  |
| Delete the user, group, or device | :x: |  |
| Update password for a user | :x: |  |
| Modify owners or members of the group in the restricted management administrative unit | :x: |  |
| Add users, groups, or devices in a restricted management administrative unit to groups in Microsoft Entra ID |  | :white_check_mark: |
| Modify email and mailbox settings in Exchange for the user in the restricted management administrative unit |  | :white_check_mark: |
| Apply policies to a device in a restricted management administrative unit using Intune |  | :white_check_mark: |
| Add or remove a group as a site owner in SharePoint |  | :white_check_mark: |
| Assign licenses and update the usage location of users in a restricted management administrative unit |  | :white_check_mark: |

> [!IMPORTANT]
> Certain Microsoft first-party applications, including the cross-tenant synchronization service, are exempt from restricted management administrative unit checks in app-only flows. Authorized operations by these applications can include deleting protected users and changing the membership of protected groups. For details, see [Microsoft first-party application exceptions](#microsoft-first-party-application-exceptions).

## Who can modify objects?

Administrators must have an explicit assignment at the scope of a restricted management administrative unit to change the Microsoft Entra properties of objects in the restricted management administrative unit. For application access, see [Programmability](#programmability).

| Role | Scope | Blocked | Allowed |
| --- | --- | :---: | :---: |
| Global Administrator | Tenant | :x: |  |
| Privileged Role Administrator | Tenant | :x: |
| Groups Administrator, User Administrator, or other roles | Resource | :x: |  |
| Owners of groups or devices added to restricted management administrative units |  | :x: |  |
| Built-in or custom role | Tenant | :x: |  |
| [Roles that can be assigned with administrative unit scope](manage-roles-portal.md#roles-that-can-be-assigned-with-administrative-unit-scope) | Restricted management administrative unit |  | :white_check_mark: |
| [Roles that can be assigned with administrative unit scope](manage-roles-portal.md#roles-that-can-be-assigned-with-administrative-unit-scope) | Another restricted management administrative unit of which the object is a member |  | :white_check_mark: |
| [Roles that can be assigned with administrative unit scope](manage-roles-portal.md#roles-that-can-be-assigned-with-administrative-unit-scope) | Another regular administrative unit of which the object is a member | :x: |  |

If an administrator with tenant scope attempts to modify an object in a restricted management administrative unit, they will see messages similar to the following:

`This user is a member of a restricted management administrative unit. Management rights are limited to administrators scoped on that administrative unit.`

`This group is a member of restricted management administrative unit. Management rights are limited to administrators scoped on that administrative unit.`

For users and devices, this message appears on the **Overview** page. For groups, this message appears on the **Members** page.

:::image type="content" source="./media/admin-units-restricted-management/user-restricted-message.png" alt-text="Screenshot of a message that indicates that user is a member of a restricted management administrative unit and management rights are limited." lightbox="./media/admin-units-restricted-management/user-restricted-message.png":::

## Who can manage restricted management administrative units?

The following roles at tenant scope **cannot** modify objects in restricted management administrative units, but they **can** manage the restricted management administrative units themselves.

| Role | Scope | Modify objects in restricted management administrative units | Manage restricted management administrative units |
| --- | --- | :---: | :---: |
| Global Administrator | Tenant | No | Yes |
| Privileged Role Administrator | Tenant | No | Yes |

This management includes the following tasks:

- Create or delete restricted management administrative units
- Add or remove members from a restricted management administrative units
- Assign roles or remove role assignments with restricted management administrative unit scope
- Assign roles to themselves with restricted management administrative units scope

If an administrator with restricted management administrative unit scope changes jobs or leaves the organization, to regain access, a Global Administrator or Privileged Role Administrator can assign another administrator or themselves to the restricted management administrative unit.

### Delegate membership management with a custom role

You can also delegate membership management through a custom role containing `microsoft.directory/administrativeUnits/members/update`. A user assigned this role at tenant scope can add members to or remove members from restricted management administrative units. The user doesn't need to be a Global Administrator or Privileged Role Administrator.

This permission applies to the membership of the administrative unit itself. It doesn't, by itself, grant permission to modify the protected properties of member objects or assign roles at the restricted management administrative unit scope.

For more information, see [Administrative unit permissions for Microsoft Entra custom roles](custom-administrative-unit-permissions.md).

## Audit logs

To help you track when changes are made to restricted management administrative units, these activities are recorded in the Microsoft Entra audit logs.

| Activity | Category | Details | 
| --- | --- | --- |
| Add administrative unit | AdministrativeUnit | `IsMemberManagementRestricted` = true |
| Add member to restricted management administrative unit | AdministrativeUnit |  |
| Remove member from restricted management administrative unit | AdministrativeUnit |  |
| Add member to role scoped over Restricted Management Administrative Unit | RoleManagement |  |
| Remove member from role scoped over Restricted Management Administrative Unit | RoleManagement |  |

## Limitations

Here are some of the limits and constraints for restricted management administrative units.

- The restricted management setting must be applied during administrative unit creation and can't be changed once the administrative unit is created.
- Groups and users in a restricted management administrative unit can't be managed with Microsoft Entra ID Governance features such as [Privileged Identity Management](../../id-governance/privileged-identity-management/groups-discover-groups.md), [Entitlement management](../../id-governance/entitlement-management-overview.md), [Lifecycle workflows](../../id-governance/what-are-lifecycle-workflows.md) and [Access reviews](../../id-governance/access-reviews-overview.md).
- When a group is configured to have public membership (by setting the [visibility](/graph/api/resources/group#properties) property to `Public`), users can join the group by using [self-service group membership](../users/groups-self-service-management.md). This configuration is not the default setting, and it is not recommended to configure groups in restricted management administrative units to allow for public membership. This is a temporary limitation and will be removed.
- Role-assignable groups, when added to a restricted management administrative unit, can't have their membership modified. Group owners aren't allowed to manage groups in restricted management administrative units and only Global Administrators and Privileged Role Administrators (neither of which can be assigned at administrative unit scope) can modify membership.
- Certain actions might not be possible when an object is in a restricted management administrative unit, if the required role isn't one of the roles that can be assigned at administrative unit scope. For example, a Global Administrator in a restricted management administrative unit can't have their password reset by any other administrator in the system, because there's no administrator role that can be assigned at the administrative unit scope that can reset the password of a Global Administrator. In such scenarios, the Global Administrator would need to be removed from the restricted management administrative unit first, and then have their password reset by another Global Administrator or Privileged Role Administrator.
- When deleting a restricted management administrative unit, it can take up to 30 minutes to remove all protections from the former members.
- A maximum of 100 restricted management administrative units in a tenant.

## Programmability

Applications can't modify objects in restricted management administrative units by default. Except for the Microsoft first-party application exceptions described in the following section, you must assign a Microsoft Entra role to the application at the scope of the restricted management administrative unit to grant it access to manage those objects. Assigning [Microsoft Graph application permissions](/graph/permissions-reference) alone doesn't grant access to restricted objects.

### Microsoft first-party application exceptions

Certain Microsoft first-party applications are explicitly exempt from restricted management administrative unit checks when they operate in an app-only flow, without a signed-in user. This exception is by design and doesn't apply to all Microsoft first-party applications.

The cross-tenant synchronization service, `Microsoft.Azure.SyncFabric`, is one of these applications. It can perform authorized synchronization operations, including deleting users and removing users from security groups, even when both the users and the groups are members of restricted management administrative units.

For exempt applications, standard authorization checks still apply, but an additional role assignment at the restricted management administrative unit scope isn't required. The exception doesn't grant permissions that the application doesn't otherwise have, and it doesn't change the restrictions on administrators or delegated access.

Don't rely on restricted management administrative unit membership alone to prevent changes by these services. Review your cross-tenant synchronization scope and provisioning configuration to control which users the service manages.

## License requirements

Restricted management administrative units require a Microsoft Entra ID P1 license for each administrative unit administrator, and Microsoft Entra ID Free licenses for administrative unit members. To find the right license for your requirements, see [Comparing generally available features of the Free and Premium editions](https://www.microsoft.com/security/business/identity-access-management/azure-ad-pricing).

## Next steps

- [Create, update, or delete administrative units](admin-units-manage.md)
- [Assign Microsoft Entra roles with administrative unit scope](manage-roles-portal.md#assign-roles-with-administrative-unit-scope)
- [Microsoft Entra administrative units: Troubleshooting and FAQ](admin-units-faq-troubleshoot.yml#restricted-management-administrative-units)
