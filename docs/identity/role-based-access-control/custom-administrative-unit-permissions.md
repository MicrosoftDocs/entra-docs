---
title: Administrative unit permissions for Microsoft Entra custom roles
description: Learn which permissions you can use in Microsoft Entra custom roles to create administrative units, read and update their properties, and manage membership.
ms.topic: reference
ms.date: 12/02/2026
ai-usage: ai-generated
---

# Administrative unit permissions for Microsoft Entra custom roles

You can use custom roles in Microsoft Entra ID to delegate administrative unit creation, property management, and membership management. This article describes the available permissions and how the membership update permission applies to restricted management administrative units.

For information about how to create custom roles, see [Create a custom role in Microsoft Entra ID](custom-create.md).

## License requirements

[!INCLUDE [License requirement for using custom roles in Azure AD](~/includes/entra-p1-license.md)]

## Create administrative units

The following permission is available to create administrative units.

| Permission | Description |
| --- | --- |
| `microsoft.directory/administrativeUnits/create` | Create administrative units. |

## Read administrative unit information

The following permissions are available to read basic properties and members of administrative units.

| Permission | Description |
| --- | --- |
| `microsoft.directory/administrativeUnits/standard/read` | Read basic properties of administrative units. |
| `microsoft.directory/administrativeUnits/members/read` | Read members of administrative units. |

## Update administrative unit properties

The following permission is available to update basic properties of administrative units.

| Permission | Description |
| --- | --- |
| `microsoft.directory/administrativeUnits/basic/update` | Update basic properties of administrative units. |

## Update administrative unit membership

The following permission is available for custom role definitions.

| Permission | Description |
| --- | --- |
| `microsoft.directory/administrativeUnits/members/update` | Add members to or remove members from administrative units, including restricted management administrative units. |

When you assign a custom role containing this permission to a user at tenant scope, the user can add members to or remove members from administrative units in the tenant, including restricted management administrative units.

## Restricted management administrative units

Restricted management administrative units protect the Microsoft Entra properties of their member objects from changes by administrators who don't have the required role assignment at the restricted management administrative unit scope. Managing the membership of the administrative unit itself is a separate operation.

For example, a Global Administrator can create a custom role containing `microsoft.directory/administrativeUnits/members/update` and assign it to a user at tenant scope. That user can then add members to or remove members from restricted management administrative units. This behavior is by design.

> [!IMPORTANT]
> The membership update permission doesn't, by itself, grant permission to modify the protected properties of member objects or assign roles at the restricted management administrative unit scope. It grants permission to change which objects are members of the administrative unit.

For more information, see [Who can manage restricted management administrative units?](admin-units-restricted-management.md#who-can-manage-restricted-management-administrative-units).

## Next steps

- [Create a custom role in Microsoft Entra ID](custom-create.md)
- [Restricted management administrative units in Microsoft Entra ID](admin-units-restricted-management.md)
- [Add users, groups, or devices to an administrative unit](admin-units-members-add.md)
- [Remove users, groups, or devices from an administrative unit](admin-units-members-remove.md)
