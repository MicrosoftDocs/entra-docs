---
title: Configure Awaio for automatic user provisioning with Microsoft Entra ID
description: Learn how to automatically provision and de-provision user accounts from Microsoft Entra ID to Awaio.
ms.topic: how-to
ms.date: 12/10/2026
# Customer intent: As an IT administrator, I want to learn how to automatically provision and deprovision user accounts from Microsoft Entra ID to Awaio so that I can streamline the user management process and ensure that users have the appropriate access to Awaio.
--- 

# Configure Awaio for automatic user provisioning with Microsoft Entra ID

This article describes the steps you need to perform in both Awaio and Microsoft Entra ID to configure automatic user provisioning. When configured, Microsoft Entra ID automatically provisions and de-provisions users to [Awaio](https://www.awaio.com/) using the Microsoft Entra provisioning service. For important details on what this service does, how it works, and frequently asked questions, see [Automate user provisioning and deprovisioning to SaaS applications with Microsoft Entra ID](~/identity/app-provisioning/user-provisioning.md). 


## Capabilities supported
> [!div class="checklist"]
> * Create users in Awaio.
> * Remove users in Awaio when they don't require access anymore.
> * Keep user attributes synchronized between Microsoft Entra ID and Awaio.
> * Code Auth Grant flow authentication supported.

## Prerequisites

The scenario outlined in this article assumes that you already have the following prerequisites:

* [A Microsoft Entra tenant](~/identity-platform/quickstart-create-new-tenant.md). 
* One of the following roles: [Application Administrator](/entra/identity/role-based-access-control/permissions-reference#application-administrator), [Cloud Application Administrator](/entra/identity/role-based-access-control/permissions-reference#cloud-application-administrator), or [Application Owner](/entra/fundamentals/users-default-permissions#owned-enterprise-applications).
* A user account in Awaio with Admin permissions.
* An Awaio subscription. SSO and provisioning with Microsoft are included in every Awaio plan, and both are optional. Awaio also supports sign-in with Google and with email and password.
* **Optional:** Microsoft Entra ID P1 or P2, to assign *groups* to Awaio App. Without P1, you can assign individual users only. Group-based provisioning needs group assignment.


## Step 1: Plan your provisioning deployment
1. Learn about [how the provisioning service works](~/identity/app-provisioning/user-provisioning.md).
1. Determine who's in [scope for provisioning](~/identity/app-provisioning/define-conditional-rules-for-provisioning-user-accounts.md).
1. Determine what data to [map between Microsoft Entra ID and Awaio](~/identity/app-provisioning/customize-application-attributes.md). 

<a name='step-2-configure-Awaio-to-support-provisioning-with-azure-ad'></a>

## Step 2: Configure Awaio to support provisioning with Microsoft Entra ID

1. In Awaio App, browse to **Members** > **Provisioning (SCIM)**, and set up a **Microsoft Entra ID** integration.
1. Choose how long the client secret lasts: one, two or three years.
1. Copy the **Tenant URL**, the **OAuth token endpoint**, the **Client identifier** and the **Client secret**. The client secret is shown only once. If you lose it, select **Add secret** to create a new one.

   ![Screenshot of the Provisioning (SCIM) page in the Awaio admin portal, with the group mappings and the connection details highlighted.](./media/awaio-provisioning-tutorial/scim-provisioning.png)
<a name='step-3-add-Awaio-from-the-azure-ad-application-gallery'></a>

## Step 3: Add Awaio from the Microsoft Entra application gallery

Add Awaio from the Microsoft Entra application gallery to start managing provisioning to Awaio. If you have previously setup Awaio for SSO, you can use the same application. However, we recommend that you create a separate app when testing out the integration initially. Learn more about adding an application from the gallery [here](~/identity/enterprise-apps/add-application-portal.md). 

## Step 4: Define who is in scope for provisioning 

[!INCLUDE [create-assign-users-provisioning.md](~/identity/saas-apps/includes/create-assign-users-provisioning.md)]

## Step 5: Configure automatic user provisioning to Awaio in Microsoft Entra ID

<a name='to-configure-automatic-user-provisioning-for-Awaio-in-azure-ad'></a>

### To configure automatic user provisioning for Awaio in Microsoft Entra ID:

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Cloud Application Administrator](~/identity/role-based-access-control/permissions-reference.md#cloud-application-administrator).
1. Browse to **Entra ID** > **Enterprise apps**

	![Screenshot of Enterprise applications blade.](common/enterprise-applications.png)

1. In the applications list, select **Awaio**.

	![Screenshot of the Awaio link in the Applications list.](common/all-applications.png)

1. Select the **Provisioning** tab.

	![Screenshot of Provisioning tab,](common/provisioning.png)

1. Select **+ New configuration**.

	![Screenshot of Provisioning tab automatic.](common/application-provisioning.png)

1. select **OAuth2 Client Credentials Grant** as the authentication method, input the **Tenant URL**, the **OAuth token endpoint**, the **Client identifier** and the **Client secret** which you have copied from Awaio. Select **Test Connection** to ensure Microsoft Entra ID can connect to Awaio. If the connection fails, ensure your Awaio account has the required admin permissions and try again.

1. Select **Create** to create your configuration.

1. Select **Properties** on the **Overview** page.

1. Select the **Edit** icon to edit the properties. Enable notification emails and provide an email to receive quarantine notifications. Enable **Accidental deletions prevention**. Select **Apply** to save the changes.

   ![Screenshot of Provisioning properties.](common/provisioning-properties.png)

1. Select **Attribute Mapping** in the left panel and select **users**.

1. Review the user attributes that are synchronized from Microsoft Entra ID to Awaio in the **Attribute-Mapping** section. The attributes selected as **Matching** properties are used to match the user accounts in Awaio for update operations. If you choose to change the [matching target attribute](~/identity/app-provisioning/customize-application-attributes.md), you need to ensure that the Awaio API supports filtering users based on that attribute. Select the **Save** button to commit any changes.

   |Attribute|Type|Supported for filtering|Required by Awaio|
   |---|---|---|---|
   |userName|String|&check;|&check;
   |emails[type eq "work"].value|String|&check;
   |name.givenName|String||&check; 
   |name.familyName|String||&check;  
   |externalId|String||&check;
   |members|String||&check;
   |displayname|String||&check; |
	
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
