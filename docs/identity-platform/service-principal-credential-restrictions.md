---
title: Restrictions on service principal credentials in Microsoft Entra ID
description: Learn why Microsoft Entra ID blocks credentials on foreign service principals, how to check the policy, and how to manage exceptions in the admin center.
ms.date: 12/07/2026
ms.topic: concept-article
ms.reviewer: arcrowe
ai-usage: ai-generated
# Customer intent: As an administrator or developer, I want to understand why adding a credential to a foreign service principal is blocked and how to manage the restriction without weakening protection for my tenant.
---

# Restrictions on service principal credentials in Microsoft Entra ID

Microsoft Entra ID provides an app management policy that blocks the addition of credentials to *foreign service principals*. A foreign service principal is a service principal in your tenant whose backing application is registered in another tenant.

A credential added directly to a service principal can authenticate the application only in the tenant that contains that service principal. It doesn't work in other tenants where the application has service principals.

Microsoft is enabling **Block foreign service principal credentials** by default in all tenants beginning December 7, 2026. The rollout is gradual, so not all tenants have the policy enabled on that date. Your administrator can [check its status and manage exceptions](#enable-and-manage-the-policy) in the Microsoft Entra admin center.

> [!IMPORTANT]
> This rollout enables only **Block foreign service principal credentials**. It doesn't enable the separate, broader **Block service principal credentials** restriction. For the difference between them, see [Additional security settings](#additional-security-settings).

## Why this protection is enabled

Adding credentials to an existing service principal is a common attacker tactic. An attacker with sufficient permissions can add a credential they control, then authenticate as that identity and use its existing access. Blocking credential additions to foreign service principals reduces this opportunity for persistence and unauthorized access.

Legitimate applications rarely need credentials added directly to their service principals in other tenants. An application developer normally manages the application's credentials on its app registration in its home tenant. The service principal in your tenant represents that application's access to your resources. For more information, see [Application objects and service principals](app-objects-and-service-principals.md).

For example, Fabrikam registers an application in its tenant, and Contoso grants the application access. The service principal created in Contoso is foreign because the backing application is homed in Fabrikam. This policy blocks new credentials added directly to that service principal in Contoso. It doesn't block Fabrikam from managing credentials on the backing app registration.

## Policy behavior

When the restriction is enabled and applies to a service principal, adding a credential to that foreign service principal is blocked unless an exception applies. The error is:

```text
Failed to add credential.  Addition of credentials to service principals whose backing application is homed in another tenant is blocked as per the default tenant policy of your organization.  See https://aka.ms/foreign-sp-cred-block for more information on this error.
```

The restriction applies to credential additions, including passwords and certificate credentials. It doesn't remove existing credentials or block token issuance using them. Existing applications continue to function. However, a credential rotation that adds a new credential to a foreign service principal can be blocked.

This restriction doesn't block credential additions to app registrations or to service principals whose backing application is homed in the same tenant. Other app management restrictions can still apply to those operations.

## Enable and manage the policy

Your administrator retains control of the restriction, including after Microsoft enables it. Use [Application policies in the Microsoft Entra admin center](https://entra.microsoft.com/#view/Microsoft_AAD_RegisteredApps/AppPolicies.ReactView) to check its configuration, grant exceptions, or change its status.

Before making changes, review the [app management policy prerequisites](~/identity/enterprise-apps/configure-app-management-policies.md#prerequisites) for the required administrator roles. Caller exceptions require additional roles, as described in [Grant an exception to a user or service](~/identity/enterprise-apps/configure-app-management-policies.md#grant-an-exception-to-a-user-or-service).

### Check whether the protection is enabled

1. Open [Application policies in the Microsoft Entra admin center](https://entra.microsoft.com/#view/Microsoft_AAD_RegisteredApps/AppPolicies.ReactView). You can also browse to **Entra ID** > **Enterprise apps** > **Application policies**.
1. Under **Service principal credential restrictions**, select **Block foreign service principal credentials**.
1. Review **Status**. When the restriction is on, review **Applies to**, any exclusions, and **Only apply to service principals created after** to understand its scope.

If **Mode** is shown, **Enforce mode (block operations)** enforces the restriction, while **Report mode (log but don't block)** only logs operations. A policy in report mode doesn't provide the same protection as an enforced policy.

### Grant an exception to a service principal

If a legitimate workflow needs to add a credential to a foreign service principal, prefer a narrowly scoped exception over turning off the restriction.

Use the **Microsoft Entra admin center** instructions in [Grant an exception to an application](~/identity/enterprise-apps/configure-app-management-policies.md#grant-an-exception-to-an-application), with these differences for this restriction:

- Select **Block foreign service principal credentials**.
- Set **Applies to** to **All service principals with exclusions**.
- Under **Excluded service principals**, add the service principal in your tenant that needs the exception. Select the local enterprise application, rather than the backing app registration in its home tenant.
- Select **Save and close**.

The exception permits credential additions to that service principal under this restriction. It doesn't grant the caller permission to modify the service principal or override other applicable restrictions. Review exceptions regularly and remove them when they're no longer needed.

### Grant an exception to a user or service

A caller exception excludes operations performed by a particular user or service principal. Use this option only when a service-principal-specific exception isn't sufficient, such as a trusted process that must add credentials to multiple service principals.

Follow the **Microsoft Entra admin center** instructions in [Grant an exception to a user or service](~/identity/enterprise-apps/configure-app-management-policies.md#grant-an-exception-to-a-user-or-service), including the additional role requirements. Select **Block foreign service principal credentials**, choose **All service principals with exclusions**, and use **Excluded callers** to select the user or service performing the operation. Select **Save and close**.

Caller exceptions have a broader scope than an exception for one target service principal. Grant them only to trusted callers and only for as long as necessary.

### Enable or disable the protection

You can enable the restriction before the rollout reaches your tenant. Follow the **Microsoft Entra admin center** instructions in [Enable a restriction for all applications](~/identity/enterprise-apps/configure-app-management-policies.md#enable-a-restriction-for-all-applications). Select **Block foreign service principal credentials**, set **Status** to **On**, and select **All service principals**. If **Mode** is shown, select **Enforce mode (block operations)**. Review the creation-date scope and select **Save and close**.

To disable this restriction, select **Block foreign service principal credentials**, set **Status** to **Off**, and select **Save and close**.

Disabling the restriction is **not recommended** because it allows credential additions that this protection would otherwise block. Prefer an exception scoped to the service principal that needs it. Don't disable the entire default app management policy to turn off this one restriction.

## Guidance for developers

If you receive the [credential addition error](#policy-behavior), review the identity your application or automation is modifying:

1. If you're developing the application, manage its credentials on the app registration in its home tenant. Follow the [credential security guidance](security-best-practices-for-app-registration.md#credentials-including-certificates-and-secrets).
1. If you're integrating with an application owned by another organization, use the publisher's supported authentication and consent process. Avoid adding your own credentials to its service principal.
1. If you have a legitimate dependency on credentials stored directly on a foreign service principal, ask your administrator for a [scoped exception](#grant-an-exception-to-a-service-principal). Plan for this before rotating an existing credential.

Using a different management tool doesn't bypass the restriction. Review automated provisioning and credential-rotation workflows as well as manual updates.

If you own a multitenant application, you can use [app instance property lock](howto-configure-app-instance-property-locks.md) (also called *service principal lock*) to lock its credential properties. This prevents credentials from being added to your application's service principals in other tenants, regardless of whether those tenants enable **Block foreign service principal credentials**.

## Additional security settings

Two separate app management restrictions control credential additions to service principals:

| Microsoft Entra admin center setting | Microsoft Graph restriction name | Scope | Enabled by this rollout |
| --- | --- | --- | --- |
| **Block foreign service principal credentials** | `foreignServicePrincipalCredentialAddition` | Blocks credential additions to service principals whose backing application is homed in another tenant. | Yes, beginning December 7, 2026. |
| **Block service principal credentials** | `credentialAddition` | Blocks credential additions to service principals more broadly, including those whose backing application is homed in the same tenant, subject to configured exclusions. | No. Administrators can configure it separately. |

Both settings appear under **Service principal credential restrictions** in [Application policies](https://entra.microsoft.com/#view/Microsoft_AAD_RegisteredApps/AppPolicies.ReactView).

The broader **Block service principal credentials** setting also has options to exclude password credentials, key credentials, or SAML service principals. These options belong to that broader restriction. They aren't settings on **Block foreign service principal credentials**.

If both restrictions are enabled, an exception to one doesn't exempt the operation from the other. Review both settings when troubleshooting a blocked credential addition.

## Microsoft Graph representation

The admin center manages these settings through [app management policies](/graph/api/resources/applicationauthenticationmethodpolicy?view=graph-rest-beta&preserve-view=true). In the default tenant policy, both restrictions are under `servicePrincipalRestrictions.credentials`.

To read the tenant policy, use [Get tenantAppManagementPolicy](/graph/api/tenantappmanagementpolicy-get?view=graph-rest-beta&preserve-view=true):

```http
GET https://graph.microsoft.com/beta/policies/defaultAppManagementPolicy
```

The following excerpt illustrates the foreign-service-principal restriction in an enabled policy. Other policy settings are omitted:

```json
{
    "isEnabled": true,
    "servicePrincipalRestrictions": {
        "credentials": {
            "foreignServicePrincipalCredentialAddition": {
                "state": "enabled"
            }
        }
    }
}
```

| Property | Purpose |
| --- | --- |
| `isEnabled` | Controls whether the default tenant policy is enabled. |
| `servicePrincipalRestrictions.credentials.foreignServicePrincipalCredentialAddition` | Contains the foreign-service-principal credential restriction. |
| `state` | `enabled` enforces the restriction, `disabled` turns it off, and `audit` evaluates it without blocking the operation. |
| `restrictForServicePrincipalsCreatedAfterDateTime` | Limits the restriction by the service principal's creation date, when configured on the restriction. |
| `excludeActors` | Defines caller exceptions, when configured on the restriction. |

The separate broader restriction uses `servicePrincipalRestrictions.credentials.credentialAddition`. Service-principal-specific exceptions use a custom app management policy assigned to the service principal. When checking the effective restriction for one service principal, consider that custom policy as well as the tenant default.

Use the admin-center procedures above for configuration and exception management. If you manage policies through Microsoft Graph, preserve unrelated restrictions and existing exceptions when updating a policy. The `/beta` APIs are subject to change; see the linked API reference for permissions and support information.

## FAQ

### How can I tell whether a service principal is foreign?

For a service principal backed by an application, the Microsoft Graph [`appOwnerOrganizationId` property](/graph/api/resources/serviceprincipal#properties) identifies the tenant where the application is registered. If that tenant differs from the tenant containing the service principal, the service principal is foreign. The term refers to tenant ownership, not geographic location.

### Does this policy block use of applications from other tenants?

No. It blocks credential additions to their service principals in your tenant. It doesn't prevent you from using multitenant applications or granting them consent. Existing credentials and token issuance aren't changed by this restriction.

### Can an administrator still add a credential when the policy is on?

Administrative permissions alone don't exempt an operation from the policy. An administrator can grant an appropriate exception or change the restriction. Other permissions and applicable policies still need to allow the operation.

## Related content

- [Configure app management policies](~/identity/enterprise-apps/configure-app-management-policies.md).
- [Application objects and service principals](app-objects-and-service-principals.md).
- [Security best practices for application properties](security-best-practices-for-app-registration.md).
