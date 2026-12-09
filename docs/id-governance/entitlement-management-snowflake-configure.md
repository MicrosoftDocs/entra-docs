---
title: Configure Snowflake access governance (Preview)
description: Govern Snowflake roles with Microsoft Entra entitlement management. Configure access packages, manage access centrally, and troubleshoot access delivery.
author: ArvindHarinder1
ms.author: arvinh
ms.service: entra-id-governance
ms.subservice: entitlement-management
ms.topic: how-to
ms.date: 12/08/2026
ms.custom: msecd-doc-authoring-1032
ai-usage: ai-generated
#customer intent: As an identity governance administrator, I want to configure Snowflake access governance so that users receive the Snowflake roles they need.
---

# Configure Snowflake access governance (Preview)

Microsoft Entra entitlement management helps you govern fine-grained access in Snowflake with centralized access requests, approvals, and assignment lifecycle policies. Through access packages, you can govern assignments to Snowflake account, database, and application roles.

This guide shows you how to connect Snowflake to Microsoft Entra ID Governance, enable users to request access, and verify that access is granted and removed as expected.

**Capabilities**

> [!div class="checklist"]
> - Discover existing Snowflake roles for centralized access governance in Microsoft Entra ID Governance.
> - Govern access to Snowflake account, database, and application roles through access packages.
> - [Automate user provisioning and deprovisioning in Snowflake](~/identity/saas-apps/snowflake-provisioning-tutorial.md).

