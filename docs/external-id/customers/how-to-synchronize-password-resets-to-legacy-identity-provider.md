---
title: Synchronize password resets to a legacy identity provider with OnPasswordUpdate (Preview)
description: Learn how to synchronize self-service password reset updates from Microsoft Entra External ID to a legacy identity provider by using the OnPasswordUpdate custom authentication extension.
ai-usage: ai-assisted
author: singhnamita
ms.topic: how-to
ms.date: 10/30/2026
ms.author: singhnamita

---

# Synchronize password resets to a legacy identity provider with OnPasswordUpdate (Preview)

[!INCLUDE [applies-to-external-only](../includes/applies-to-external-only.md)]

During phased migration, many organizations run Microsoft Entra External ID and a legacy identity provider in parallel. In this state, users can reset their password in External ID but still need to sign in to apps that authenticate against the legacy system.

Use the **OnPasswordUpdate** custom authentication extension to notify your endpoint after an in-scope self-service password reset (SSPR), then update the corresponding credential in your legacy provider.

> [!IMPORTANT]
> OnPasswordUpdate is currently in **Preview** and can change before general availability.
>
> - Validate behavior in a nonproduction tenant before rollout.
> - Keep your implementation aligned with current Microsoft Graph `/beta` preview schema.
> - Build retry-safe processing for extension callbacks.
> - Preview features might have limited support before general availability.

## How OnPasswordUpdate differs from OnPasswordSubmit

OnPasswordUpdate complements (not replaces) OnPasswordSubmit flows:

| Event | Direction | Trigger | Purpose |
|---|---|---|---|
| `OnPasswordSubmit` | Legacy provider → External ID | User signs in with a legacy password | Validate and migrate password into External ID |
| `OnPasswordUpdate` | External ID → Legacy provider | User completes in-scope SSPR in External ID | Notify your endpoint to update legacy password |

OnPasswordUpdate is **notify-and-continue**. Your endpoint can't reject or roll back the reset that already completed in External ID.

## How the process works

1. User starts SSPR from your customer application's External ID sign-in flow.
1. External ID completes SSPR and then triggers `authenticationEvent.passwordUpdate`.
1. External ID sends `onPasswordUpdateCalloutData` to your endpoint, including `encryptedPasswordContext`.
1. Your endpoint decrypts payload and updates the password in your legacy provider.
1. Your endpoint returns `200 OK`, echoes `nonce`, and includes one action: `microsoft.graph.passwordUpdate.continueWithDefaultBehavior`.

## Reliability requirements

- Treat `nonce` as an idempotency key in your endpoint implementation.
- Design your endpoint to safely handle duplicate callbacks and retries.
- Log `correlationId` and `authenticationEventListenerId` for traceability.
- Monitor listener expiration and renew before `expirationDateTime`.

> [!NOTE]
> A completed password reset in External ID isn't rolled back if the downstream legacy-password update fails. Build reconciliation and retry operations for downstream failures.

## Prerequisites

- An External ID tenant where OnPasswordUpdate Preview is available.
- Customer application and user flow configured for SSPR.
- Customer-managed HTTPS endpoint (typically Azure Functions).
- Azure Key Vault for encryption key material.
- Microsoft Graph client with these permissions:
  - `CustomAuthenticationExtension.ReadWrite.All`
  - `Application.ReadWrite.All`
  - `EventListener.ReadWrite.All`
- A signed-in user token (delegated flow) for Graph configuration calls. App-only tokens aren't supported for these event configuration operations.
- Required Microsoft Entra role assignment on the signed-in user:
  - **Authentication Extensibility Password Administrator**, or
  - **Global Administrator**

  This matches the role requirement pattern used for OnPasswordSubmit policy operations.

## Stage 1: Prepare application and user flow

### 1.1 Register or identify the customer application

Use the application that starts your customer sign-in and SSPR journey.

1. Register a customer application if you don't already have one. For step-by-step registration guidance, see [Register an application](/entra/identity-platform/quickstart-register-app).
1. Configure the app to use your customer sign-in and password-reset flow.
1. Record:

   - Application (client) ID
   - Application object ID

