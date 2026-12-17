---
title: OAuth and OIDC protocol versions and standards support
description: Compare Microsoft identity platform OAuth 2.0 endpoints with the OAuth 2.1 profile (2026-08), and learn which endpoints and validation rules to use.
ms.date: 12/16/2026
ms.reviewer: wibartle
ms.topic: concept-article
ai-usage: ai-assisted
# Customer intent: As an app or MCP developer, I want to understand how the Microsoft identity platform protocol versions differ and which standards each one supports, so that I can choose the right endpoints and validate responses correctly.
---

# OAuth and OpenID Connect protocol versions and standards support

The Microsoft identity platform offers three versions of its OAuth and OpenID Connect (OIDC) sign-in endpoints: **v1.0**, **v2.0**, and the **OAuth 2.1 profile (2026-08)**, which extends the v2.0 model.

The 2026-08 profile adds the discovery metadata and security defaults that modern clients—such as Model Context Protocol (MCP) clients and AI agents—expect, without changing access tokens or breaking existing apps.

## Which version should you use?

* **Using MSAL?** Keep using a [Microsoft Authentication Library (MSAL)](msal-overview.md). MSAL picks the right endpoints and handles validation for you.
* **Building a new app, MCP client, or MCP server?** Use the **OAuth 2.1 profile (2026-08)**. Its discovery metadata advertises PKCE and issuer checks that modern clients require.
* **Running an existing v1.0 or v2.0 app?** You don't need to move right away, but upgrading to OAuth 2.1 gives your app stronger security defaults.
* **Validating access tokens in a web API or MCP server?** Your validation code stays the same. Access tokens still use the version configured in the [app manifest](/graph/api/resources/apiapplication) (`requestedAccessTokenVersion`).

| Version | Guidance | Endpoint path |
| --- | --- | --- |
| v1.0 | Supported for existing apps. Moving to OAuth 2.1 provides stronger security and modern standards support. | `/oauth2/authorize` |
| v2.0 | Supported for existing apps, including implicit or password (ROPC) flows. Moving to OAuth 2.1 provides stronger security defaults. | `/oauth2/v2.0/authorize` |
| 2026-08 | Recommended for new apps, MCP clients and servers, and existing apps upgrading to OAuth 2.1. | `/oauth21/2026-08/authorize` |

## How dated profile revisions work

* **Opt in by URL:** Call the `/oauth21/2026-08/` endpoints to use the profile. Apps that don't use the new endpoints see no change.
* **Dated revisions:** `2026-08` identifies a Microsoft identity platform revision, not an OAuth specification version or a token version. Future breaking changes use a new date path so you upgrade on your own schedule.
* **Client sign-in only:** Discovery, sign-in endpoints, and the ID token `iss` change together. Access tokens don't change.
* **Cross-version token support:** Authorization codes and refresh tokens issued on one version work on another, so switching doesn't sign users out.

## Endpoints for the 2026-08 profile

For the global Azure cloud, use this base URL (for sovereign clouds, see [National clouds](authentication-national-cloud.md)):

```
https://login.microsoftonline.com/{tenant}/oauth21/2026-08
```

Replace `{tenant}` with a tenant ID, a verified domain name, `common`, `organizations`, or `consumers`, and read the endpoint URLs (authorization, token, signing keys, sign-out, and device authorization) from the discovery metadata document.

Discovery metadata is available at three URLs that return the exact same JSON document:

```
https://login.microsoftonline.com/{tenant}/oauth21/2026-08/.well-known/openid-configuration
https://login.microsoftonline.com/.well-known/openid-configuration/{tenant}/oauth21/2026-08
https://login.microsoftonline.com/.well-known/oauth-authorization-server/{tenant}/oauth21/2026-08
```

### External tenants

For external tenants in Microsoft Entra External ID, the profile runs on your tenant's `ciamlogin.com` host with this issuer:

```
https://{tenant-id}.ciamlogin.com/{tenant-id}/oauth21/2026-08
```

If your client checks that the metadata `issuer` matches the base URL it called, use `{tenant-id}.ciamlogin.com` instead of `{subdomain}.ciamlogin.com`.

## What changes from v2.0

| Area | v2.0 | 2026-08 |
| --- | --- | --- |
| PKCE | Optional for most apps. | Required whenever `response_type` includes `code`. Use `S256` (metadata also lists `plain`). |
| Implicit flow (`token` in `response_type`) | Supported if enabled. | Removed. Use [authorization code flow](v2-oauth2-auth-code-flow.md) with PKCE. |
| Hybrid flow (`code id_token`) | Supported if ID tokens are enabled. | Unchanged. |
| [Password sign-in (ROPC)](v2-oauth-ropc.md) (`grant_type=password`) | Supported. | Removed. |
| Sign-in response `iss` | Not returned. | Returned. Matches the metadata `issuer`. |
| Sign-in response `session_state` | Returned. | Removed. Use the ID token's `sid` claim instead (included by default). |
| Redirect URI matching | Accepts encoded variants. | Exact match, including encoded characters. For example, `.../callback%2Fadmin` doesn't match `.../callback/admin`. |
| Metadata `issuer` (`common` or `organizations`) | Placeholder with `{tenantid}`. | Actual base URL, such as `.../common/oauth21/2026-08`. |
| ID token `iss` | Ends in `/v2.0`. | Ends in `/oauth21/2026-08` (`ver` stays `2.0`). |
| Access tokens | Format from [app manifest](/graph/api/resources/apiapplication). | Unchanged. |

