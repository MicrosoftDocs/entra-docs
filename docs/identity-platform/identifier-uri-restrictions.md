---
title: Restrictions on identifier URIs of Microsoft Entra applications
description: Understand why an app management policy may block the addition of an identifier URI, and learn more about the policy and the restrictions it enforces on identifier URIs
ms.date: 12/05/2026
ms.service: identity-platform
ms.topic: concept-article
ai-usage: ai-assisted
#Customer intent: As a developer integrating with the Microsoft identity platform, I want to understand why an app management policy blocked the addition of an identifier URI I tried to add, and learn more about the policy and the restrictions it enforces on identifier URIs.
---

# Restrictions on identifier URIs of Microsoft Entra applications

The [`identifierUri`](#what-are-identifier-uris) - also referred to as `Application ID URI` - property of a Microsoft Entra application is a property typically configured on resource (API) applications. Configuring this property securely is critical to the resource's security.

## Secure patterns

[!INCLUDE [active-directory-identifierUri](~/includes/entra-identifier-uri-patterns.md)]

## Enforcing secure patterns with policy

Microsoft has introduced a security setting that protects against insecure configuration of identifier URIs (also called 'App ID URIs') on Microsoft Entra applications.   This security setting ensures that newly added URIs on v1 applications comply with the [secure patterns](#secure-patterns) outlined above.

### Policy behavior

When this setting is enabled, the secure patterns are strictly enforced.   When enabled, if anyone in your organization tries to add an identifier URI that doesn't comply with the [secure patterns](#secure-patterns), they'll receive an error like:

```Failed to add identifier URI {uri}. All newly added URIs must contain a tenant verified domain, tenant ID, or app ID, as per the default tenant policy of your organization. See https://aka.ms/identifier-uri-addition-error for more information on this error.```

Applications that are configured to use v2.0 Entra ID tokens, by setting the `api.requestedAccessTokenVersion` property of the application to `2`, are exempted by default.  Applications that are configured to use the SAML protocol for SSO, by setting the `preferredSingleSignOnMode` property of the service principal to `SAML`, are also exempted by default.

Existing identifier URIs already configured on the app won't be affected, and all apps will continue to function as normal. This will only affect new updates to Microsoft Entra app configurations.

When it isn't enabled, some insecure patterns can still be used. For example, URIs of the format `api://{string}` can still be added.  However, even when the setting is disabled, a tenant verified or initial domain may still be required in some scenarios - for example, when using the `https://` scheme.

### Enabling and managing the policy

Microsoft might have already enabled this policy in your organization to improve its security. Check its configuration in the Microsoft Entra admin center:

1. Open [Application policies in the Microsoft Entra admin center](https://entra.microsoft.com/#view/Microsoft_AAD_RegisteredApps/AppPolicies.ReactView). You can also browse to **Entra ID** > **Enterprise apps** > **Application policies**.
1. Under **Identifier URI restrictions**, select **Block identifier URIs without unique tenant identifiers**. This setting corresponds to the `uriAdditionWithoutUniqueTenantIdentifier` restriction.
1. Review **Status** to see whether the policy is on. Review **Applies to**, any exclusions, and **Only apply to apps created after** to understand its scope.

If **Mode** is shown, **Enforce mode (block operations)** enforces the restriction, while **Report mode (log but don't block)** only logs operations.

Even if Microsoft enabled the policy, your administrator retains control over it. Use the **Microsoft Entra admin center** instructions in [Configure app management policies](~/identity/enterprise-apps/configure-app-management-policies.md), including its [prerequisites](~/identity/enterprise-apps/configure-app-management-policies.md#prerequisites). Select **Block identifier URIs without unique tenant identifiers** when following those instructions:

- [Enable a restriction for all applications](~/identity/enterprise-apps/configure-app-management-policies.md#enable-a-restriction-for-all-applications) to turn on the protection (**recommended**).
- [Grant an exception to an application](~/identity/enterprise-apps/configure-app-management-policies.md#grant-an-exception-to-an-application) to exclude a specific app.
- [Grant an exception to a user or service](~/identity/enterprise-apps/configure-app-management-policies.md#grant-an-exception-to-a-user-or-service) to exclude calls made by a user or service principal. This procedure requires additional roles.

To disable the protection, set **Status** to **Off** and save your changes (**not recommended**). Prefer a scoped exception for a blocked business scenario.

Microsoft won't enable the policy in your organization if it detects processes that might be disrupted by the change. An administrator can enable it using the same admin-center instructions.

### Guidance for developers

Read this section if you're a developer, and you're trying to add an identifier URI (also known as app ID URI) to a Microsoft Entra API that you own, but you received [this error](#policy-behavior).

There are three possible ways that you can add an identifier URI to your app. We recommend them in the following order:

1.  Use one of the [secure URI patterns](#secure-patterns)
1. If you encountered this error, it means your API currently uses v1.0 tokens. You can unblock yourself by updating your service to accept v2.0 tokens. V2.0 tokens are similar to v1.0, but there are some [differences](/entra/identity-platform/access-token-claims-reference). Once your service is able to handle v2.0 tokens, you can update your app configuration so that Microsoft Entra sends them v2.0 tokens. An easy way to do this is through the manifest editor in the [Microsoft Entra admin center App registrations experience](https://aka.ms/ra/prod):

    :::image type="content" source="media/identifier-uri-restrictions/update-access-token-version-cropped.png" alt-text="Screenshot of update token version experience." lightbox="media/identifier-uri-restrictions/update-access-token-version.png":::

    However, you should **proceed with caution when making this change**. This is because once the app has been updated to the v2.0 token format, it won't be able to switch back to v1.0 tokens if it has noncompliant identifier URIs configured, unless it's been granted an exemption (see option 3).
1. If you need to add a noncompliant identifier URI to your app before you're able to update to the v2.0 token format, ask your administrator to [grant your app an exception using the Microsoft Entra admin center](~/identity/enterprise-apps/configure-app-management-policies.md#grant-an-exception-to-an-application). For this policy, select **Block identifier URIs without unique tenant identifiers**.

## Additional security settings

Microsoft also offers a more restrictive security policy on the `identifierUris` property. This more restrictive policy is called `nonDefaultUriAddition`.

When this protection is enabled, new custom identifier URIs can't be added to any application in that organization, except for in known secure scenarios. Specifically, if any of the following conditions are met, an identifier URI can still be added:

- The identifier URI being added to the app is one of the 'default' URIs, meaning it is in the format of `api://{appId}` or `api://{tenantId}/{appId}`
- The app accepts `v2.0` Entra tokens. This is true if the app's `api.requestedAccessTokenVersion` property is set to `2`.
- The app uses the SAML protocol for single sign-on (SSO). This is true if the service principal for the app has its `preferredSingleSignOnMode` property set to `SAML`.
- An administrator has granted an [exception to the app](~/identity/enterprise-apps/configure-app-management-policies.md#grant-an-exception-to-an-application), or to the [user or service performing the addition](~/identity/enterprise-apps/configure-app-management-policies.md#grant-an-exception-to-a-user-or-service).

Once this protection is enabled, if anyone in your organization attempts to add a custom identifier URI to a v1 application, they'll receive an error like:

```The newly added URI {uri} must comply with the format 'api://{appId}' or 'api://{tenantId}/{appId}' as per the default app management policy of your organization. If the requestedAccessTokenVersion is set to 2, this restriction may not apply. See https://aka.ms/identifier-uri-addition-error for more information on this error.```

This more restrictive policy can help protect your organization from common token validation errors in the `audience` claim. We recommend enabling it if possible, but Microsoft won't enable it on your behalf.

To check or manage this restriction, open [Application policies in the Microsoft Entra admin center](https://entra.microsoft.com/#view/Microsoft_AAD_RegisteredApps/AppPolicies.ReactView). Under **Identifier URI restrictions**, select **Block custom identifier URIs**. Review **Status** and the scope settings as described in [Enabling and managing the policy](#enabling-and-managing-the-policy).

Follow the **Microsoft Entra admin center** instructions to [enable the restriction](~/identity/enterprise-apps/configure-app-management-policies.md#enable-a-restriction-for-all-applications), [grant an app an exception](~/identity/enterprise-apps/configure-app-management-policies.md#grant-an-exception-to-an-application), or [grant a user or service an exception](~/identity/enterprise-apps/configure-app-management-policies.md#grant-an-exception-to-a-user-or-service). Select **Block custom identifier URIs** for this restriction. To disable it, set **Status** to **Off** and save your changes (**not recommended**).

## FAQ

### What are identifier URIs?

Identifier URIs (also called 'App ID URIs') allow a resource (API) developer to specify a string value for their application as its identifier. Clients who acquire a token for the API can use this string value during an OAuth request. For example, if an API had configured an identifier URI of `https://api.contoso.com`, then clients of the API could specify that value in OAuth requests to Microsoft Entra. This identifier URI is used as the audience claim in v1.0 access tokens.

Identifier URIs are configured using the 'Expose an API' page in [App registrations](https://aka.ms/ra/prod). In App registrations, the identifier URI is referred to as an application ID URI; this is synonymous with identifier URI.

:::image type="content" source="media/identifier-uri-restrictions/screenshot-of-app-id-uri-configuration-experience-cropped.png" alt-text="Screenshot of identifier URI configuration experience." lightbox="media/identifier-uri-restrictions/screenshot-of-app-id-uri-configuration-experience.png":::

### How do these policies work?

The restrictions are configured through your organization's [app management policies](~/identity/enterprise-apps/configure-app-management-policies.md). An administrator can check their status, turn them on or off, and grant exceptions in [Application policies in the Microsoft Entra admin center](https://entra.microsoft.com/#view/Microsoft_AAD_RegisteredApps/AppPolicies.ReactView).

For the policy names and where to check their configuration, see [Enabling and managing the policy](#enabling-and-managing-the-policy) and [Additional security settings](#additional-security-settings).

### Why am I hitting this error when configuring my SAML application?

SAML applications are exempt from the identifier URI restrictions by default.  However, they must be explicitly indicated as SAML applications in order for the exemption to apply.

If the SAML setup was configured using the 'Single Sign On' page of 'Enterprise applications', then the app will automatically be indicated as a SAML app.  If not, you can indicate the app as a SAML app by setting the `preferredSingleSignOn` mode property of the service principal to `SAML`.

To do this, make the following request.  You can get the object ID of the service principal from the [Enterprise applications experience](https://entra.microsoft.com/#view/Microsoft_AAD_IAM/StartboardApplicationsMenuBlade/~/AppAppsPreview).

```http
PATCH https://graph.microsoft.com/v1.0/servicePrincipals/{objectIdOfServicePrincipal}
```

```json
{
    "preferredSingleSignOnMode": "SAML"
}
```