### 1.2 Configure customer sign-up/sign-in flow

Create or update a sign-up/sign-in flow for the application.

1. In the [Microsoft Entra admin center](https://entra.microsoft.com), go to **Entra ID** > **External Identities** > **User flows**.
1. Create a new sign-up/sign-in user flow, or open an existing one.
1. Add the customer application from step 1.1 to this flow.

For detailed user-flow setup, see [Create a sign-up and sign-in user flow](how-to-user-flow-sign-up-sign-in-customers.md) and [Add an application to the user flow](how-to-user-flow-add-application.md).

### 1.3 Enable SSPR in the flow

Enable self-service password reset in that flow. For full setup requirements (including **Email with password** and tenant authentication method policy), see [Enable self-service password reset](how-to-enable-password-reset-customers.md).

### 1.4 Create validation accounts

Create:

- A test customer account in External ID.
- A corresponding account in your legacy identity provider.

> [!NOTE]
> The listener is app-scoped. SSPR must start in an app included in listener conditions.

## Stage 2: Create Azure Function and encryption resources

### 2.1 Create Function App

Create a customer-managed Azure Function App that hosts your OnPasswordUpdate endpoint.

1. In the [Azure portal](https://portal.azure.com), select **Create a resource** > **Function App**.
1. Choose your **Subscription**, **Resource group**, **Runtime stack**, and **Region**.
1. Keep HTTPS enabled and create the app.
1. Record the function host name (for example, `contoso.azurewebsites.net`) for later steps.

### 2.2 Enable managed identity

Enable a system-assigned managed identity for the Function App so the endpoint can read decryption material from Key Vault.

1. Open your Function App in Azure portal.
1. Select **Identity** under **Settings**.
1. On the **System assigned** tab, set **Status** to **On**, then select **Save**.
1. Record the managed identity object ID.

### 2.3 Grant Key Vault access

Grant the Function App identity access to the Key Vault certificate/secret material used for payload decryption.

1. Open the target Key Vault.
1. Add access using either:
   - **Access policies** (grant **Secret: Get**), or
   - **RBAC** (grant an equivalent read role for secret/certificate retrieval).
1. Assign access to the Function App managed identity from step 2.2.

### 2.4 Generate encryption certificate in Key Vault

Generate an RSA certificate in Key Vault for callout payload encryption.

1. In Key Vault, go to **Certificates** > **Generate/Import**.
1. Create a certificate with **RSA** key type (2048 or 4096).
1. Keep the private key in Key Vault. Only the public key is exported and configured on the extension app registration.
1. Record certificate validity dates and thumbprint for operational tracking.

## Stage 3: Build and deploy endpoint

### 3.1 Endpoint behavior requirements

Your endpoint must:

- Accept OnPasswordUpdate callback payload.
- Decrypt `encryptedPasswordContext`.
- Extract `username`, `user-password`, `nonce`.
- Update password in your legacy provider.
- Return valid response contract (see [Request and response contract](#request-and-response-contract)).

### 3.2 Idempotency and retries

Implement deduplication keyed by `nonce` to prevent duplicate updates on retried events.

### 3.3 Smoke test endpoint

Before wiring custom extension:

- Confirm endpoint is reachable over HTTPS.
- Confirm token validation for protected endpoint.
- Confirm decryption and response shape in isolated tests.

### 3.4 Function template and implementation pattern

This article doesn't include a full code template. Reuse the production-ready OPS function template structure from [Just-in-time password migration to Microsoft Entra External ID](how-to-migrate-passwords-just-in-time.md), then adapt it for the OnPasswordUpdate event:

- Parse `microsoft.graph.authenticationEvent.passwordUpdate` payloads.
- Decrypt `encryptedPasswordContext` and read `username`, `user-password`, and `nonce`.
- Execute your legacy-provider password update operation.
- Return `microsoft.graph.passwordUpdate.continueWithDefaultBehavior` and echo the request `nonce`.

## Stage 4: Register and secure extension application

### 4.1 Register extension application

Create or identify the app registration that backs your custom authentication extension.

### 4.2 Configure identifier URI and permissions

- Set identifier URI hostname to match the endpoint hostname model used by extension auth.
- Add and admin-consent `CustomAuthenticationExtension.Receive.Payload` (application permission).

### 4.3 Configure encryption key

Export the public key and configure it on the extension app registration so External ID can encrypt callback payloads. Use the same pattern as JIT migration:

- Add the key in `keyCredentials` with `"usage": "Encrypt"`.
- Set `tokenEncryptionKeyId` to the same `keyId`.

For the exact Graph PATCH example, see [Configure encryption key](how-to-migrate-passwords-just-in-time.md#32-configure-encryption-key).

### 4.4 Protect Function App

Require token-based access and restrict callers to expected principals/configuration for your environment. Follow [Protect your REST API](/entra/identity-platform/custom-extension-overview#protect-your-rest-api), and validate issuer, audience, and calling app claims (`appid`/`azp`) for your extension app.

## Stage 5: Create custom extension and listener

Use Graph `/beta` preview resources.

> [!IMPORTANT]
> For OnPasswordUpdate configuration calls, use a delegated access token from a signed-in user who has **Authentication Extensibility Password Administrator** or **Global Administrator**. App-only tokens are rejected.

### 5.1 Create the custom extension

Example:

```http
POST https://graph.microsoft.com/beta/identity/customAuthenticationExtensions
Content-Type: application/json

{
  "@odata.type": "#microsoft.graph.onPasswordUpdateCustomExtension",
  "displayName": "Legacy Password Sync",
  "description": "Synchronizes External ID password updates to legacy IDP",
  "endpointConfiguration": {
    "@odata.type": "#microsoft.graph.httpRequestEndpoint",
    "targetUrl": "https://<function-hostname>/api/OnPasswordUpdate"
  },
  "authenticationConfiguration": {
    "@odata.type": "#microsoft.graph.azureAdTokenAuthentication",
    "resourceId": "api://<function-hostname>/<extension-app-id>"
  }
}
```

Keep this `resourceId` value consistent with the identifier URI configured in [Stage 4.2](#42-configure-identifier-uri-and-permissions).

### 5.2 Create the listener

```http
POST https://graph.microsoft.com/beta/identity/authenticationEventListeners
Content-Type: application/json

{
  "@odata.type": "#microsoft.graph.onPasswordUpdateListener",
  "conditions": {
    "applications": {
      "includeAllApplications": false,
      "includeApplications": [
        { "appId": "<customer-app-client-id>" }
      ]
    }
  },
  "priority": 500,
  "handler": {
    "@odata.type": "#microsoft.graph.onPasswordUpdateCustomExtensionHandler",
    "customExtension": {
      "id": "<custom-extension-id>"
    },
    "expirationDateTime": "2027-01-30T00:00:00Z"
  }
}
```

Set `handler.expirationDateTime` to a future UTC date/time no more than six months after the create request. Renew it before expiration; otherwise, callbacks stop.

### 5.3 Renew listener before expiration

```http
PATCH https://graph.microsoft.com/beta/identity/authenticationEventListeners/{listener-id}
Content-Type: application/json

{
  "@odata.type": "#microsoft.graph.onPasswordUpdateListener",
  "handler": {
    "@odata.type": "#microsoft.graph.onPasswordUpdateCustomExtensionHandler",
    "expirationDateTime": "2027-04-30T00:00:00Z"
  }
}
```

When renewing with PATCH, set `handler.expirationDateTime` to a future UTC date/time no more than six months after the PATCH request.

### Request and response contract

#### Request

External ID sends event `microsoft.graph.authenticationEvent.passwordUpdate` with `onPasswordUpdateCalloutData`.

Example (abridged):

```json
{
  "type": "microsoft.graph.authenticationEvent.passwordUpdate",
  "data": {
    "@odata.type": "microsoft.graph.onPasswordUpdateCalloutData",
    "tenantId": "aaaabbbb-0000-cccc-1111-dddd2222eeee",
    "authenticationEventListenerId": "11112222-bbbb-3333-cccc-4444dddd5555",
    "customAuthenticationExtensionId": "22223333-cccc-4444-dddd-5555eeee6666",
    "encryptedPasswordContext": "{five-part-JWE}",
    "authenticationContext": {
      "correlationId": "aaaa0000-bb11-2222-33cc-444444dddddd",
      "user": {
        "id": "00aa00aa-bb11-cc22-dd33-44ee44ee44ee",
        "userPrincipalName": "user@contoso.com"
      }
    }
  }
}
```

#### Encrypted password context

Decrypt `encryptedPasswordContext` and read:

- `user-password`
- `username`
- `nonce`

#### Response

Return HTTP `200 OK` with exactly one action and unchanged nonce:

```json
{
  "data": {
    "@odata.type": "microsoft.graph.onPasswordUpdateResponseData",
    "nonce": "45aa0eaa-bb11-cc22-dd33-44ee44ee44ee",
    "actions": [
      {
        "@odata.type": "microsoft.graph.passwordUpdate.continueWithDefaultBehavior"
      }
    ]
  }
}
```

## Stage 6: Test and validate

1. Run user flow from in-scope app.
1. Complete SSPR with a test user.
1. Verify legacy provider password update occurred.
1. Verify response payload validity and nonce echo.
1. Validate retry/idempotency behavior.
1. Validate listener expiration renewal path.

## Monitor and recover

- Capture endpoint logs by `correlationId`, `listenerId`, and nonce.
- Alert on callout errors and decryption failures.
- Alert before listener expiration.
- Keep replay-safe operational runbook for transient downstream failures.

## Troubleshooting

| Symptom | Likely cause | Resolution |
|---|---|---|
| No callback received | App out of scope, listener expired, or SSPR not started from scoped app | Verify listener conditions, expiration, and flow entry point |
| `CustomExtensionPermissionNotGrantedToServicePrincipal` | Consent missing | Grant and admin-consent required application permission |
| Invalid nonce error | Response nonce differs from decrypted nonce | Echo nonce exactly as received |
| Invalid action error | Wrong action type/namespace/count | Return exactly one `microsoft.graph.passwordUpdate.continueWithDefaultBehavior` |
| Calls stopped after working | Listener expired | PATCH new `handler.expirationDateTime` |

## Frequently asked questions

### Can OnPasswordUpdate reject password reset?

No. OnPasswordUpdate is notify-and-continue.

### Does OnPasswordUpdate require per-user migration attributes?

No. Listener scope and conditions determine execution; no per-user migration flag is required for this event.

### Does OnPasswordUpdate clear an existing OnPasswordSubmit migration flag?

No. OnPasswordUpdate doesn't clear an existing OnPasswordSubmit (OPS) migration flag. If that flag remains enabled, a later legacy-password validation flow can still invoke OPS behavior. If your OnPasswordUpdate legacy write fails, include a reconciliation step so OPS state and legacy password state don't drift.

### Can one endpoint handle both OnPasswordSubmit and OnPasswordUpdate?

Yes. Route by event `type` and enforce per-event contract handling.

### Why does listener expiration matter?

Callbacks stop after expiration and resume only after renewal.

## Disable and clean up

To stop processing:

```http
DELETE https://graph.microsoft.com/beta/identity/authenticationEventListeners/{listener-id}
```

Then remove unused custom extension resources, app permissions, and encryption keys per your security policy.

## Related content

- [Just-in-time password migration to Microsoft Entra External ID](how-to-migrate-passwords-just-in-time.md)
- [Migrate users and credentials to External ID](how-to-migrate-users.md)
- [Custom authentication extensions overview](/entra/identity-platform/custom-extension-overview)
- [Enable self-service password reset](how-to-enable-password-reset-customers.md)
