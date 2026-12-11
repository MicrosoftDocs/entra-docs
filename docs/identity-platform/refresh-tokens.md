---
title: Refresh tokens in the Microsoft identity platform
description: Learn about refresh tokens that are used in the Microsoft identity platform.
ms.date: 12/10/2026
ms.service: identity-platform
ms.topic: concept-article
ai-usage: ai-assisted
#Customer intent: As a developer integrating with the Microsoft identity platform, I want to understand how refresh tokens work, so that I can securely manage access to protected resources and obtain new access tokens when needed.
---

# Refresh tokens in the Microsoft identity platform

A refresh token is used to obtain new access and refresh token pairs when the current access token expires. When a client acquires an access token to access a protected resource, the client also receives a refresh token. 

Refresh tokens are also used to acquire extra access tokens for other resources. Refresh tokens are bound to a combination of user and client, but aren't tied to a resource or tenant. A client can use a refresh token to acquire access tokens across any combination of resource and tenant where it has permission to do so. Refresh tokens are encrypted and only the Microsoft identity platform can read them.

## Token lifetime

Refresh token lifetime isn't configurable. Microsoft Entra ID determines the lifetime based on the client application type, authentication flow, and whether Microsoft Entra ID can verify upstream credential revocation. The following table lists the lifetimes for each scenario.

Refresh tokens replace themselves with a fresh token upon every use. The Microsoft identity platform doesn't revoke old refresh tokens when used to fetch new access tokens. Securely delete the old refresh token after acquiring a new one. Refresh tokens need to be stored safely like access tokens or application credentials.

> [!NOTE]
> Refresh tokens sent to a redirect URI registered as `spa` expire after 24 hours. Additional refresh tokens acquired using the initial refresh token carry over that expiration time, so apps must be prepared to rerun the authorization code flow using an interactive authentication to get a new refresh token every 24 hours. Users don't have to enter their credentials and usually don't even see any related user experience, just a reload of your application. The browser must visit the sign-in page in a top-level frame to show the login session. This is due to [privacy features in browsers that block third party cookies](reference-third-party-cookies-spas.md).

### Public vs. confidential clients and federated users

The distinction between [public and confidential clients](msal-client-applications.md#public-client-and-confidential-client-authorization) is their ability to protect application credentials and authenticate securely with the authorization server. Confidential clients run on servers and can protect credentials used to prove their identity. Public clients run on user devices or in browsers and can't safely keep application secrets. A redirect URI's scheme or platform doesn't define whether a client is public or confidential.

| User and federation type | Confidential client | Public client (non-SPA) | Single-page application (SPA) |
| --- | --- | --- | --- |
| **Member users** (excluding email OTP) | 90 days | 90 days | 24 hours |
| **Microsoft Entra-to-Microsoft Entra B2B guests** | 90 days | 90 days (Microsoft Entra ID can verify home-tenant revocation) | 24 hours |
| **Direct SAML federation** | 90 days | **12 hours** (SAML doesn't provide an upstream refresh token for credential revalidation) | 24 hours |
| **Direct OIDC or social federation** (for example, Google or Apple) | 90 days | **90 days** if the upstream IdP returns a refresh token; **12 hours** if no upstream refresh token is returned (for example, when an IdP issues a refresh token only on initial consent) | 24 hours |
| **Email one-time passcode authentication** | 24 hours | 24 hours | 24 hours |

The **12-hour** limit protects public-client sessions when an upstream federated account is compromised or revoked and Microsoft Entra ID has no upstream refresh token to revalidate the user's status. If your application requires longer session continuity, use a confidential backend web application rather than persisting long-lived refresh tokens on client devices.

## Token expiration

Refresh tokens will automatically expire once the lifetime period elapses. Additionally, they can be revoked by the sign-in service at any time before their expiration. Your app should handle such revocations gracefully by redirecting the user to an interactive sign-in prompt to reauthenticate and obtain a new token.

### Token revocation

The server can revoke refresh tokens because of a change in credentials, user action, or admin action. Refresh tokens fall into two classes: tokens issued to confidential clients (the rightmost column) and tokens issued to public clients (all other columns).

| Change | Password-based cookie | Password-based token | Non-password-based cookie | Non-password-based token | Confidential client token |
| ------ | --------------------- | -------------------- | ------------------------- | ------------------------ | ------------------------- |
| Password expires | Stays alive | Stays alive | Stays alive | Stays alive | Stays alive |
| Password changed by user | Revoked | Revoked | Stays alive | Stays alive | Stays alive |
| User does SSPR | Revoked | Revoked | Stays alive | Stays alive | Stays alive |
| Admin resets password (Azure portal) | Revoked | Revoked | Stays alive | Stays alive | Stays alive |
| Admin resets password (Microsoft Entra admin center) | Revoked | Revoked | Stays alive | Revoked | Stays alive |
| Admin resets password (M365 admin center) | Revoked | Revoked | Stays alive | Revoked | Revoked |
| User revokes their refresh tokens | Revoked | Revoked | Revoked | Revoked | Revoked |
| Admin revokes all refresh tokens for a user | Revoked | Revoked | Revoked | Revoked | Revoked |
| Single sign-out | Revoked | Stays alive | Revoked | Stays alive | Stays alive |

To revoke a user's refresh tokens after an admin password reset, an administrator can select **Revoke sessions** on the user's **Overview** page in the Microsoft Entra admin center. This action revokes all refresh tokens, including tokens issued through non-password authentication. For more information, see [Revoke user access](~/identity/users/users-revoke-access.md).

> [!NOTE]
>
> Refresh tokens are not revoked for B2B users in their resource tenant. The token needs to be revoked in the home tenant.

## Related content

- [Primary refresh tokens](~/identity/devices/concept-primary-refresh-token.md)
- [Access tokens in the Microsoft identity platform](access-tokens.md)
- [Invalidate refresh token](/powershell/module/microsoft.graph.beta.users.actions/invoke-mgbetainvalidatealluserrefreshtoken?view=graph-powershell-beta&preserve-view=true)
- [Configurable token lifetimes](configurable-token-lifetimes.md)