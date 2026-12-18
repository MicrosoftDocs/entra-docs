---
title: Recoverability best practices in Microsoft Entra ID
description: Learn the best practices for increasing recoverability.
ms.topic: best-practice
ms.date: 12/18/2026
ms.subservice: architecture
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1026
#customer intent: As an IT administrator, I want to prepare my tenant and retain critical configuration baselines so that I can recover from accidental or malicious changes.
---

# Recoverability best practices

Unintended deletions and misconfigurations will happen to your tenant. To minimize the impact of these unintended events, you must prepare for their occurrence.

Recoverability is the preparatory processes and functionality that enable you to return your services to a prior functioning state after an unintended change. Unintended changes include the soft or hard deletion or misconfiguration of applications, groups, users, policies, and other objects in your Microsoft Entra tenant.

Recoverability helps your organization be more resilient. Resilience, while related, is different. Resilience is the ability to endure disruption to system components and recover with minimal impact to your business, users, customers, and operations. For more information about how to make your systems more resilient, see [Building resilience into identity and access management with Microsoft Entra ID](resilience-overview.md).

This article describes the best practices in preparing for deletions and misconfigurations to minimize the unintended consequences to your organization's business.

## Deletions and misconfigurations

Deletions and misconfigurations have different impacts on your tenant.

### Deletions

The impact of deletions depends on the object type.

