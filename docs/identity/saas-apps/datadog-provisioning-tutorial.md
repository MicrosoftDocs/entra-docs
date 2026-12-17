---
title: Configure Datadog for automatic user provisioning with Microsoft Entra ID
description: Learn how to automatically provision and de-provision user accounts from Microsoft Entra ID to Datadog.
ms.topic: how-to
ms.date: 12/02/2026
# Customer intent: As an IT administrator, I want to learn how to automatically provision and deprovision user accounts from Microsoft Entra ID to Datadog so that I can streamline the user management process and ensure that users have the appropriate access to Datadog.
--- 

# Configure Datadog for automatic user provisioning with Microsoft Entra ID

This article describes the steps you need to perform in both Datadog and Microsoft Entra ID to configure automatic user provisioning. When configured, Microsoft Entra ID automatically provisions and de-provisions users to [Datadog](https://www.datadog.com/) using the Microsoft Entra provisioning service. For important details on what this service does, how it works, and frequently asked questions, see [Automate user provisioning and deprovisioning to SaaS applications with Microsoft Entra ID](~/identity/app-provisioning/user-provisioning.md). 


## Supported capabilities

Datadog supports the following provisioning and access capabilities:

> [!div class="checklist"]
> * Create users in Datadog.
> * Remove users in Datadog when they don't require access anymore.
> * Keep user attributes synchronized between Microsoft Entra ID and Datadog.
> * [Single sign-on](datadog-tutorial.md) to Datadog (recommended).
> * long lived bearer token and workload identity federation (WIF) authentication supported.

> [!NOTE]
> Group provisioning is turned off by default. To provision groups and group memberships to Datadog, enable group provisioning under **Mappings** in your Datadog provisioning configuration. For steps, see [Configure automatic user provisioning to Datadog](#step-5-configure-automatic-user-provisioning-to-datadog).

## Prerequisites

The scenario outlined in this article assumes that you already have the following prerequisites:

* [A Microsoft Entra tenant](~/identity-platform/quickstart-create-new-tenant.md) 
* One of the following roles: [Application Administrator](/entra/identity/role-based-access-control/permissions-reference#application-administrator), [Cloud Application Administrator](/entra/identity/role-based-access-control/permissions-reference#cloud-application-administrator), or [Application Owner](/entra/fundamentals/users-default-permissions#owned-enterprise-applications).
* A user account in Datadog with Admin permissions.

## Step 1: Plan your provisioning deployment

Before you configure provisioning, complete the following planning tasks:

* Learn about [how the provisioning service works](~/identity/app-provisioning/user-provisioning.md).
* Determine who's in [scope for provisioning](~/identity/app-provisioning/define-conditional-rules-for-provisioning-user-accounts.md).
* Determine what data to [map between Microsoft Entra ID and Datadog](~/identity/app-provisioning/customize-application-attributes.md).

<a name='step-2-configure-datadog-to-support-provisioning-with-azure-ad'></a>

## Step 2: Configure Datadog to support provisioning with Microsoft Entra ID
Contact Datadog support to configure Datadog to support provisioning with Microsoft Entra ID.

<a name='step-3-add-datadog-from-the-azure-ad-application-gallery'></a>

## Step 3: Add Datadog from the Microsoft Entra application gallery

Add Datadog from the Microsoft Entra application gallery to start managing provisioning to Datadog. If you have previously setup Datadog for SSO you can use the same application. However it's recommended that you create a separate app when testing out the integration initially. Learn more about how to [add an application from the gallery](~/identity/enterprise-apps/add-application-portal.md). 

## Step 4: Define who is in scope for provisioning 

Use the following steps to define which users and groups are included in provisioning:

[!INCLUDE [create-assign-users-provisioning.md](~/identity/saas-apps/includes/create-assign-users-provisioning.md)]

## Step 5: Configure automatic user provisioning to Datadog 

The following procedure explains how to configure the Microsoft Entra provisioning service to create, update, and disable users in Datadog based on user assignments in Microsoft Entra ID.

<a name='to-configure-automatic-user-provisioning-for-datadog-in-azure-ad'></a>

### To configure automatic user provisioning for Datadog in Microsoft Entra ID:

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as at least a [Cloud Application Administrator](~/identity/role-based-access-control/permissions-reference.md#cloud-application-administrator).
1. Browse to **Entra ID** > **Enterprise apps**

	![Screenshot of Enterprise applications blade.](common/enterprise-applications.png)

1. In the applications list, select **Datadog**.

	![Screenshot of the Datadog link in the Applications list.](common/all-applications.png)

1. Select the **Provisioning** tab.

	![Screenshot of Provisioning tab.](common/provisioning.png)

1. Set **+ New configuration**.

	![Screenshot of Provisioning tab automatic.](common/application-provisioning.png)

1.  Under **Authentication** method, choose the **workload identity based authentication** option.

	![Screenshot of showing the workload identity based authentication.](./media/datadog-provisioning-tutorial/authentication.png)

1. In the **Application API URL**, paste the application API URL value.
1. Register a new workload identity or select one already configured for this integration.
1. Keep the Entra configuration open. Copy the **Token Issuer**, **JWKS URL**, **Subject** **Audience**, and **Authorized Party** values from it into Datadog.

1. In the **OAuth token endpoint** and **Client identifier** fields, please input their respective values, please refer to the [Microsoft’s
workload identity setup guide](https://github.com/AzureAD/SCIMReferenceCode/blob/master/Workload-Identity-Federation-for-SCIM-Provisioning.md#wif-configuration-flow-3-step-admin-setup).

1. Select **Test Connection** to ensure Microsoft Entra ID can connect to Datadog. If the connection fails, ensure your Datadog account has Admin permissions and try again.

1. For **Long lived bearer token** authentication method, in the **Tenant URL** field, input your Datadog Tenant URL and Secret Token. Select **Test Connection** to ensure Microsoft Entra ID can connect to Datadog. If the connection fails, ensure your Datadog account has the required admin permissions and try again.

   ![Screenshot of Provisioning test connection.](common/provisioning-test-connection.png)

1. Select **Create** to create your configuration.	

1. Select **Properties** in the **Overview** page. 

1. Select the pencil to edit the properties. Enable notification emails and provide an email to receive quarantine emails. Enable accidental deletions prevention. Select **Apply** to save the changes.

   ![Screenshot of Provisioning properties.](common/provisioning-properties.png)

1. Select **Attribute Mapping** in the left panel and select **users**.

1. Review the user attributes that are synchronized from Microsoft Entra ID to Datadog in the **Attribute-Mapping** section. The attributes selected as **Matching** properties are used to match the user accounts in Datadog for update operations. If you choose to change the [matching target attribute](~/identity/app-provisioning/customize-application-attributes.md), you need to ensure that the Datadog API supports filtering users based on that attribute. Select the **Save** button to commit any changes.

   |Attribute|Type|Supported for filtering|Required by Datadog|
   |---|---|---|---|
   |userName|String|&check;|&check;|
   |active|Boolean|||
   |title|string|||
   |emails[type eq "work"].value|String|||
   |name.formatted|String|||

1. **Optional**: To provision groups to Datadog, enable group provisioning. Group provisioning is turned off by default.

   1. Under the **Mappings** section, select **Provision Microsoft Entra ID Groups**.
   1. Set **Enabled** to **Yes**.
   1. Select **Save**.

   > [!NOTE]
   > If you don't enable group provisioning, only users are provisioned to Datadog. Existing user provisioning isn't affected by this setting.

1. Review the group attributes that are synchronized from Microsoft Entra ID to Datadog in the **Attribute-Mapping** section. The attributes selected as **Matching** properties are used to match the groups in Datadog for update operations. Select the **Save** button to commit any changes.

   |Attribute|Type|Supported for filtering|Required by Datadog|
   |---|---|---|---|
   |displayName|String|&check;|&check;|
   |externalId|String|||
   |members|Reference|||

1. To configure scoping filters, see the [Define scoping filters for provisioning user accounts](~/identity/app-provisioning/define-conditional-rules-for-provisioning-user-accounts.md).

1. Use [on-demand provisioning](~/identity/app-provisioning/provision-on-demand.md) to validate sync with a small number of users before deploying more broadly in your organization.  

1. When you're ready to provision, select **Start Provisioning** from the **Overview** page. 

## Step 6: Monitor your deployment

After you enable provisioning, use the following guidance to monitor sync activity and troubleshoot issues:

[!INCLUDE [monitor-deployment.md](~/identity/saas-apps/includes/monitor-deployment.md)]

## Additional resources

* [Managing user account provisioning for Enterprise Apps](~/identity/app-provisioning/configure-automatic-user-provisioning-portal.md)
* [What is application access and single sign-on with Microsoft Entra ID?](~/identity/enterprise-apps/what-is-single-sign-on.md)

## Related content

For related guidance, see the following article:

* [Learn how to review logs and get reports on provisioning activity](~/identity/app-provisioning/check-status-user-account-provisioning.md)