Per the [OAuth 2.1 draft](https://www.ietf.org/archive/id/draft-ietf-oauth-v2-1-15.html#section-10.2), you can omit `redirect_uri` on the token request if the sign-in request used PKCE and an exact match to a registered redirect URI.

### Client assertion audience

If your app authenticates with a signed JWT client assertion (`private_key_jwt`), set the `aud` claim to the authorization server's issuer URL (for example, `https://login.microsoftonline.com/{tenant-id}/oauth21/2026-08`), with no query string or fragment.

* **Registered apps** can still use the 2026-08 token endpoint URL on `login.microsoftonline.com` (or your tenant's `ciamlogin.com` host) for compatibility.
* **Apps using a [Client ID Metadata Document (CIMD)](~/agent-id/client-id-metadata-documents.md)** on 2026-08 must use the issuer URL.

## What's new in discovery metadata

Compared with v2.0, the 2026-08 discovery document adds or updates these key fields:

| Field | Why it matters |
| --- | --- |
| `issuer` | Lets clients verify the discovery document and sign-in responses. |
| `authorization_response_iss_parameter_supported` | Set to true so clients check the issuer parameter on sign-in callbacks. |
| `code_challenge_methods_supported` | Advertises PKCE support (plain and S256), which MCP clients check before sign-in. |
| `response_types_supported` | Lists code, id_token, and code id_token (implicit token responses are removed). |
| `client_id_metadata_document_supported` | Advertises [Client ID Metadata Documents (CIMD)](~/agent-id/client-id-metadata-documents.md) support. |

To view the full live JSON document for `common`, open `https://login.microsoftonline.com/common/oauth21/2026-08/.well-known/openid-configuration` in a browser or HTTP client.

## Issuer values by tenant type

The `{tenant}` value in your base URL determines the issuer returned at each step:

| `{tenant}` in base URL | Metadata `issuer` | Sign-in response `iss` | ID token `iss` |
| --- | --- | --- | --- |
| Tenant ID | Uses the tenant ID. | Same as metadata. | Same as metadata. |
| Domain name or `consumers` | Uses the tenant ID. | Same as metadata. | Same as metadata. |
| `common` or `organizations` | Uses the value from the request, such as `.../common/oauth21/2026-08`. | Same as metadata. | Uses the signed-in user's tenant ID. |

For personal Microsoft accounts (`consumers`), the tenant ID is `9188040d-6c67-4c5b-b112-36a304b66dad`.

### How to validate the issuer

1. **Discovery metadata:** Use a tenant ID, `common`, or `organizations` in your base URL so the metadata `issuer` matches the URL you called. For personal accounts, use the tenant ID `9188040d-6c67-4c5b-b112-36a304b66dad`.
1. **Sign-in response:** Verify that `iss` matches the metadata `issuer` (or your configured issuer), and reject mismatches. This lets clients that talk to multiple identity providers confirm who sent the sign-in response.
1. **ID token:** For a single tenant, `iss` must match the metadata `issuer`. For `common` or `organizations`, see [Validate the issuer for multitenant applications](access-tokens.md#multitenant-applications).

## Standards support

The `2026-08` profile supports these standards:

| Standard | What it gives you |
| --- | --- |
| [OAuth 2.1 (draft 15)](https://www.ietf.org/archive/id/draft-ietf-oauth-v2-1-15.html) | Sign-in follows the OAuth 2.1 rules: PKCE on every authorization code sign-in, exact redirect URI matching, and no implicit or password flows. |
| [RFC 8414: Authorization Server Metadata](https://www.rfc-editor.org/rfc/rfc8414.html) | Standard discovery, with an `issuer` that matches the URL you called. |
| [RFC 9207: Issuer Identification](https://www.rfc-editor.org/rfc/rfc9207.html) | An `iss` value in every sign-in response, so your app can confirm who sent it. |
| [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html) | Standard discovery for a tenant ID, `common`, and `organizations`. |
| [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) | Standard ID tokens. To check `iss`, see [How to validate the issuer](#how-to-validate-the-issuer). |
| [MCP authorization (2025-11-25)](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization) | The discovery metadata MCP clients check before sign-in, including PKCE support. |
| [Client ID Metadata Documents](~/agent-id/client-id-metadata-documents.md) | Lets clients identify themselves with a URL instead of registering first. |

The v1.0 and v2.0 endpoints don't change.

## Checklist: Move your app to the 2026-08 profile

1. **Update your base URL** to `https://login.microsoftonline.com/{tenant}/oauth21/2026-08`, or update MSAL to the latest version.
1. **Send PKCE (`S256`)** on every sign-in request that returns a code.
1. **Remove implicit flow and password sign-in (ROPC) calls** and use authorization code flow with PKCE (or another supported grant).
1. **Validate the issuer** in discovery metadata, sign-in responses (`iss`), and ID tokens.
1. **Use `sid` instead of `session_state`** for session tracking and front-channel sign-out.
1. **Use exact redirect URIs** that match your app registration, including encoded characters.
1. **Ignore unknown metadata fields** so future additions don't break discovery.
1. **Leave web APIs unchanged** because access tokens still use the version configured in the app manifest.

## Related content

* [OAuth 2.0 and OpenID Connect protocols on the Microsoft identity platform](v2-protocols.md)
* [OpenID Connect on the Microsoft identity platform](v2-protocols-oidc.md)
* [Secure an MCP server with Microsoft Entra ID](~/agent-id/secure-mcp-server-with-entra-id.md)
* [Client ID Metadata Documents in Microsoft Entra ID](~/agent-id/client-id-metadata-documents.md)