> [!IMPORTANT]
> Using Microsoft Entra entitlement management to grant membership in Microsoft Entra groups through access packages is generally available, as is provisioning users and groups to Snowflake.
>
> Importing and direct governance of Snowflake account, database, and application roles through entitlement management are in preview. For preview terms, see [Supplemental Terms of Use for Microsoft Azure Previews](https://azure.microsoft.com/support/legal/preview-supplemental-terms/).

## Prerequisites

- This feature requires [Microsoft Entra ID Governance licenses](licensing-fundamentals.md).
- A Snowflake account. Microsoft recommends piloting with a non-production Snowflake account during preview.
- Access to a Snowflake user with the `ACCOUNTADMIN` role.
- The [Microsoft Entra administrative roles required for your tasks](#administrative-permissions).
- Open the Microsoft Entra admin center through <https://aka.ms/SnowflakeGovernance> when configuring catalogs and access packages. This link adds the required preview feature flag to the URL.

<a name='configure-the-snowflake-enterprise-application'></a>

## Prepare Snowflake for discovery

Prepare the discovery credentials before configuring the connection in Microsoft Entra ID Governance.

[!INCLUDE [Prepare Snowflake for discovery and identity governance connectivity](~/includes/snowflake-prepare-discovery-identity-governance.md)]

### Create a test role (optional)

For a simple assignment test, create an account role in a non-production Snowflake account before running discovery. Use a new role name that isn't already in use:

```sql
USE ROLE USERADMIN;
CREATE ROLE ENTRA_GOV_TEST_ROLE;
```

Don't grant data privileges to this role or assign it directly to the test user. You'll include this role in a test access package after you complete setup and discover the Snowflake roles. This example tests account-role assignment and removal, not access to data or other role types. For required permissions, see [CREATE ROLE](https://docs.snowflake.com/en/sql-reference/sql/create-role).

## Configure the Snowflake application and discover identities

Configure provisioning and run discovery on the selected Snowflake enterprise application.

### Add or reuse a Snowflake gallery application

Use the Snowflake enterprise application from the Microsoft Entra application gallery.

If you already have a Snowflake gallery application for the account you're governing, reuse it, including any existing single sign-on (SSO) and user provisioning configuration. Make sure you're an [owner of that enterprise application](~/identity/enterprise-apps/assign-app-owners.md).

If you don't have an application for that Snowflake account, add one:

1. Sign in to the Microsoft Entra admin center as at least a [Cloud Application Administrator](~/identity/role-based-access-control/permissions-reference.md#cloud-application-administrator).
1. Open **Entra ID** > **Enterprise apps** > **New application**.
1. In **Add from the gallery**, search for **Snowflake**.
1. Select **Snowflake** and add the application to your tenant.
1. Make sure the administrator who will configure governance connectivity is an [owner of the application](~/identity/enterprise-apps/assign-app-owners.md).

For more information, see [Add Snowflake from the gallery](~/identity/saas-apps/snowflake-tutorial.md#add-snowflake-from-the-gallery). Use the same enterprise application throughout the remaining steps.

<a name='enable-connectivity-and-role-discovery'></a>

<a name='configure-the-discovery-connection'></a>
<a name='start-and-verify-discovery'></a>

### Configure and start discovery

These credentials let Microsoft Entra ID Governance retrieve Snowflake users, roles, and entitlements and grant access. They are separate from the credentials used for System for Cross-domain Identity Management (SCIM) provisioning to manage identity lifecycles in Snowflake.

1. Open the selected Snowflake enterprise application, select **Provisioning**, and open the **Connectivity** page in the provisioning configuration.
1. Configure discovery and identity governance connectivity with the following information:
    - **Tenant URL**: The Snowflake account URL, in the format `https://<organization-name>-<account-name>.snowflakecomputing.com`.
    - **API token**: The token generated when you prepared Snowflake for discovery.
    - **Warehouse**: The warehouse specified in the preparation script. The warehouse name is case-sensitive.

    :::image type="content" source="media/tutorial-dynamic-permissions-prevent-excessive-permissions/configure-snowflake-discovery-connection.png" alt-text="Screenshot of Snowflake discovery and identity governance connectivity settings with Tenant URL, API token, and Warehouse fields." lightbox="media/tutorial-dynamic-permissions-prevent-excessive-permissions/configure-snowflake-discovery-connection.png" border="true":::

1. Select **Save**.
1. In the selected Snowflake enterprise application, open **Provisioning** > **Discover identities**.
1. On the discovery page, select **Discover identities** to start the process. Discovery can take several hours to complete. For the initial run, allow discovery to run overnight. To view the discovery report, complete [Configure and start provisioning](#configure-user-provisioning) to create the provisioning job and ensure attribute mappings are present. The discovery report requires attribute mappings to display.

    :::image type="content" source="media/tutorial-dynamic-permissions-prevent-excessive-permissions/discover-snowflake-identities.png" alt-text="Screenshot of the Snowflake enterprise application with Discover identities highlighted in the left navigation and toolbar." lightbox="media/tutorial-dynamic-permissions-prevent-excessive-permissions/discover-snowflake-identities.png" border="true":::

<a name='configure-user-provisioning'></a>

### Configure and start provisioning

Configure provisioning on the selected Snowflake enterprise application. If provisioning is already configured, review its settings and test the connection instead of creating another configuration.

1. Follow [Configure Snowflake for automatic user provisioning with Microsoft Entra ID](~/identity/saas-apps/snowflake-provisioning-tutorial.md) to prepare Snowflake and configure provisioning on that enterprise application.
1. In the provisioning configuration, test the connection and review the attribute mappings and provisioning scope.
1. After configuring provisioning, check the **Job ID** on the provisioning **Overview** page. Confirm that it begins with `snowFlake` rather than `scim` to verify you're using the Snowflake gallery application.
1. On the provisioning **Overview** page, confirm that the provisioning job has been started. If it hasn't, select **Start provisioning**.

## Enable dynamic permissions remediation for a catalog

Enable permission remediation on the catalog where you'll add Snowflake resources. You can use an existing catalog or create one as part of the following steps.

This setting applies to every supported resource in the catalog that has connectivity configured. Snowflake is currently the only supported application.

1. As at least an Identity Governance Administrator, open the Microsoft Entra admin center through <https://aka.ms/SnowflakeGovernance> and sign in. Use this link to include the required preview feature flag in the URL.
1. If you don't have a catalog for Snowflake, [create a catalog](entitlement-management-catalog-create.md#create-a-catalog).
1. Open **ID Governance** > **Dynamic permissions (preview)**.
1. On **Resources**, choose **Enable dynamic permissions**.

    :::image type="content" source="media/dynamic-permissions-manage-catalog-settings/enable-dynamic-permissions.png" alt-text="Screenshot of the Dynamic permissions Resources page with the Enable dynamic permissions button highlighted." lightbox="media/dynamic-permissions-manage-catalog-settings/enable-dynamic-permissions.png" border="true":::

1. Choose the catalog where you want permission remediation enabled.
1. Review the information and change **Permission remediation** to **Enabled**.
1. Confirm by selecting **Enable dynamic permissions**.

<a name='add-the-enterprise-application-to-a-catalog'></a>

<a name='add-the-enterprise-application'></a>
<a name='add-the-enterprise-application-to-your-catalog'></a>
<a name='add-snowflake-resources-to-a-catalog'></a>
<a name='add-an-individual-database-or-application-to-a-catalog'></a>
<a name='add-an-individual-snowflake-resource-to-a-catalog'></a>
<a name='add-an-individual-database-or-snowflake-application'></a>
<a name='add-a-snowflake-account-database-or-application-role'></a>

## Add Snowflake resources to your catalog

Add the enterprise application and individual Snowflake resources to your catalog.

For all Snowflake resources, select **Applications** on the **Add resources to catalog** page, then select your Snowflake enterprise application. The following table describes the options in the **Resource Type** dropdown in the **Select applications** pane.

| Resource Type dropdown option | Select | Roles available in access packages |
| --- | --- | --- |
| **Application** | The Snowflake enterprise application | Snowflake account roles and the Microsoft Entra **User** app role |
| **App-local database (Preview)** | A specific Snowflake database | Roles from that database |
| **App-local application (Preview)** | A specific Snowflake application | Roles from that application |

The Snowflake administrator needs catalog administration rights and the required enterprise application authorization. To add the resources:

1. Open the Microsoft Entra admin center through <https://aka.ms/SnowflakeGovernance> and sign in with permission to manage the catalog and add Snowflake resources. Use this link to include the required preview feature flag in the URL.
1. Browse to **ID Governance** > **Catalogs** and open the catalog.
1. Select **Resources** > **Add resources** > **Applications**.
1. In **Application**, select the enterprise application representing the Snowflake account.
1. In **Resource Type**, select **Application**. Select the enterprise application in the results, then select **Select**.
1. Select **Add** to add the selected resource to the catalog.
1. Repeat the procedure using the same enterprise application. In **Resource Type**, select **App-local database (Preview)**, select the database you want to govern, and select **Select**, then **Add**.

    If the **Resource Type** dropdown doesn't appear, see [Resource Type doesn't appear in the Select applications pane](#only-the-existing-enterprise-application-experience-appears).

    :::image type="content" source="media/entitlement-management-snowflake-configure/select-snowflake-database.png" alt-text="Screenshot of the Select applications pane showing App-local database (Preview) and discovered Snowflake databases." lightbox="media/entitlement-management-snowflake-configure/select-snowflake-database.png" border="true":::

1. To add a Snowflake application, repeat these steps using the same enterprise application. In **Resource Type**, select **App-local application (Preview)**, select the Snowflake application you want to govern, and select **Select**, then **Add**.

Discovery must be working and the required preview feature flag must be present in the URL for **Resource Type** to appear.

You'll select roles from these resources when you create an access package. Include the enterprise application's **User** app role for identity provisioning and the required Snowflake database roles for access in the same package.

<a name='create-the-application-access-package'></a>
<a name='create-the-shared-application-access-package'></a>
<a name='create-an-access-package'></a>
<a name='create-snowflake-role-access-packages'></a>

## Create a Snowflake access package

Create one access package containing both the enterprise application's **User** app role and the required Snowflake database roles. Both resources must be in the same catalog.

When a user receives the access package, the **User** app role creates an assignment to the Snowflake enterprise application in Microsoft Entra ID. The provisioning service uses that application assignment to provision the user into Snowflake. The database roles grant access within Snowflake.

:::image type="content" source="media/entitlement-management-snowflake-configure/snowflake-identity-and-role-access.png" alt-text="Diagram of one access package containing the User app role for identity provisioning and selected Snowflake roles for access." lightbox="media/entitlement-management-snowflake-configure/snowflake-identity-and-role-access.png":::

For group-managed account roles, see [Choose one assignment path for each account role](#choose-one-assignment-path-for-each-account-role).

1. Open the Microsoft Entra admin center through <https://aka.ms/SnowflakeGovernance> to include the required preview feature flag in the URL. Follow [Create an access package](entitlement-management-access-package-create.md) to start the creation process in that session.
1. On **Basics**, enter the package name and description, and select the catalog.
1. Select **Next: Resource roles**.
1. Select **Applications** to open the **Select applications** pane.
1. In **Application**, select the Snowflake enterprise application.
1. In **Resource Type**, select **Application**. Select the enterprise application in the results, then select **Select**.
1. In the added resource row, select **User** from the **Role** dropdown.

    <a name='select-a-scope-and-role-for-the-enterprise-application'></a>
    <a name='select-a-role-for-the-enterprise-application'></a>
    <a name='select-snowflake-account-roles'></a>

    The same **Role** dropdown also lists Snowflake account roles, labeled **App-local role**. For example, `ACCOUNT_ANALYST (App-local role)` identifies a Snowflake account role rather than the **User** app role. Include the required account roles alongside **User** in the same package.

1. **Optional:** If you created the [test role](#create-a-test-role-optional), use the same **Role** dropdown to add `ENTRA_GOV_TEST_ROLE` to the package. Keep the **User** app role in the package as well.
1. Select **Applications** again to add the database to the same package.
1. In **Application**, select the same Snowflake enterprise application. In **Resource Type**, select **App-local database (Preview)**.
1. Select the database in the results, then select **Select**.

    :::image type="content" source="media/entitlement-management-snowflake-configure/add-snowflake-database-to-package.png" alt-text="Screenshot of the Select applications pane with a Snowflake database selected for an access package." lightbox="media/entitlement-management-snowflake-configure/add-snowflake-database-to-package.png" border="true":::

1. In the database resource row, choose the Snowflake role from the **Role** dropdown. Repeat the resource-selection steps for any additional resources and roles required in the same package.

    <a name='select-a-role-for-an-individual-resource'></a>
    <a name='select-database-and-application-roles'></a>

    Snowflake database and application roles are labeled **App-local role**. To include a Snowflake application role, add the application resource to the catalog and then to this package, and choose its role from the resource row's **Role** dropdown. Keep the enterprise application's **User** app role in the same package.

    :::image type="content" source="media/entitlement-management-snowflake-configure/select-snowflake-database-role.png" alt-text="Screenshot of a Snowflake database resource row with an App-local role available in the Role dropdown." lightbox="media/entitlement-management-snowflake-configure/select-snowflake-database-role.png" border="true":::

1. Confirm that **Resource roles** includes both the enterprise application's **User** app role and the selected Snowflake roles, including the optional test role if you're using it.
1. Continue to **Requests** and configure who can receive the package and any required approvals. To have a Snowflake resource owner approve requests, designate that person as an approver in the policy; a catalog role isn't required for approval.
1. Configure the assignment lifecycle and finish creating the package. To test user requests, use a policy that lets the test user request access. To test administrator assignments, use a policy that permits direct assignments.

For an existing package, use [Add or remove resource roles](entitlement-management-access-package-resources.md).

## Test Snowflake access and removal

Before broader deployment, use a dedicated Microsoft Entra test user to test the package containing both the **User** app role and the selected Snowflake roles. Record the user's existing access so you can distinguish it from access delivered by the test package.

<a name='assign-the-access-package-to-a-test-user'></a>
<a name='assign-a-snowflake-role-access-package-to-a-test-user'></a>
<a name='assign-a-role-access-package-to-a-test-user'></a>

### Assign the access package to a test user

Choose one assignment path:

- **My Access:** Have an eligible test user [request the access package](entitlement-management-request-access.md). Complete any required approvals and check **Request history** for status.
- **Administrator assignment:** [Add an assignment](entitlement-management-access-package-assignments.md) using a policy that permits direct assignment and for which the test user is eligible.

### Verify access in Snowflake

An approved request alone doesn't confirm access in Snowflake.

1. Confirm that the access package assignment completed without resource delivery errors.
1. Open the Snowflake enterprise application and select **Users and groups**. Verify that the test user is assigned either directly or through membership in a group assigned to the enterprise application.
1. View the [provisioning logs](~/identity/monitoring-health/concept-provisioning-logs.md) filtered for the test user. Logs might take a few minutes to appear. Have a Snowflake administrator confirm that the corresponding user exists in Snowflake.
1. Have a Snowflake administrator verify the user's role access on the selected resource. For the optional test role, run:

    ```sql
    SHOW GRANTS OF ROLE ENTRA_GOV_TEST_ROLE;
    ```

    Confirm that the results include a grant to the corresponding Snowflake test user. See [SHOW GRANTS](https://docs.snowflake.com/en/sql-reference/sql/show-grants).
1. If you're testing a role with data privileges rather than the empty test role, have the test user confirm they can perform the intended operation.

<a name='verify-removal-before-deploying-broadly'></a>

### Verify access removal

Remove the test assignment and check the resulting access in Snowflake.

1. Remove the test assignment by using [Remove an assignment](entitlement-management-access-package-assignments.md#remove-an-assignment).
1. Verify that package-delivered access was removed. For the optional test role, run `SHOW GRANTS OF ROLE ENTRA_GOV_TEST_ROLE;` again and confirm that the grant to the test user is absent. Account for access that remains through other grants or role inheritance.

For group-provisioned account roles, also check group membership and the [selected assignment path](#choose-one-assignment-path-for-each-account-role).

### Clean up the test

After verifying removal, clean up only resources created for this test.

1. [Remove the test role from the access package](entitlement-management-access-package-resources.md#remove-resource-roles).
1. If you created `ENTRA_GOV_TEST_ROLE`, have its owner delete it:

    ```sql
    DROP ROLE ENTRA_GOV_TEST_ROLE;
    ```

    See [DROP ROLE](https://docs.snowflake.com/en/sql-reference/sql/drop-role).
1. Remove the dedicated test user's remaining test package assignments, if any, and follow your configured [provisioning lifecycle](~/identity/saas-apps/snowflake-provisioning-tutorial.md) for user deprovisioning. Don't delete an existing user or remove assignments needed for other work.

## Plan Snowflake access governance

<a name='choose-resources-and-roles'></a>

<a name='match-snowflake-roles-to-catalog-resources'></a>

### Choose resources to add to your catalog

**User provisioning**

The **User** role is the enterprise application's only Microsoft Entra app role. Include it alongside the required Snowflake roles in each access package to provision user accounts in Snowflake.

**Access provisioning**

Include the required Snowflake account, database, or application roles in the same access package as **User** to provide access within Snowflake. Choose the catalog resource that provides those roles:

| To govern | Add this resource to the catalog |
| --- | --- |
| **Account roles** | The enterprise application representing the Snowflake account |
| **Database roles** | The individual Snowflake database |
| **Application roles** | The individual Snowflake application |

You can include the enterprise application and individual Snowflake resources in the same catalog.

Adding a resource to a catalog makes all its supported roles available to access package managers for package configuration. Each access package includes only the roles selected for that package.

Include the enterprise application in the catalog even if you only need database or application roles, so you can add its **User** app role to the same packages.

### Choose one assignment path for each account role

Before creating Snowflake role-access packages, check whether Microsoft Entra group provisioning already manages the account roles. Snowflake represents [provisioned groups as account roles](https://docs.snowflake.com/en/user-guide/scim-intro#use-cases). A discovered Snowflake role might therefore correspond to a group you already govern in Microsoft Entra ID.

For example, if the **Team A reporting** group is provisioned to Snowflake, its members receive access through the corresponding account role. If discovery also lists that role, continue governing access through the group's membership. Don't also assign the same role through a Snowflake role-access package.

1. Identify the account roles you intend to govern and whether each has a source Microsoft Entra group. Review the [group mappings and provisioning scope](~/identity/saas-apps/snowflake-provisioning-tutorial.md#step-5-configure-automatic-user-provisioning-to-snowflake), provisioning logs, and corresponding Snowflake roles. Don't rely on matching display names alone.
1. For roles already managed through Microsoft Entra group provisioning, govern membership in the source group. To use entitlement management, add the group to a catalog and include its **Member** resource role in an access package. Use a group whose membership entitlement management can update; see [Add a group or team resource role](entitlement-management-access-package-resources.md#add-a-group-or-team-resource-role). Don't also include the corresponding Snowflake account role as another assignment path.
1. For account roles not managed through Microsoft Entra group provisioning, use the Snowflake account role in a [role-access package](#create-snowflake-role-access-packages). Coordinate with the application administrator before introducing group provisioning for that same role.
1. Record the selected assignment path and the administrator responsible for it. Before moving an existing role from group-based provisioning to Snowflake role-access packages, validate assignment and removal behavior in a test environment and plan the transition with the application and Snowflake administrators.

This choice concerns Snowflake account-role access. Keep the enterprise application's **User** app role in the access package for identity provisioning.

<a name='delegate-governance-to-resource-teams'></a>

<a name='manage-access-centrally-or-delegate-to-resource-teams'></a>

## Manage Snowflake access centrally

In this model, the Snowflake administrator manages the enterprise application connection, adds Snowflake resources to the catalog, and manages access packages.

<a name='administrative-permissions'></a>

Use these roles for the tasks you perform.

| Role | Tasks |
| --- | --- |
| **Application Administrator** | <ul><li>Add the application from the gallery.</li></ul> |
| **Application owner** | <ul><li>[Configure user provisioning](~/identity/saas-apps/snowflake-provisioning-tutorial.md#step-5-configure-automatic-user-provisioning-to-snowflake).</li></ul> |
| **Identity Governance Administrator** | <ul><li>[Create catalogs](entitlement-management-catalog-create.md#create-a-catalog).</li></ul> |
| **Catalog creator** | <ul><li>[Create catalogs](entitlement-management-catalog-create.md#create-a-catalog).</li></ul> |
| **Catalog owner** | <ul><li>[Add resources to a catalog](entitlement-management-delegate.md#required-roles-to-add-resources-to-a-catalog), with ownership of the Snowflake enterprise application.</li><li>[Configure access packages and policies](entitlement-management-access-package-create.md).</li><li>[Add and remove access package assignments](entitlement-management-access-package-assignments.md).</li></ul> |
| **Access package manager** | <ul><li>[Configure access packages and policies](entitlement-management-access-package-create.md).</li><li>[Add and remove access package assignments](entitlement-management-access-package-assignments.md).</li></ul> |
| **Access package assignment manager** | <ul><li>[Add and remove access package assignments](entitlement-management-access-package-assignments.md).</li></ul> |

### Manage access centrally

Use this model when the Snowflake administrator manages the Snowflake access packages in the selected catalog.

| Persona | Microsoft Entra permissions | Responsibility |
| --- | --- | --- |
| **Central IT team** | Identity Governance Administrator for catalog setup; application administration permissions for enterprise application ownership | Provide the enterprise application and catalog, and assign their owners |
| **Snowflake administrator** | Enterprise application owner and Catalog owner | Configure connection credentials, add resources, and create packages for account, database, and Snowflake application roles |
| **Snowflake resource owner** | None | Approve requests when designated in a package policy |
| **Snowflake user** | None | Request packages for which the user is eligible |

1. **Central IT team:** Create a catalog and assign the Snowflake administrator as a [Catalog owner](entitlement-management-catalog-create.md#add-more-catalog-owners) and an owner of the Snowflake enterprise application.
1. **Snowflake administrator:** Add the enterprise application to the catalog for its **User** app role and any required account roles. Add each database or Snowflake application that provides the required database or application roles.
1. **Snowflake administrator:** Create the access packages in that catalog, including **User** alongside the required Snowflake roles. Configure eligible requestors, approvals, and assignment duration.
1. **Snowflake administrator:** Where resource-owner approval is needed, [designate the Snowflake resource owner as an approver](entitlement-management-access-package-approval-policy.md) in the corresponding package policy.

## Use access packages alongside dynamic permissions

Access packages and [dynamic permissions](dynamic-permissions-overview.md) provide complementary governance experiences. Access packages use the catalog resources that provide the required roles.

For dynamic permissions, onboard the enterprise application representing the Snowflake account. You don't need to add individual Snowflake resources separately to a catalog for that model.

## Troubleshoot Snowflake access governance

Select your symptom to find the troubleshooting steps. You might need access to the catalog and requests, an application administrator to inspect provisioning, and a Snowflake administrator.

| Symptom | Troubleshooting steps |
| --- | --- |
| **The discovery report doesn't appear** | [Check provisioning configuration and attribute mappings](#the-discovery-report-doesnt-appear) |
| **Resource Type doesn't appear** | [Check licensing and feature availability](#only-the-existing-enterprise-application-experience-appears) |
| **Snowflake databases or applications aren't listed** | [Check resource discovery](#snowflake-databases-or-applications-arent-listed) |
| **A role isn't listed** | [Check the resource and role](#a-role-isnt-listed) |
| **A user isn't present in Snowflake** | [Check user provisioning](#a-user-isnt-present-in-snowflake) |
| **A role assignment isn't delivered** | [Check role delivery errors](#a-role-assignment-isnt-delivered) |

### The discovery report doesn't appear

The discovery report requires a provisioning job with attribute mappings; the default mappings are sufficient. Starting discovery alone doesn't configure these prerequisites.

1. Complete [Configure and start provisioning](#configure-user-provisioning) on the same Snowflake enterprise application to create the provisioning job. If a job already exists, review it instead of creating another.
1. Confirm that attribute mappings are present in the provisioning configuration.
1. Return to **Provisioning** > **Discover identities** to view the report. For the initial discovery run, allow discovery to run overnight. Subsequent discovery runs typically occur daily.

<a name='the-license-or-snowflake-specific-experience-is-missing'></a>
<a name='only-the-existing-enterprise-application-experience-appears'></a>

### Resource Type doesn't appear in the Select applications pane

If **Resource Type** is missing, ask the application and licensing administrators to verify:

- **Preview URL:** Open the Microsoft Entra admin center through <https://aka.ms/SnowflakeGovernance>, then reopen the catalog or access package. The link adds the required preview feature flag to the URL.
- **Dynamic permissions:** Confirm that dynamic permissions is enabled on the selected catalog. See [Enable dynamic permissions remediation for a catalog](#enable-dynamic-permissions-remediation-for-a-catalog).
- **Discovery:** Review governance connectivity by following [Configure and start discovery](#configure-and-start-discovery). In the selected enterprise application, open **Provisioning** > **Discover identities** to check discovery progress. Check discovered resources in the **Select applications** pane and roles in the access package's **Role** dropdown.
- **Licensing:** Check active products and prerequisites against [Microsoft Entra ID Governance licensing fundamentals](licensing-fundamentals.md).
- **Provisioning job:** Confirm that the Snowflake enterprise application has an active provisioning job and that you've started it.
- **License changes:** If the tenant previously had the required license, include that context when investigating.

<a name='snowflake-resources-dont-appear'></a>
<a name='snowflake-resources-or-roles-dont-appear'></a>
<a name='snowflake-databases-or-applications-arent-listed'></a>

### Snowflake databases or applications don't appear in the resource picker

<a name='limitations'></a>

This preview supports Snowflake account, database, and application roles. It doesn't support direct Snowflake privilege assignments, instance roles, or additional resource types such as warehouses, schemas, and tables.

If a database or application is missing from the resource picker, check:

- **Application:** Confirm that the selected enterprise application represents the intended Snowflake account.
- **Discovery:** Have the application administrator review governance connectivity by following [Configure and start discovery](#configure-and-start-discovery). In the selected enterprise application, open **Provisioning** > **Discover identities** to check discovery progress.
- **Timing:** Allow **24 hours** for discovery to complete and for resources and roles to appear.
- **Availability:** Confirm the required license and feature availability in the tenant.

<a name='roles-dont-appear-for-a-selected-scope'></a>

<a name='roles-dont-appear-for-a-selected-resource'></a>
<a name='a-role-isnt-listed'></a>

### A Snowflake role doesn't appear in the access package's Role dropdown

If a role is missing from the dropdown, confirm that the appropriate resource is in the catalog:

- **Account roles:** The Snowflake enterprise application.
- **Database roles:** The database that contains the role.
- **Application roles:** The Snowflake application that provides the role.

Each database or Snowflake application must be added to the catalog for its roles to be available in access packages.

Check the role in Snowflake and Microsoft Entra entitlement management:

- **Role in Snowflake:** Have the Snowflake administrator list roles in the intended account, database, or application. See [List account roles](https://docs.snowflake.com/en/sql-reference/sql/show-roles), [List database roles](https://docs.snowflake.com/en/sql-reference/sql/show-database-roles), or [List application roles](https://docs.snowflake.com/en/sql-reference/sql/show-application-roles).
- **Discovered role:** After allowing **24 hours** for discovery, check the added resource row's **Role** dropdown in the access package. Discovered Snowflake roles have the **App-local role** label. If the role is still missing, review [discovery connectivity and progress](#configure-and-start-discovery).

Use the **User** application role for identity provisioning and a Snowflake role for access provisioning.

<a name='the-user-hasnt-been-provisioned-into-snowflake'></a>

### A user isn't present in Snowflake

If the user account is missing from Snowflake, verify provisioning before troubleshooting role delivery:

1. Open the access package containing the enterprise application's **User** app role, select **Assignments**, and select the user's assignment to review its details. Confirm that delivery completed without errors. See [View access package assignments](entitlement-management-access-package-assignments.md#view-who-has-an-assignment).
1. Have the application administrator check whether the user is [in scope for provisioning](~/identity/saas-apps/snowflake-provisioning-tutorial.md#step-4-define-who-is-in-scope-for-provisioning).
1. Review the user's provisioning results in the [provisioning logs](~/identity/monitoring-health/concept-provisioning-logs.md). Resolve errors by using the [Snowflake provisioning guide](~/identity/saas-apps/snowflake-provisioning-tutorial.md).
1. Confirm that the corresponding user exists in Snowflake before retrying role delivery.

<a name='role-delivery-fails-after-provisioning-succeeds'></a>
<a name='inspect-the-access-package-request'></a>

### A role assignment isn't delivered

To view delivery errors for the failed role assignment:

1. Open the access package in the Microsoft Entra admin center.
1. Select **Requests** and open the affected request.
1. If delivery errors are listed, select the error count to view their details.
1. Compare the failed resource with the resource and role configured in the package.

For the complete procedure, see [View a request's delivery errors](entitlement-management-troubleshoot.md#view-a-requests-delivery-errors).

<a name='access-to-shared-databases-isnt-supported'></a>

Check these possible causes and next steps:

- **User and role:** Have the Snowflake administrator [verify access in Snowflake](#verify-access-in-snowflake) for the intended user and resource. That procedure includes an example for the optional test role. Capture the reported delivery error.
- **Shared databases:** Granting access to shared Snowflake databases isn't supported.
- **Retry:** After correcting the cause, follow [Reprocess a request](entitlement-management-troubleshoot.md#reprocess-a-request) if eligible. Avoid replacement assignments while a request is processing.

<!-- TODO: Confirm the scope of the shared-database limitation and describe the delivery error users encounter. -->

### Collect troubleshooting information

If the issue remains unresolved, provide the following through your approved support process:

- **Context:** Operation time and time zone, enterprise application, and access package.
- **Resource and role:** Selected Snowflake resource and role name.
- **Results:** Request error details, provisioning results, and observed Snowflake access.

## Related content

- [Delegation and roles in entitlement management](entitlement-management-delegate.md).
- [View access package assignments](entitlement-management-access-package-assignments.md).
- [Entitlement management diagnostics](entitlement-management-troubleshoot.md).
