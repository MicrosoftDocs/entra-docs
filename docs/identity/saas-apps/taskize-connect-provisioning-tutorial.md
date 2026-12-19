---
title: Configure Taskize Connect for automatic user provisioning with Microsoft Entra ID
description: Learn how to automatically provision and de-provision user accounts from Microsoft Entra ID to Taskize Connect.
ms.topic: how-to
ms.date: 12/15/2026
# Customer intent: As an IT administrator, I want to learn how to automatically provision and deprovision user accounts from Microsoft Entra ID to Taskize Connect so that I can streamline the user management process and ensure that users have the appropriate access to Taskize Connect.
--- 

# Configure Taskize Connect for automatic user provisioning with Microsoft Entra ID

This article describes the steps you need to perform in both Taskize Connect and Microsoft Entra ID to configure automatic user provisioning. When configured, Microsoft Entra ID automatically provisions and de-provisions users and groups to [Taskize Connect](https://www.taskize.com/) using the Microsoft Entra provisioning service. For important details on what this service does, how it works, and frequently asked questions, see [Automate user provisioning and deprovisioning to SaaS applications with Microsoft Entra ID](~/identity/app-provisioning/user-provisioning.md). 

>[!IMPORTANT]
> To improve the security posture of application provisioning, Microsoft is retiring the **OAuth 2.0 Authorization Code Grant** for this application. **Migrate affected provisioning jobs to Workload Identity based  or Client Credential Grant authentication by March 31, 2027**, to avoid disruption to provisioning. After this date, provisioning jobs that continue to use Authorization Code Grant might stop working and could eventually be removed from the service. **This change doesn't affect SSO.** Existing provisioned users can continue signing in, but new users won't be provisioned and changes to existing users and groups won't be synchronized while provisioning isn't functioning.

## Capabilities Supported
> [!div class="checklist"]
> * Create users in Taskize Connect.
> * Remove users in Taskize Connect when they don't require access anymore.
> * Keep user attributes synchronized between Microsoft Entra ID and Taskize Connect.
> * Provision groups and group memberships in Taskize Connect
> * [Single sign-on](taskize-connect-tutorial.md) to Taskize Connect (recommended).
> * OAuth2 Client Credentials Grant authentication supported.

## Prerequisites

The scenario outlined in this article assumes that you already have the following prerequisites:

* [A Microsoft Entra tenant](~/identity-platform/quickstart-create-new-tenant.md). 
* One of the following roles: [Application Administrator](/entra/identity/role-based-access-control/permissions-reference#application-administrator), [Cloud Application Administrator](/entra/identity/role-based-access-control/permissions-reference#cloud-application-administrator), or [Application Owner](/entra/fundamentals/users-default-permissions#owned-enterprise-applications). 
* A [Taskize Connect](https://www.taskize.com/) tenant.
* A user account in Taskize Connect with Admin permission.

## Step 1: Plan your provisioning deployment
1. Learn about [how the provisioning service works](~/identity/app-provisioning/user-provisioning.md).
1. Determine who's in [scope for provisioning](~/identity/app-provisioning/define-conditional-rules-for-provisioning-user-accounts.md).
1. Determine what data to [map between Microsoft Entra ID and Taskize Connect](~/identity/app-provisioning/customize-application-attributes.md). 

<a name='step-2-configure-taskize-connect-to-support-provisioning-with-azure-ad'></a>

## Step 2: Configure Taskize Connect to support provisioning with Microsoft Entra ID

To configure Taskize Connect to support provisioning with Microsoft Entra ID, contact [Taskize Connect support team](mailto:support@taskize.com).

<a name='step-3-add-taskize-connect-from-the-azure-ad-application-gallery'></a>

## Step 3: Add Taskize Connect from the Microsoft Entra application gallery

Add Taskize Connect from the Microsoft Entra application gallery to start managing provisioning to Taskize Connect. If you have previously setup Taskize Connect for SSO, you can use the same application. However, we recommend that you create a separate app when testing out the integration initially. Learn more about adding an application from the gallery [here](~/identity/enterprise-apps/add-application-portal.md).

## Step 4: Define who is in scope for provisioning 

[!INCLUDE [create-assign-users-provisioning.md](~/identity/saas-apps/includes/create-assign-users-provisioning.md)]

## Step 5: Configure automatic user provisioning to Taskize Connect 

This section guides you through the steps to configure the Microsoft Entra provisioning service to create, update, and disable users and/or groups in Taskize Connect based on user and/or group assignments in Microsoft Entra ID.

<a name='to-configure-automatic-user-provisioning-for-taskize-connect-in-azure-ad'></a>

### To configure automatic user provisioning for Taskize Connect in Microsoft Entra ID:

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Cloud Application Administrator](~/identity/role-based-access-control/permissions-reference.md#cloud-application-administrator).
1. Browse to **Entra ID** > **Enterprise apps**

	![Enterprise applications blade](common/enterprise-applications.png)

1. In the applications list, select **Taskize Connect**.

	![The Taskize Connect link in the Applications list](common/all-applications.png)

1. Select the **Provisioning** tab.

	![Provisioning tab](common/provisioning.png)

1. Select **+ New configuration**.

	![Screenshot of Provisioning tab automatic.](common/application-provisioning.png)

1. If you selected **OAuth2 client credentials grant** as the authentication method, input the **Tenant URL**, the **Client identifier**, the **Client secret** and the **OAuth token endpoint** which you have copied from Taskize Connect.

   ![Screenshot of showing the test connection.](./media/taskize-connect-provisioning-tutorial/oauth2-entra-configuration.png)

1. Select **Test Connection** to ensure Microsoft Entra ID can connect toTaskize Connect. If the connection fails, ensure yourTaskize Connect account has Admin permissions and try again.

1. Select **Create** to create your configuration.

1. Select **Properties** on the **Overview** page.

1. Select the **Edit** icon to edit the properties. Enable notification emails and provide an email to receive quarantine emails. Enable accidental deletions prevention. Select **Apply** to save the changes.

   ![Screenshot of Provisioning properties.](common/provisioning-properties.png)

1. Select **Attribute Mapping** in the left panel and select **users**.

1. Review the user attributes that are synchronized from Microsoft Entra ID to Taskize Connect in the **Attribute-Mapping** section. The attributes selected as **Matching** properties are used to match the user accounts in Taskize Connect for update operations. If you choose to change the [matching target attribute](~/identity/app-provisioning/customize-application-attributes.md), you need to ensure that the Taskize Connect API supports filtering users based on that attribute. Select the **Save** button to commit any changes.

   |Attribute|Type|Supported for filtering|
   |---|---|---|
   |userName|String|&check;
   |active|Boolean|   
   |displayName|String|
   |name.formatted|String|
   |externalId|String|
   
1. Select **Groups**.

1. Review the group attributes that are synchronized from Microsoft Entra ID to Taskize Connect in the **Attribute-Mapping** section. The attributes selected as **Matching** properties are used to match the groups in Taskize Connect for update operations. Select the **Save** button to commit any changes.

      |Attribute|Type|Supported for filtering|
      |---|---|---|
      |displayName|String|&check;
      |externalId|String|
      |members|Reference|

1. To configure scoping filters, refer to the following instructions provided in the [Scoping filter article](~/identity/app-provisioning/define-conditional-rules-for-provisioning-user-accounts.md).

1. Use [on-demand provisioning](~/identity/app-provisioning/provision-on-demand.md) to validate sync with a small number of users before deploying more broadly in your organization.  

1. When you're ready to provision, select **Start Provisioning** from the **Overview** page.

## Step 6: Monitor your deployment

[!INCLUDE [monitor-deployment.md](~/identity/saas-apps/includes/monitor-deployment.md)]

## More resources

* [Managing user account provisioning for Enterprise Apps](~/identity/app-provisioning/configure-automatic-user-provisioning-portal.md)
* [What is application access and single sign-on with Microsoft Entra ID?](~/identity/enterprise-apps/what-is-single-sign-on.md)

## Related content

* [Learn how to review logs and get reports on provisioning activity](~/identity/app-provisioning/check-status-user-account-provisioning.md)
