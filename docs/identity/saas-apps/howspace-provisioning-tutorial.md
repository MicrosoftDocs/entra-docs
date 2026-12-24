---
title: Configure Howspace for automatic user provisioning with Microsoft Entra ID
description: Learn how to automatically provision and deprovision user accounts from Microsoft Entra ID to Howspace.
ms.topic: how-to
ms.date: 12/15/2026
ai-usage: ai-assisted
ms.custom: sfi-image-nochange
# Customer intent: As an IT administrator, I want to learn how to automatically provision and deprovision user accounts from Microsoft Entra ID to Howspace so that I can streamline the user management process and ensure that users have the appropriate access to Howspace.
--- 

# Configure Howspace for automatic user provisioning with Microsoft Entra ID

This article describes the steps you need to perform in both Howspace and Microsoft Entra ID to configure automatic user provisioning. When configured, Microsoft Entra ID automatically provisions and deprovisions users and groups to [Howspace](https://www.howspace.com/) using the Microsoft Entra provisioning service. For important details on what this service does, how it works, and frequently asked questions, see [Automate user provisioning and deprovisioning to SaaS applications with Microsoft Entra ID](~/identity/app-provisioning/user-provisioning.md). 

## Supported capabilities
> [!div class="checklist"]
> * Create users in Howspace.
> * Remove users in Howspace when they don't require access anymore.
> * Keep user attributes synchronized between Microsoft Entra ID and Howspace.
> * Provision groups and group memberships in Howspace.
> * [Single Sign-On](~/identity/enterprise-apps/add-application-portal-setup-oidc-sso.md) to Howspace (recommended).

## Prerequisites

The scenario outlined in this article assumes that you already have the following prerequisites:

* [A Microsoft Entra tenant](~/identity-platform/quickstart-create-new-tenant.md) 
* One of the following roles: [Application Administrator](/entra/identity/role-based-access-control/permissions-reference#application-administrator), [Cloud Application Administrator](/entra/identity/role-based-access-control/permissions-reference#cloud-application-administrator), or [Application Owner](/entra/fundamentals/users-default-permissions#owned-enterprise-applications).
* A Howspace subscription with the Single Sign-On, SCIM, and shared groups features enabled.
* A user account in Howspace with access to the Howspace Account Manager.

## Step 1: Plan your provisioning deployment
1. Learn about [how the provisioning service works](~/identity/app-provisioning/user-provisioning.md).
1. Determine who's in [scope for provisioning](~/identity/app-provisioning/define-conditional-rules-for-provisioning-user-accounts.md).
1. Determine what data to [map between Microsoft Entra ID and Howspace](~/identity/app-provisioning/customize-application-attributes.md).

<a name='step-2-configure-howspace-to-support-provisioning-with-azure-ad'></a>

## Step 2: Configure Howspace to support provisioning with Microsoft Entra ID
### Single Sign-On configuration
1. Sign in to the Howspace Account Manager, and select **Settings** in the left menu.
1. Select the **Integrations** tab, expand **Single Sign-On (SSO)**, and select **Add SSO configuration**.

   ![Screenshot of the Add SSO configuration menu on the Single Sign-On (SSO) card of the Integrations tab.](media/howspace-provisioning-tutorial/settings-sso.png)

1. Select either **Microsoft Entra ID (Multi-Tenant)** or **Microsoft Entra ID** based on your organization's Microsoft Entra topology.
1. Optionally, change the **Name**. Enter your Microsoft Entra tenant ID, and select **Create**. A **Microsoft Entra ID (Multi-Tenant)** configuration takes several tenant IDs. Select **Add** for each additional tenant.

   ![Screenshot of the Create SSO configuration dialogue for Microsoft Entra ID, with the Tenant ID field.](media/howspace-provisioning-tutorial/settings-azure-ad-single-tenant.png)

   ![Screenshot of the Create SSO configuration dialogue for Microsoft Entra ID (Multi-Tenant), with the Tenant IDs list.](media/howspace-provisioning-tutorial/settings-azure-ad-multi-tenant.png)

### Provisioning configuration
1. On the **Integrations** tab, expand **System for Cross-domain Identity Management (SCIM)**.
1. Select the **Enable user synchronization** checkbox, and select **Save** at the bottom of the page. Check that **Provisioning** shows **Shared groups**.

   ![Screenshot of the SCIM card with user synchronisation enabled and Shared groups provisioning.](media/howspace-provisioning-tutorial/settings-scim.png)

1. Under **Secret token**, select **Generate token**. In the dialogue that opens, select **Generate token** again.

   ![Screenshot of the Generate token dialogue.](media/howspace-provisioning-tutorial/settings-scim-generate-token.png)

1. Copy the **Tenant URL** and the **Secret token** for later use in Microsoft Entra ID. The token is shown only once. If you lose it, select **Rotate token** on the SCIM card to get a new one.

   ![Screenshot of the new token with the Tenant URL, the Secret token, and the I have stored the token checkbox.](media/howspace-provisioning-tutorial/settings-scim-token.png)

1. Select the **I have stored the token** checkbox, and select **Close**.

Provisioned groups appear in [Shared groups](https://help.howspace.com/en/articles/830194-shared-groups) in Howspace, where workspace admins connect them to their workspaces.

> [!NOTE]
> If the SCIM card shows **Users and sign-in groups (older setup)** under **Provisioning**, your account provisions users and sign-in groups, the setup where group object IDs are pasted into workspace settings. For how it works and how to move to Shared groups, see [SCIM (System for Cross-domain Identity Management)](https://help.howspace.com/en/articles/272183-scim-system-for-cross-domain-identity-management) in the Howspace Help Center.

### Account Manager access configuration
1. Select the **Organization** tab, expand **Login**, and turn on **Single Sign-On (SSO)**.
1. In **SSO configuration**, select the configuration you created in [Single Sign-On configuration](#single-sign-on-configuration).
1. Optionally, to let only members of certain Microsoft Entra groups sign in, enter the object IDs of the groups in **Limit to specified user groups**. Separate multiple object IDs with a comma.

   ![Screenshot of the Login card on the Organization tab, with Single Sign-On (SSO) turned on.](media/howspace-provisioning-tutorial/settings-access-control.png)

1. Select **Save**.

### Workspace default access control configuration
1. Select the **Workspaces** tab, expand **Login and registration**, and under **Authentication methods**, turn on **Single Sign-On (SSO)**.
1. In **SSO configuration**, select the configuration you created in [Single Sign-On configuration](#single-sign-on-configuration).
1. Optionally, to let only members of certain Microsoft Entra groups sign in to workspaces, expand **Advanced settings** under **Single Sign-On (SSO)**, and enter the object IDs of the groups in **Limit to specified user groups**. Separate multiple object IDs with a comma. This setting only limits who can sign in. It doesn't add people to workspaces.

   ![Screenshot of the Login and registration card on the Workspaces tab, with Single Sign-On (SSO) turned on.](media/howspace-provisioning-tutorial/settings-workspace-sso.png)

1. Select **Save**. New workspaces start with these settings, and workspace admins can change them for each workspace.

<a name='step-3-add-howspace-from-the-azure-ad-application-gallery'></a>

## Step 3: Add Howspace from the Microsoft Entra application gallery

Add Howspace from the Microsoft Entra application gallery to start managing provisioning to Howspace. If you have previously setup Howspace for SSO, you can use the same application. However it's recommended that you create a separate app when testing out the integration initially. Learn more about adding an application from the gallery [here](~/identity/enterprise-apps/add-application-portal.md). 

## Step 4: Define who is in scope for provisioning 

[!INCLUDE [create-assign-users-provisioning.md](~/identity/saas-apps/includes/create-assign-users-provisioning.md)]

## Step 5: Configure automatic user provisioning to Howspace 

This section guides you through the steps to configure the Microsoft Entra provisioning service to create, update, and disable users and/or groups in Howspace based on user and/or group assignments in Microsoft Entra ID.

<a name='to-configure-automatic-user-provisioning-for-howspace-in-azure-ad'></a>

### To configure automatic user provisioning for Howspace in Microsoft Entra ID:

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Cloud Application Administrator](~/identity/role-based-access-control/permissions-reference.md#cloud-application-administrator).
1. Browse to **Entra ID** > **Enterprise apps**

	![Screenshot of Enterprise applications blade.](common/enterprise-applications.png)

1. In the applications list, select **Howspace**.

	![Screenshot of the Howspace link in the Applications list.](common/all-applications.png)

1. Select the **Provisioning** tab.

	![Screenshot of Provisioning tab.](common/provisioning.png)

1. Select **+ New configuration**.

	![Screenshot of the New configuration option on the Provisioning page.](common/application-provisioning.png)

1. In the **Tenant URL** field, enter your Howspace Tenant URL. In the **Secret Token** field, enter your Howspace secret token. Select **Test Connection** to ensure Microsoft Entra ID can connect to Howspace. If the connection fails, check that **Enable user synchronization** is selected and saved on the Howspace SCIM card, and that you copied the current token. If you lost the token, select **Rotate token** on the SCIM card to get a new one, and try again.

   ![Screenshot of Provisioning test connection.](common/provisioning-test-connection.png)

1. Select **Create** to create your configuration.

1. Select **Properties** on the **Overview** page.

1. Select the **Edit** icon to edit the properties. Enable notification emails and provide an email to receive quarantine notifications. Enable **Accidental deletions prevention**. Select **Apply** to save the changes.

1. In the **Notification Email** field, enter the email address of a person who should receive the provisioning error notifications and select the **Send an email notification when a failure occurs** check box.

   ![Screenshot of the Provisioning properties.](common/provisioning-properties.png)

1. Select **Attribute Mapping** in the left panel and select **users**.

1. Review the user attributes that are synchronized from Microsoft Entra ID to Howspace in the **Attribute-Mapping** section. The attributes selected as **Matching** properties are used to match the user accounts in Howspace for update operations. If you choose to change the [matching target attribute](~/identity/app-provisioning/customize-application-attributes.md), you need to ensure that the Howspace API supports filtering users based on that attribute. Select the **Save** button to commit any changes.

   |Attribute|Type|Supported for filtering|Required by Howspace|
   |---|---|---|---|
   |userName|String|&check;|&check;|
   |active|Boolean|||
   |name.givenName|String|||
   |name.familyName|String|||
   |phoneNumbers[type eq "mobile"].value|String|||
   |externalId|String|||

   Keep **externalId** mapped from **objectId**, as in the default mapping. When a user is deleted, Microsoft Entra ID changes their **userName**, and Howspace uses **externalId** to keep the user's email address.

1. Under the **Mappings** section, select **Synchronize Microsoft Entra groups to Howspace**.

1. Review the group attributes that are synchronized from Microsoft Entra ID to Howspace in the **Attribute-Mapping** section. The attributes selected as **Matching** properties are used to match the groups in Howspace for update operations. Select the **Save** button to commit any changes.

   |Attribute|Type|Supported for filtering|Required by Howspace|
   |---|---|---|---|
   |displayName|String|&check;|&check;|
   |externalId|String||&check;|
   |members|Reference|||
   
1. To configure scoping filters, refer to the instructions provided in the [Scoping filter article](~/identity/app-provisioning/define-conditional-rules-for-provisioning-user-accounts.md).

1. Use [on-demand provisioning](~/identity/app-provisioning/provision-on-demand.md) to validate sync with a small number of users before deploying more broadly in your organization.

1. When you're ready to provision, select **Start Provisioning** from the **Overview** page.

## Step 6: Monitor your deployment

[!INCLUDE [monitor-deployment.md](~/identity/saas-apps/includes/monitor-deployment.md)]

## More resources

* [Managing user account provisioning for Enterprise Apps](~/identity/app-provisioning/configure-automatic-user-provisioning-portal.md)
* [What is application access and single sign-on with Microsoft Entra ID?](~/identity/enterprise-apps/what-is-single-sign-on.md)

## Related content

* [Learn how to review logs and get reports on provisioning activity](~/identity/app-provisioning/check-status-user-account-provisioning.md)
