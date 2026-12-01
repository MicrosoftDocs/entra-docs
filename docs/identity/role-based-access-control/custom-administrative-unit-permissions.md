---
title: Administrative unit permissions for Microsoft Entra custom roles
description: Learn which administrative unit permissions you can use in Microsoft Entra custom roles, including permissions to manage restricted management administrative unit membership.
ms.topic: reference
ms.date: 11/30/2026
ai-usage: ai-generated
---

# Administrative unit permissions for Microsoft Entra custom roles

Administrative unit permissions let you delegate management of administrative units in Microsoft Entra ID through custom roles. These permissions manage administrative units themselves, rather than the properties of the users, groups, or devices that belong to them.

This article lists administrative unit permissions you can include in custom role definitions. For information about creating custom roles, see [Create a custom role in Microsoft Entra ID](custom-create.md).

## License requirements

Using custom roles requires Microsoft Entra ID P1 licenses. For more information, see [License requirements for administrative units](administrative-units.md#license-requirements).

## Available permissions

The following permissions are available for custom roles.

| Permission | Description |
| --- | --- |
| microsoft.directory/administrativeUnits/create | Create administrative units. |
| microsoft.directory/administrativeUnits/standard/read | Read basic properties of administrative units. |
| microsoft.directory/administrativeUnits/basic/update | Update basic properties of administrative units. |
| microsoft.directory/administrativeUnits/members/read | Read members of administrative units. |
| microsoft.directory/administrativeUnits/members/update | Add members to or remove members from administrative units, including restricted management administrative units. |

## Manage administrative unit membership

The `microsoft.directory/administrativeUnits/members/update` permission authorizes changes to administrative unit membership. It isn't an app registration permission or a permission to update user properties.

You can assign a custom role containing this permission to a user or an application's service principal. Access depends on the role assignment and its scope. For example, a user assigned this custom role at tenant scope can add members to or remove members from administrative units in the tenant.

For membership requirements and procedures, see [Add users, groups, or devices to an administrative unit](admin-units-members-add.md) and [Remove users, groups, or devices from an administrative unit](admin-units-members-remove.md).

### Restricted management administrative units

The `microsoft.directory/administrativeUnits/members/update` permission also applies to restricted management administrative units. For example, a Global Administrator can create a custom role containing this permission and assign it to a user at tenant scope. That user can then add members to or remove members from restricted management administrative units. This behavior is by design.

Managing the membership of a restricted management administrative unit is different from modifying the Microsoft Entra properties of its member objects. This permission alone doesn't grant access to change those properties. To manage member objects, you need an appropriate role assignment at the restricted management administrative unit scope.

For more information, see [Who can manage restricted management administrative units?](admin-units-restricted-management.md#who-can-manage-restricted-management-administrative-units).

## Next steps

- [Create a custom role in Microsoft Entra ID](custom-create.md).
- [Understand role assignment scope](custom-overview.md#scope).
- [Restricted management administrative units](admin-units-restricted-management.md).