You can soft delete object types that include Users, Microsoft 365 Groups, cloud security groups, and applications. Soft-deleted items go to the Microsoft Entra ID recycle bin. While in the recycle bin, items aren't available for use, but they retain all their properties. You can restore them with a Microsoft Graph API call or from the Microsoft Entra admin center. If you don't restore items in the soft-delete state within 30 days, Microsoft Entra ID permanently hard-deletes them. [Recover from deletions in Microsoft Entra ID](recover-from-deletions.md#properties-maintained-with-soft-delete) provides a table of objects that support soft deletion.

![Diagram that shows that users, Microsoft 365 Groups, cloud security groups, and applications are soft deleted and then hard deleted after 30 days.](media/recoverability/overview-deletes.png)

> [!IMPORTANT]
> All other object types are hard deleted immediately when they're selected for deletion. When an object is hard deleted, it can't be recovered. It must be re-created and reconfigured.
>
>For more information on deletions and how to recover from them, see [Recover from deletions](recover-from-deletions.md).

### Misconfigurations

Misconfigurations are configurations of a resource or policy that diverge from your organizational policies or plans and cause unintended or unwanted consequences. Misconfiguration of tenant-wide settings or Conditional Access policies can seriously affect your security and the public image of your organization. Misconfigurations can:

* Change how administrators, tenant users, and external users interact with resources in your tenant.
* Change the ability of your users to interact with other tenants and external users to interact with your tenant.
* Cause denial of service.
* Break dependencies among data, systems, and applications.

For more information on misconfigurations and how to recover from them, see [Recover from misconfigurations](recover-from-misconfigurations.md).

Unlike deletions, misconfigurations modify objects in place rather than moving them to the recycle bin. For supported affected object types, use [Microsoft Entra Backup and Recovery](../backup/overview.md) difference reports to identify changed attributes and link edits. You can then run a recovery job to roll an object back to a previous state. For configurations that Microsoft Entra Backup and Recovery doesn't support, reapply settings from your documented known-good state.

## Shared responsibility

Recoverability is a shared responsibility between Microsoft as your cloud service provider and your organization.

![Diagram that shows shared responsibilities between Microsoft and customers for planning and recovery.](media/recoverability/overview-shared-responsiblility.png)

You can use the tools and services that Microsoft provides to prepare for deletions and misconfigurations.

For guidance on choosing a recovery approach and defining customer-owned runbooks, see [Frequently asked questions about tenant recovery](recoverability-tenant.md#frequently-asked-questions-about-tenant-recovery).

## Business continuity and disaster planning

Restoring a hard-deleted or misconfigured item is a resource-intensive process. You can minimize the resources needed by planning ahead. Consider having a specific team of admins in charge of restorations.

### Test your restoration process

Rehearse your restoration process for different object types and the communication that will go out as a result. Be sure to rehearse with test objects, ideally in a test tenant.

Testing your plan can help you determine the:

- Validity and completeness of your object state documentation.
- Typical time to resolution.
- Appropriate communications and their audiences.
- Expected successes and potential challenges.

### Create the communication process

Create a process of predefined communications to make others aware of the issue and timelines for restoration. Include the following points in your restoration communication plan:

- The types of communications to go out. Consider creating predefined templates.
- Stakeholders to receive communications. Include the following groups, as applicable:

  - Affected business owners.
  - Operational admins who will perform recovery.
  - Business and technical approvers.
  - Affected users.

- Define the events that trigger communications, such as:

  - Initial deletion.
  - Impact assessment.
  - Time to resolution.
  - Restoration.

## Document known good states

Regularly document and maintain the state of your tenant and its objects in an external versioned repository. If a hard delete or misconfiguration occurs, your documentation serves as your roadmap to recovery. 

Select required APIs and export technology based on your deployed resources. Although you can directly call resource-specific Microsoft Graph APIs, other Microsoft and non-Microsoft options can abstract and streamline configuration export and download processes.

- **Configuration snapshots**—The [snapshot APIs](/graph/api/resources/configurationsnapshotjob) in unified [tenant configuration management (TCM) APIs in Microsoft Graph](/graph/unified-tenant-configuration-management-concept-overview) simplify extracting current configurations across multiple workloads within a tenant (such as Microsoft Entra, Microsoft Intune, and Exchange Online). The tenant stores snapshots for seven days so that you can download them for external retention. The TCM schema supports a subset of Microsoft Entra resources and properties. Review the subset list to determine if TCM provides sufficient coverage rather than directly calling Microsoft Graph APIs.
- ***Microsoft Graph APIs**—Use Microsoft Graph APIs to regularly export configurations of all critical directory objects that TCM doesn't yet support. To export your configuration settings, use the open-source tool, [Microsoft Entra Exporter](https://github.com/microsoft/entraexporter).
- **Third‑party solutions**—To export, normalize, and store Microsoft Entra configurations in declarative formats, evaluate non-Microsoft configuration management and infrastructure‑as‑code tools. These solutions might abstract underlying APIs, simplify large‑scale configuration capture, and support repeatable comparison and settings reapplication as part of recovery workflows.

Store configuration baselines in a version-controlled repository (such as Azure DevOps or GitHub) with a sufficient retention period. Logically separate and independently manage configuration extracts that you obtain using different capture mechanisms. For example, while TCM snapshots and direct Microsoft Graph API exports can contribute to an overall known good state, don't combine them, even when they have the same format (such as JSON). The reason is that the TCM snapshot scope limits them to supported resources and properties that you can't rely upon to recreate or reapply configuration outside that supported scope.

### Capture critical configurations outside Backup and Recovery coverage

Microsoft Entra Backup and Recovery restores only [supported objects, properties, and links](~/backup/scope-supported-objects-limitations.md). A supported object type doesn't imply that every property or relationship is covered. Include the following high-value configurations in your business continuity plan when they're used in your tenant.

Use these examples as a starting point for your recovery plan. Identify any additional configurations that are critical to your organization. Review current Microsoft Entra Backup and Recovery coverage during recovery drills.

These gaps concern recovery through Microsoft Entra Backup and Recovery; native soft-delete restoration can preserve additional object state.

| Configuration | Why it matters | What to capture |
| --- | --- | --- |
| **Group owners** | Missing owner links can leave recovered groups without their intended delegated administrators, delaying membership and access-management tasks. | Export [group owner relationships](/graph/api/group-list-owners), including group and owner object IDs. |
| **Dynamic group membership rules and processing state** | Incorrect rules or paused processing can leave users with unintended group-based access even after the group is recovered. | Export membership rules and processing state through the [group API](/graph/api/resources/group). |
| **User manager and sponsor relationships** | Missing links can disrupt workflows that rely on managers or sponsors and obscure who is responsible for a user's continued access. | Export [manager relationships](/graph/api/user-list-manager) and [sponsor relationships](/graph/api/user-list-sponsors), including related object IDs. |
| **Custom directory role definitions and assignments** | Missing assignments can prevent administrators from performing recovery tasks. Incorrect role definitions or scopes can grant broader permissions than intended. | Export definitions and assignments through the [role management APIs](/graph/api/resources/rolemanagement), including permissions, principal IDs, role definition IDs, and scopes. |
| **Administrative units, membership, and scoped role assignments** | Incorrect membership or role scopes can block delegated administrators from managing required resources or extend their authority beyond intended boundaries. | Export properties, membership or dynamic rules, and scoped role assignments through the [administrative unit APIs](/graph/api/resources/administrativeunit). |
| **Cross-tenant access settings** | Lost partner restrictions or trust settings can block legitimate collaboration or permit external access that your organization intended to restrict. | Export default and partner configurations through the [cross-tenant access policy APIs](/graph/api/resources/crosstenantaccesspolicy), including partner tenant IDs. |
| **Application redirect URIs and exposed API definitions** | Incorrect redirect URIs can break application sign-in. Missing exposed API definitions can disrupt dependent clients' authorization and access. | Export relevant properties through the [application API](/graph/api/resources/application). Record application-side dependencies and compare individual settings with supported coverage. |
| **Application claims policies, home realm discovery policies, and associations** | Missing policies or associations can change the claims applications receive or how users are directed to authenticate, disrupting sign-in and authorization. | Capture policy definitions and application associations. See [application recovery considerations](~/backup/recover-applications.md#application-and-service-principal-properties-not-supported-by-backup-and-recovery). |
| **Application Proxy configuration** | Missing publishing settings or connector dependencies can leave an application unavailable externally even when its directory object has been recovered. | Capture exportable `onPremisesPublishing` settings and connector dependencies. See [Application Proxy recovery considerations](~/backup/recover-applications.md#application-and-service-principal-properties-not-supported-by-backup-and-recovery). |

Store these baselines in an access-controlled, versioned repository with retention aligned to your recovery objectives. Include referenced object IDs and relationships, and test that the captured information is sufficient for your recovery scenario. Plan how administrators can access the baselines if tenant sign-in is disrupted.

Export settings through supported APIs where available, and manually document any settings that aren't exported. Maintain tested procedures for reapplying configurations, and document any additional privileged-access configuration in your recovery runbook.

Don't store passwords, private keys, or client-secret values in configuration exports or source-control repositories. Keep any retained secrets in an appropriately secured secrets-management system, such as Azure Key Vault, and document credential rotation or re-registration procedures separately. For application secrets, see [Prepare for application recovery](~/backup/recover-applications.md#prepare-for-recovery).

### Commonly used Microsoft Graph APIs

You can use Microsoft Graph APIs to export the current state of many Microsoft Entra configurations. The APIs cover most scenarios where reference material about the prior state, or the ability to apply that state from an exported copy, could become vital to keeping your business running.

Microsoft Graph APIs are highly customizable based on your organizational needs. To implement a solution for backups or reference material requires developers to engineer code to query for, store, and display the data. Many implementations use online code repositories as part of this functionality.

### Useful APIs for recovery

| Resource types| Reference links |
| - | - | 
| Users, groups, and other directory objects| [directoryObject API](/graph/api/resources/directoryobject) <br/>[user API](/graph/api/resources/user) <br/>[group API](/graph/api/resources/group) <br/>[application API](/graph/api/resources/application) <br/>[servicePrincipal API](/graph/api/resources/serviceprincipal)|
| Directory roles| [directoryRole API](/graph/api/resources/directoryrole) <br/> [roleManagement API](/graph/api/resources/rolemanagement) |
| Conditional Access policies| [Conditional Access policy API](/graph/api/resources/conditionalaccesspolicy) |
| Devices| [devices API](/graph/api/resources/device) |
| Domains| [domains API](/graph/api/domain-list?tabs=http) |
| Administrative units| [administrative unit API](/graph/api/resources/administrativeunit) |
| Deleted items*| [deletedItems API](/graph/api/resources/directory) |

*Securely store these configuration exports with access provided to a limited number of admins.

The [Microsoft Entra Exporter](https://github.com/microsoft/entraexporter) can provide most of the documentation you need:

- Verify that you've implemented the desired configuration.
- Use the exporter to capture current configurations.
- Review the export, understand the settings for your tenant that aren't exported, and manually document them.
- Store the output in a secure location with limited access.

> [!NOTE]
> Settings in the legacy multifactor authentication portal for Application Proxy and federation settings might not be exported with the Microsoft Entra Exporter, or with the Microsoft Graph API.

Use [Conditional Access Graph APIs](/graph/api/resources/conditionalaccesspolicy) to manage policies like code.
 
### Map the dependencies among objects

The deletion of some objects can cause a ripple effect because of dependencies. For example, deletion of a cloud security group used for application assignment would result in users who were members of that group being unable to access the applications to which the group was assigned.

#### Common dependencies

| Object type| Potential dependencies |
| - | - |
| Application object| Service principal (enterprise application).  <br>Groups assigned to the application. <br>Conditional Access policies affecting the application. |
| Service principals| Application object. |
| Conditional Access policies| Users assigned to the policy.<br>Groups assigned to the policy.<br>Service principal (enterprise application) targeted by the policy. |
| Groups other than Microsoft 365 Groups and cloud security groups| Users assigned to the group.<br>Conditional Access policies to which the group is assigned.<br>Applications to which the group is assigned access. |

## Monitoring and data retention

The [Microsoft Entra audit log](~/identity/monitoring-health/concept-audit-logs.md) contains information on all delete and configuration operations performed in your tenant. We recommend that you export these logs to a security information and event management tool such as [Microsoft Sentinel](/azure/sentinel/overview). You can also use Microsoft Graph to audit changes and build a custom solution to monitor differences over time. For more information on finding deleted items by using Microsoft Graph, see [List deleted items - Microsoft Graph v1.0](/graph/api/directory-deleteditems-list?tabs=http).

To identify changes for objects that [Microsoft Entra Backup and Recovery](../backup/overview.md) supports, create a difference report. Difference reports complement audit logs and configuration snapshots by showing recoverable additions, attribute edits, link edits, and soft deletes since the last backup. Difference reports don't show hard-deleted objects.

### Audit logs

The Audit log always records a "Delete \<object\>" event when an object in the tenant is removed from an active state, either from active to soft deleted or active to hard deleted.

:::image type="content" source="media/recoverability/deletions-audit-log.png" alt-text="Screenshot that shows Audit log detail." lightbox="media/recoverability/deletions-audit-log.png":::

A Delete event for [object types that support soft delete](recover-from-deletions.md#properties-maintained-with-soft-delete) (such as applications, service principals, users, Microsoft 365 Groups, and cloud security groups) indicates a soft delete. For other object types, a Delete event is a hard delete.

| Object type | Activity in log| Result |
| - | - | - |
| Application| Delete application and service principal| Soft deleted |
| Application| Hard delete application | Hard deleted |
| Service principal| Delete service principal| Soft deleted |
| Service principal| Hard delete service principal| Hard deleted |
| User| Delete user| Soft deleted |
| User| Hard delete user| Hard deleted |
| Microsoft 365 Groups| Delete group| Soft deleted |
| Microsoft 365 Groups| Hard delete group| Hard deleted |
| Security groups| Delete group| Soft deleted |
| Security groups| Hard delete group| Hard deleted |
| All other objects| Delete "objectType"| Hard deleted |

> [!NOTE]
> The Audit log doesn't distinguish the group type of a deleted group. Microsoft 365 Groups and cloud security groups are soft deleted. If you see a Delete group entry, it might be the soft delete of a Microsoft 365 Group or cloud security group, or the hard delete of another type of group. Your documentation of your known good state should include the group type for each group in your organization.

For information on monitoring configuration changes, see [Recover from misconfigurations](recover-from-misconfigurations.md).

### Use workbooks to track configuration changes

Azure Monitor workbooks can help you monitor configuration changes.

The [Sensitive operations report workbook](~/identity/monitoring-health/workbook-sensitive-operations-report.md) can help identify suspicious application and service principal activity that might indicate a compromise, including:

- Modified application or service principal credentials or authentication methods.
- New permissions granted to service principals.
- Directory role and group membership updates for service principals.
- Modified federation settings.

The [Cross-tenant access activity workbook](~/identity/monitoring-health/workbook-cross-tenant-access-activity.md)can help you monitor which applications in external tenants your users are accessing and which applications in your tenant external users are accessing. Use this workbook to look for anomalous changes in either inbound or outbound application access across tenants.

[Microsoft Entra Backup and Recovery](../backup/overview.md) is a built-in capability that provides the lowest-effort, highest-fidelity restore path for supported object types and configuration changes within its retention window. Microsoft Entra Backup and Recovery supports a set of tenant [object types](../backup/scope-supported-objects-limitations.md) and recoverable properties. It automatically creates backups of supported objects at Microsoft-defined fixed intervals. You can view available backups, create difference reports, recovery objects, and review recovery history.

## Operational security

Preventing unwanted changes is far less difficult than needing to re-create and reconfigure objects. Include the following tasks in your change management processes to minimize accidents:

- Use a least privilege model. Ensure that each member of your team has the least privileges necessary to complete their usual tasks. Require a process to escalate privileges for more unusual tasks.
- Administrative control of an object enables configuration and deletion. Use less privileged roles, like [Security Reader](../identity/role-based-access-control/permissions-reference.md#security-reader), for tasks that don't require operations to create, update, or delete (CRUD). When CRUD operations are required, use object-specific roles when possible. For example, User Administrators can delete only users, and Application Administrators can delete only applications. Use these more limited roles whenever possible.
- [Use Privileged Identity Management (PIM)](~/id-governance/privileged-identity-management/pim-configure.md). PIM enables just-in-time escalation of privileges to perform tasks like hard deletion. You can configure PIM to have notifications or approvals for the privilege escalation.
- Use [protected actions in Microsoft Entra ID](../identity/role-based-access-control/protected-actions-overview.md) to enforce an additional layer of Conditional Access policy protection, independent of the role being used or how the user was given the permission. Protected actions should be applied to sensitive operations such as hard deletion, authentication context changes and Conditional Access changes.

## Next steps

- [Recover from deletions](recover-from-deletions.md)
- [Recover from misconfigurations](recover-from-misconfigurations.md)
