---
title: Configure Uber for automatic user provisioning with Microsoft Entra ID
description: Learn how to automatically provision and de-provision user accounts from Microsoft Entra ID to Uber.
ms.topic: how-to
ms.date: 12/10/2026
# Customer intent: As an IT administrator, I want to learn how to automatically provision and deprovision user accounts from Microsoft Entra ID to Uber so that I can streamline the user management process and ensure that users have the appropriate access to Uber.
--- 

# Configure Uber for automatic user provisioning with Microsoft Entra ID

This article describes the steps you need to perform in both Uber and Microsoft Entra ID to configure automatic user provisioning. When configured, Microsoft Entra ID automatically provisions and de-provisions users to [Uber](https://www.uber.com/) using the Microsoft Entra provisioning service. For important details on what this service does, how it works, and frequently asked questions, see [Automate user provisioning and deprovisioning to SaaS applications with Microsoft Entra ID](~/identity/app-provisioning/user-provisioning.md). 

> [!IMPORTANT]
> To improve the security posture of application provisioning, Microsoft is retiring the **OAuth 2.0 Authorization Code Grant** for this application. **Migrate affected provisioning jobs to Workload Identity based  or Client Credential Grant authentication by March 31, 2027**, to avoid disruption to provisioning. After this date, provisioning jobs that continue to use Authorization Code Grant might stop working and could eventually be removed from the service. **This change doesn't affect SSO.** Existing provisioned users can continue signing in, but new users won't be provisioned and changes to existing users and groups won't be synchronized while provisioning isn't functioning.

## Capabilities supported
> [!div class="checklist"]
> * Create users in Uber.
> * Remove users in Uber when they don't require access anymore.
> * Keep user attributes synchronized between Microsoft Entra ID and Uber.
> * Client Credentials Grant and Workload Identity based authentication supported.

## Prerequisites

The scenario outlined in this article assumes that you already have the following prerequisites:

* [A Microsoft Entra tenant](~/identity-platform/quickstart-create-new-tenant.md). 
* One of the following roles: [Application Administrator](/entra/identity/role-based-access-control/permissions-reference#application-administrator), [Cloud Application Administrator](/entra/identity/role-based-access-control/permissions-reference#cloud-application-administrator), or [Application Owner](/entra/fundamentals/users-default-permissions#owned-enterprise-applications). 
* You must be onboarded to an [Uber for Business](https://business.uber.com/) organization and have Admin access to it.


## Step 1: Plan your provisioning deployment
1. Learn about [how the provisioning service works](~/identity/app-provisioning/user-provisioning.md).
1. Determine who's in [scope for provisioning](~/identity/app-provisioning/define-conditional-rules-for-provisioning-user-accounts.md).
1. Determine what data to [map between Microsoft Entra ID and Uber](~/identity/app-provisioning/customize-application-attributes.md). 

<a name='step-2-configure-uber-to-support-provisioning-with-azure-ad'></a>

## Step 2: Configure Uber to support provisioning with Microsoft Entra ID

Before you start the setup, below are the requirements to enable SCIM provisioning end to end.

1. You must be onboarded to an [Uber for Business](https://business.uber.com/) organization and have Admin access to it.
1. You must allow syncing via identity providers, you can find this by hovering your mouse above your profile photo in the top right corner and navigating to  **Settings** > **Integrations section** > **toggle Allow**
1. Grab your `organization-id` and replace it in `https://api.uber.com/v1/scim/organizations/{organization-id}/v2` to create your **Tenant Url**. This Tenant Url is to be entered in the Provisioning tab of your Uber application. 

   ![Screenshot of Grab Organization ID.](media/uber-provisioning-tutorial/organization-id.png)

<a name='step-3-add-uber-from-the-azure-ad-application-gallery'></a>

## Step 3: Add Uber from the Microsoft Entra application gallery

Add Uber from the Microsoft Entra application gallery to start managing provisioning to Uber. If you have previously setup Uber for SSO, you can use the same application. However, we recommend that you create a separate app when testing out the integration initially. Learn more about adding an application from the gallery [here](~/identity/enterprise-apps/add-application-portal.md). 

## Step 4: Define who is in scope for provisioning 

[!INCLUDE [create-assign-users-provisioning.md](~/identity/saas-apps/includes/create-assign-users-provisioning.md)]

## Step 5: Configure automatic user provisioning to Uber 

This section guides you through the steps to configure the Microsoft Entra provisioning service to create, update, and disable users in Uber based on user assignments in Microsoft Entra ID.

<a name='to-configure-automatic-user-provisioning-for-uber-in-azure-ad'></a>

### Configure automatic user provisioning for Uber in Microsoft Entra ID

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Cloud Application Administrator](~/identity/role-based-access-control/permissions-reference.md#cloud-application-administrator).
1. Browse to **Entra ID** > **Enterprise apps**

	![Screenshot of Enterprise applications blade.](common/enterprise-applications.png)

1. In the applications list, select **Uber**.

	![Screenshot of the Uber link in the Applications list.](common/all-applications.png)

1. Select the **Provisioning** tab.

	![Screenshot of Provisioning tab,](common/provisioning.png)

1. Select **+ New configuration**.

	![Screenshot of Provisioning tab automatic.](common/application-provisioning.png)

1. Under **Authentication** method, choose either **workload identity based authentication** option or **client credentials grant** from dropdown.

1. If you selected the **workload identity based authentication** option, perform the below steps:

   ![Screenshot showing the workload identity based authentication.](./media/uber-provisioning-tutorial/authentication.png)

   1. In the **Application API URL**, paste the application API URL value.
   1. Register a new workload identity or select one already configured for this integration.
   1. Keep the Entra configuration open. Copy the **Token Issuer**, **JWKS URL**, **Subject** **Audience**, and **Authorized Party** values from it into Uber.
   1. In the **OAuth token endpoint** and **Client identifier** fields, please input their respective values, please refer to the [Microsoft’s
workload identity setup guide](https://github.com/AzureAD/SCIMReferenceCode/blob/master/Workload-Identity-Federation-for-SCIM-Provisioning.md#wif-configuration-flow-3-step-admin-setup).

1. If you selected **OAuth2 Client Credentials Grant** as the authentication method, input the **Tenant URL**, the **OAuth token endpoint**, the **Client identifier** and the **Client secret** which you have copied from Uber.

1. Select **Test Connection** to ensure Microsoft Entra ID can connect to Uber. If the connection fails, ensure your Uber account has Admin permissions and try again.


1. Select **Create** to create your configuration.

1. Select **Properties** on the **Overview** page.

1. Select the **Edit** icon to edit the properties. Enable notification emails and provide an email to receive quarantine notifications. Enable **Accidental deletions prevention**. Select **Apply** to save the changes.

   ![Screenshot of Provisioning properties.](common/provisioning-properties.png)

1. Select **Attribute Mapping** in the left panel and select **users**.

1. Review the user attributes that are synchronized from Microsoft Entra ID to Uber in the **Attribute-Mapping** section. The attributes selected as **Matching** properties are used to match the user accounts in Uber for update operations. If you choose to change the [matching target attribute](~/identity/app-provisioning/customize-application-attributes.md), you need to ensure that the Uber API supports filtering users based on that attribute. Select the **Save** button to commit any changes.

   |Attribute|Type|Supported for filtering|Required by Uber|
   |---|---|---|---|
   |userName|String|&check;|&check;
   |active|Boolean||&check;
   |name.givenName|String||&check; 
   |name.familyName|String||&check;  
   |externalId|String||&check;
   |urn:ietf:params:scim:schemas:extension:enterprise:2.0:User:employeeNumber|String|||
	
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
