---
title: Restrict redirect URIs with app management policies
description: Configure redirect URI scheme, domain, and wildcard restrictions in Microsoft Entra ID. Learn input formats, platform settings, exceptions, and how to assess impact.
ms.topic: how-to
ms.date: 12/17/2026
ms.reviewer: arcrowe
ms.custom: enterprise-apps
ai-usage: ai-generated
# Customer intent: As an IT admin, I want to restrict redirect URIs on app registrations and assess the impact before enforcing the restrictions.
---

# Restrict redirect URIs with app management policies

Use app management policies to control the schemes, domains, and wildcards permitted in redirect URIs on app registrations in your tenant. For example, you can block new HTTP redirect URIs while allowing a localhost exception for native apps, or restrict new redirect URIs to domains your organization controls.

These restrictions apply to application objects registered in your tenant. They don't apply to service principal objects, including enterprise apps whose application is registered in another tenant.

## Prerequisites

Meet the [app management policy prerequisites](configure-app-management-policies.md#prerequisites). To assess impact before blocking operations, start in [audit mode](configure-app-management-policies.md#put-a-restriction-in-audit-mode).

The Microsoft Graph examples use `/beta`. APIs under `/beta` are subject to change, and their use in production applications isn't supported.

## Understand when restrictions apply

The scheme and domain restrictions evaluate newly added redirect URIs when an application is created or its redirect URIs are updated. Existing URIs that remain unchanged aren't reevaluated by these restrictions. Changing a URI or moving it to another platform adds a URI for that platform and subjects it to evaluation.

The wildcard restriction checks the resulting redirect URI configuration when redirect URIs are updated. An existing wildcard URI can therefore prevent saving an update until you remove it or configure an applicable exception.

Enabling a restriction doesn't remove existing redirect URIs or block token issuance. Audit mode observes relevant changes; it doesn't inventory existing redirect URIs.

The restrictions are additional to the platform's [redirect URI requirements](~/identity-platform/reply-url.md). An allowed scheme, domain, or exception doesn't make an otherwise unsupported redirect URI valid. A URI must satisfy every applicable enforced restriction.

If you set **Only apply to apps created after** (`restrictForAppsCreatedAfterDateTime` in Microsoft Graph), the date scopes the restriction by the application's creation date. It isn't a scheduled date for switching enforcement on, and it isn't the date the redirect URI was added.

## Configure schemes and domains

Use an allow list to permit only approved values, or a block list to reject specified values. The corresponding restrictions are:

- **Require specific redirect URI schemes**: `uriWithoutAllowedScheme`, configured with `allowedSchemes`.
- **Block redirect URI schemes**: `uriWithBlockedScheme`, configured with `blockedSchemes`.
- **Require specific redirect URI domains**: `uriWithoutAllowedDomain`, configured with `allowedDomains`.
- **Block redirect URI domains**: `uriWithBlockedDomain`, configured with `blockedDomains`.

### Scheme input format

Enter the scheme name only, without `:` or `://`. Scheme matching is case-insensitive.

| Input | Meaning |
| --- | --- |
| `https` | Matches the scheme in `https://contoso.com/callback`. |
| `http` | Matches HTTP redirect URIs, including HTTP localhost URIs. |
| `myapp` | Matches the custom scheme in `myapp://callback`. |
| `ms-appx-web` | Example of a scheme containing hyphens. |
| `*` | Matches every scheme. In an allow list, permits any scheme for that scope. In a block list, blocks every scheme except applicable exempt formats. |

Except for the special value `*`, a scheme starts with a letter and contains only letters, digits, `+`, `-`, or `.`. Don't enter a full URI, `https://`, or a prefix pattern such as `msal*`.

Allowing a scheme here doesn't override restrictions on schemes supported by a particular application platform.

### Domain input format and matching

Enter a hostname, such as `contoso.com` or `login.contoso.com`, without a scheme, port, path, query string, or fragment. IP addresses and `localhost` can also be entered as host values. Enter one domain per line in the admin center's domain fields.

Don't enter `https://contoso.com`, `contoso.com:443`, `contoso.com/callback`, `*.contoso.com`, or `*`.

Domain allow and block lists match the specified domain and its subdomains, case-insensitively:

| Policy domain | Redirect URI host | Matches? |
| --- | --- | --- |
| `contoso.com` | `contoso.com` | Yes. |
| `contoso.com` | `login.contoso.com` | Yes. |
| `contoso.com` | `a.login.contoso.com` | Yes. |
| `login.contoso.com` | `contoso.com` | No. |
| `contoso.com` | `notcontoso.com` | No. |
| `contoso.com` | `contoso.com.fabrikam.com` | No. |

Use the narrowest domain that meets your requirement. For example, allowing `contoso.com` also allows its subdomains; use `login.contoso.com` if only that branch of the domain is intended.

Domain rules compare the host, regardless of scheme, port, or path. They don't require the domain to be a verified domain in your tenant. A URI without a host, such as `myapp:callback`, can't match an allowed domain. Consider this when applying a domain allow list to public client apps.

### Global and platform-specific lists

For scheme and domain restrictions, **Global Configuration** applies to all platforms. You can add values under **Web Applications**, **Single Page Applications (SPA)**, and **Public Client Applications**. These correspond to the Microsoft Graph `web`, `spa`, and `publicClient` properties.

Each platform uses the union of the global list and its own list. Platform-specific values add to the global values; they don't replace them.

For example, this configuration allows `https` on every platform and also allows `myapp` for public clients:

```json
{
    "state": "audit",
    "allowedSchemes": ["https"],
    "publicClient": {
        "allowedSchemes": ["myapp"]
    }
}
```

Place this object under `uriWithoutAllowedScheme`.

| Property | Purpose |
| --- | --- |
| `state` | Audit the restriction before enforcing it. |
| `allowedSchemes` | Permit `https` for all platforms. |
| `publicClient.allowedSchemes` | Additionally permit `myapp` for public client redirect URIs. |

An enabled allow-list restriction with no global or platform-specific values permits no new redirect URIs for that platform. Leaving a platform list empty doesn't exempt that platform. For a scheme allow list, you can explicitly use `["*"]` for a platform that must accept any scheme. Domain allow lists don't support this wildcard.

A block list with no global or platform-specific values blocks nothing for that platform. Adding a scheme or domain to an allow list doesn't override a separate block-list restriction.

## Exempt a URI format from a blocked scheme

The **Block redirect URI schemes** restriction supports **Exempt Formats** (`exemptFormats`). Use this setting when you need to permit a specific URI format that uses a blocked scheme.

For example, block `http` globally and exempt `http://localhost` only under **Public Client Applications** to preserve native-app loopback callbacks. The global and platform-specific exempt-format lists are combined for that platform.

Use these rules when entering an exempt format:

- Enter an absolute URI with a scheme and host, such as `http://localhost` or `http://localhost/callback`.
- Don't use wildcards. Enter one format per line in the admin center.
- The format's scheme must be in the applicable blocked-scheme list, or that list must contain `*`.
- The scheme must match. Host matching includes the specified host and its subdomains.
- With no path, the format covers all paths on the matching host. A path limits the exception to that path and its child paths, using case-sensitive path segments.
- Ports, query strings, and fragments don't narrow the exception.

For example, `http://localhost/callback` exempts `http://localhost:5000/callback` and `http://localhost:5000/callback/complete`. It doesn't exempt `/callback-other` or `/Callback`.

An exception for `http://localhost` doesn't cover `http://127.0.0.1`. Add a separate format if your app needs that loopback address.

An exempt format bypasses only the blocked-scheme restriction. A separate domain allow list, domain block list, or wildcard restriction can still reject the URI. These matching rules apply to policy exceptions; they don't change redirect URI matching during sign-in.

## Restrict wildcards

**Block redirect URIs with wildcards** (`uriWithWildcard`) blocks wildcards in redirect URI hosts and paths. Its path check also includes the query string.

By default, don't configure path exceptions. If a required application scenario needs one, use:

| Admin center setting | Microsoft Graph property under `excludeFormats` | Effect |
| --- | --- | --- |
| **Allow wildcards in all paths** | `excludeWildcardsInPath: true` | Exempt wildcards in the path or query string for all hosts. Host wildcards remain blocked. |
| **Domains allowed to use wildcards** | `excludeWildcardsInPathWithDomains` | Exempt wildcards in the path or query string for the listed hosts. Host wildcards remain blocked. |

The domain list for wildcard exceptions uses exact, case-insensitive host matching. Unlike domain allow and block lists, adding `contoso.com` here doesn't exempt `app.contoso.com`. Enter bare hostnames without schemes, ports, paths, or wildcards.

For example, to audit the wildcard restriction while exempting path wildcards only on `login.contoso.com`:

```json
{
    "state": "audit",
    "excludeFormats": {
        "excludeWildcardsInPath": false,
        "excludeWildcardsInPathWithDomains": ["login.contoso.com"]
    }
}
```

Place this object under `uriWithWildcard`. `excludeWildcardsInPath` is `false` so the exception is limited to the hosts listed in `excludeWildcardsInPathWithDomains`.

This configuration exempts `https://login.contoso.com/callback/*` from this restriction. It doesn't exempt `https://app.login.contoso.com/callback/*` or `https://*.contoso.com/callback`.

## Set a redirect URI restriction

This example audits a block on HTTP redirect URIs, with a localhost exception for public clients. After you assess the results, change to enforce mode.

### [Microsoft Entra admin center](#tab/portal)

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com).
1. Browse to **Entra ID** > **Enterprise apps** > **Application policies**.
1. Under **Redirect URI restrictions**, select **Block redirect URI schemes**.
1. Set **Status** to **On**, and select **Report mode (log but don't block)** under **Mode**.
1. Set **Applies to** to **All applications**, or choose the application scope and exclusions you intend to use.
1. Under **Scheme Configuration**, select **Global Configuration**, and add `http` to **Blocked Schemes**.
1. Select **Public Client Applications**, and enter `http://localhost` in **Exempt Formats**. Leave the global exempt-format list empty if the exception should apply only to public clients.
1. Review **Only apply to apps created after**, then select **Save and close**.

For domain restrictions, use **Domains Configuration** and enter allowed or blocked domains in the appropriate global or platform tab. For the wildcard restriction, use **Wildcard Configuration** and leave path exceptions off unless required.

### [Microsoft Graph](#tab/graph)

1. Retrieve the existing tenant default policy.

    ```http
    GET https://graph.microsoft.com/beta/policies/defaultAppManagementPolicy
    ```

1. Review its existing settings before updating it. The policy must be enabled for auditing. Setting `isEnabled` to `true` also activates any other restrictions already configured on a disabled policy.

1. Configure the restriction under `applicationRestrictions.redirectUris`:

    ```http
    PATCH https://graph.microsoft.com/beta/policies/defaultAppManagementPolicy
    Content-Type: application/json

    {
        "isEnabled": true,
        "applicationRestrictions": {
            "redirectUris": {
                "uriWithBlockedScheme": {
                    "state": "audit",
                    "blockedSchemes": ["http"],
                    "exemptFormats": [],
                    "publicClient": {
                        "exemptFormats": ["http://localhost"]
                    }
                }
            }
        }
    }
    ```

    | Property | Purpose |
    | --- | --- |
    | `isEnabled` | Enable evaluation of the policy. |
    | `applicationRestrictions.redirectUris` | Configure redirect URI restrictions on application objects. |
    | `uriWithBlockedScheme.state` | Evaluate this restriction in audit mode. |
    | `blockedSchemes` | Block `http` globally when the restriction is enforced. |
    | `exemptFormats` | Use no global URI-format exceptions in this example. |
    | `publicClient.exemptFormats` | Exempt HTTP localhost formats for public clients only. |

    Adapt the example to preserve existing lists, platform settings, creation-date scope, and caller exclusions you still need. When updating a collection, send the complete intended collection.

1. Retrieve the policy again to verify the saved settings.

For a custom policy assigned to an application, use `/beta/policies/appManagementPolicies/{id}` and place the redirect URI configuration under `restrictions.applicationRestrictions.redirectUris`. Don't place it under `servicePrincipalRestrictions`. See [Apply a restriction to a specific application](configure-app-management-policies.md#apply-a-restriction-to-a-specific-application) for policy assignment.

---

## Assess impact and enforce

Use the restriction's **Activity logs** page and filter **Status** to **Would have been blocked**. Review app-registration changes from your developers and deployment tools, including web, SPA, and public client scenarios.

For scheme and domain restrictions, include new or changed URIs in your assessment. Saving unchanged URIs doesn't test whether those URIs would be permitted as new additions. For wildcard restrictions, also check updates to apps that already have wildcard URIs.

Resolve unexpected results by checking the URI's platform, the combined global and platform lists, format exceptions, creation-date scope, and app-specific policy overrides. If a save fails in audit mode, check other enforced restrictions and the platform's redirect URI requirements.

When you're ready, keep the assessed scope and settings and select **Enforce mode (block operations)**, or change the restriction's Graph `state` from `audit` to `enabled`. Monitor **Blocked** activity after the change.

For the full rollout procedure and the Graph audit-log fields to inspect, see [Evaluate the impact in audit mode](configure-app-management-policies.md#evaluate-the-impact-in-audit-mode) and [Move from audit to enforce mode](configure-app-management-policies.md#move-from-audit-to-enforce-mode).

## Related content

- [Configure app management policies](configure-app-management-policies.md).
- [Redirect URI requirements and limitations](~/identity-platform/reply-url.md).
- [Redirect URI policy configuration in Microsoft Graph](/graph/api/resources/redirecturiconfiguration?view=graph-rest-beta&preserve-view=true).
