---
title: Use Embedded Native Authentication V2 in an iOS App
description: Learn how to use Swift to sign customers in, create accounts, and reset passwords in an iOS app with Microsoft Entra External ID.
ms.topic: how-to
ms.custom: msecd-doc-authoring-1033
ms.date: 12/15/2026
ai-usage: ai-generated
# Customer intent: As an iOS developer, I want to connect my app's screens to the authentication steps my external tenant requires.
---

# Use embedded native authentication V2 in an iOS app

With embedded native authentication, you build the screens in your iOS app and Microsoft Entra External ID determines which step comes next. For example, after you submit an email address, the service might ask for a password or offer a choice of methods. Wait for that response before you show the next screen.

Native authentication V2 is generally available on iOS. This guide uses the Microsoft Authentication Library (MSAL) for iOS and macOS. Installing the SDK doesn't enable authentication methods or single sign-on in your tenant.

## Prerequisites

- [Configure an app for embedded native authentication](how-to-native-authentication-configure-app.md) in an external tenant. Enable public client and native authentication flows and associate the app with a sign-up and sign-in user flow.
- Record the application (client) ID, tenant subdomain, and directory (tenant) ID. Don't include a client secret in your app.
- If your app uses browser sign-in or browser fallback, register an iOS redirect URI for your bundle ID and configure the matching URL scheme in your iOS app. Native authentication alone doesn't require a redirect URI.
- Use Xcode and a Swift project that targets iOS 17 or later. In **Signing & Capabilities**, add **Keychain Sharing** and the `com.microsoft.adalcache` group.
- To call a protected API, configure its delegated permissions and obtain the required consent.

## Add MSAL and create a client

1. In Xcode, select **File** > **Add Package Dependencies** and enter `https://github.com/AzureAD/microsoft-authentication-library-for-objc`.
1. Under **Dependency Rule**, select **Up to Next Major Version**. Set the minimum version to the [latest stable MSAL release](https://github.com/AzureAD/microsoft-authentication-library-for-objc/releases) and add the **MSAL** product to your app target.
1. Create one client with your registered app's settings. Pass the tenant subdomain without `.ciamlogin.com` and the directory ID as a UUID. The following example uses the default tenant domain.

```swift
import Foundation
import MSAL

func makeClient(clientID: String, subdomain: String, tenantID: UUID) throws
    -> MSALNativeAuthPublicClientApplication {
    guard let url = URL(string: "https://\(subdomain).ciamlogin.com/\(tenantID.uuidString)/") else {
        throw URLError(.badURL)
    }
    let authority = try MSALCIAMAuthority(url: url)
    let config = MSALNativeAuthPublicClientApplicationConfig(
        clientId: clientID, authority: authority, challengeTypes: []
    )
    return try MSALNativeAuthPublicClientApplication(nativeAuthConfiguration: config)
}
```

Use the full authority URL rather than the `tenantSubdomain` initializer. Native HTTP requests don't require a custom domain or a cross-origin resource sharing (CORS) proxy. V2 ignores `challengeTypes`. If your app also uses V1, keep the challenge types that V1 needs.

## Connect a password screen to the flow

Implement `MSALNativeAuthFlowDelegate` through the protocols for the steps your app handles. Each callback supplies a state object. Retain that object until the user responds, and use it to continue the same flow instead of starting another request.

This example handles a password prompt, completion, and errors. Supply closures that present your password screen, show the signed-in account, and handle errors. Keep a strong reference to the delegate while the flow is active.

```swift
@MainActor
final class PasswordFlow: NSObject, MSALNativeAuthPasswordRequiredDelegate {
    private var step: MSALNativeAuthPasswordRequiredState?
    let showPassword: () -> Void
    let signedIn: (MSALNativeAuthUserAccountResult) -> Void
    let showError: (MSALNativeAuthFlowError) -> Void

    init(showPassword: @escaping () -> Void,
         signedIn: @escaping (MSALNativeAuthUserAccountResult) -> Void,
         showError: @escaping (MSALNativeAuthFlowError) -> Void) {
        self.showPassword = showPassword
        self.signedIn = signedIn
        self.showError = showError
    }

    func onPasswordRequired(state: MSALNativeAuthPasswordRequiredState,
                            scenario: MSALNativeAuthFlowScenario) {
        step = state
        showPassword()
    }

    func submit(_ password: String) {
        step?.submitPassword(password, delegate: self)
    }

    func onFlowCompleted(result: MSALNativeAuthUserAccountResult,
                         scenario: MSALNativeAuthFlowScenario) {
        step = nil
        signedIn(result)
    }

    func onFlowError(error: MSALNativeAuthFlowError,
                     scenario: MSALNativeAuthFlowScenario) {
        if !error.isInvalidPassword {
            step = nil
        }
        showError(error)
    }
}
```

Call `submit(_:)` only after `onPasswordRequired` presents the password screen. Use a secure text field and don't store the password. Disable the submit button while a request is in progress. Keep a separate delegate for each journey. The `scenario` value identifies the kind of journey, not a unique request.

> [!IMPORTANT]
> The example handles only a password step. If the service requests a step whose protocol your delegate doesn't implement, MSAL reports `isNotImplemented`. Add the [other callbacks](#handle-the-next-step) your user flow can request before testing with customers.

## Start a journey

Call one of the following functions from the corresponding screen. Pass your retained delegate as `flow`. Set delegated scopes and claims when you start the journey, not when you submit a password or finish account creation.

### Sign in

Pass the customer's email address or a username that your tenant supports. Don't pass a password in the entry parameters.

```swift
@MainActor
func signIn(client: MSALNativeAuthPublicClientApplication, username: String,
            scopes: [String], claims: MSALClaimsRequest?, flow: MSALNativeAuthFlowDelegate) {
    let parameters = MSALNativeAuthSignInParametersV2(username: username)
    parameters.scopes = scopes
    parameters.claimsRequest = claims
    client.signInV2(parameters: parameters, delegate: flow)
}
```

### Create an account

Provide any profile values you've already collected. If MSAL requests more [user attributes](concept-native-authentication-user-attributes.md), build the form from `state.attributes` and submit a `[String: Any]` dictionary.

```swift
@MainActor
func signUp(client: MSALNativeAuthPublicClientApplication, email: String,
            attributes: [String: Any]?, scopes: [String], claims: MSALClaimsRequest?,
            flow: MSALNativeAuthFlowDelegate) {
    let parameters = MSALNativeAuthSignUpParametersV2(username: email)
    parameters.attributes = attributes
    parameters.scopes = scopes
    parameters.claimsRequest = claims
    client.signUpV2(parameters: parameters, delegate: flow)
}
```

If the account already exists, explain that the next step signs the customer in rather than creating another account. If the account has multiple supported authentication methods, MSAL first calls `onAuthMethodSelectionRequired` with the `.signIn` scenario, even though your app started sign-up. Show `state.authMethods` and call `selectAuthMethod(_:delegate:)` with the customer's selection. After selection, handle `onPasswordRequired` or `onCodeRequired`. When there's only one supported method, MSAL skips selection and calls `onExistingAccountPasswordRequired` or `onExistingAccountCodeRequired` instead. Use the state that MSAL returns to continue.

### Reset a password

Start with the account identifier. Offer only the recovery methods the service returns. After verification, ask the customer to enter and confirm a new password. MSAL checks when the password update finishes.

```swift
@MainActor
func resetPassword(client: MSALNativeAuthPublicClientApplication, username: String,
                   scopes: [String], claims: MSALClaimsRequest?, flow: MSALNativeAuthFlowDelegate) {
    let parameters = MSALNativeAuthResetPasswordParametersV2(username: username)
    parameters.scopes = scopes
    parameters.claimsRequest = claims
    client.resetPasswordV2(parameters: parameters, delegate: flow)
}
```

## Handle the next step

For each callback, replace the previous state with the new one. Pass the same delegate to the continuation. For example, implement `MSALNativeAuthCodeRequiredDelegate` for `onCodeRequired`. Don't assume that every customer receives the same sequence of prompts.

| Callback | What to do with the returned state |
| --- | --- |
| `onAuthMethodSelectionRequired` | Show `state.authMethods`. Pass the customer's selection from that list to `selectAuthMethod(_:delegate:)`. |
| `onCodeRequired` or `onExistingAccountCodeRequired` | Show the destination and code length. Call `submitCode(_:delegate:)` or `resendCode(delegate:)`. |
| `onPasswordRequired` or `onExistingAccountPasswordRequired` | Collect the password and call `submitPassword(_:delegate:)`. |
| `onAttributesRequired` | Call `submitAttributes(_:delegate:)` with the collected values. |
| `onMFAVerificationRequired` | Verify a registered factor with `submitChallenge(_:delegate:)`. To resend the challenge, call `resendChallenge(delegate:)`. |
| `onStrongAuthRegistrationRequired` | Only when the service requests registration, collect a contact for an offered method and call `selectAuthMethod(_:verificationContact:delegate:)`. |
| `onStrongAuthVerificationRequired` | Verify the new contact with `submitChallenge(_:delegate:)` or request another code with `resendChallenge(delegate:)`. |
| `onNewPasswordRequired` | Call `submitNewPassword(_:delegate:)` with the confirmed password. |
| `onSignInAfterSignUpRequired` or `onSignInAfterResetPasswordRequired` | Offer to sign in with `state.signIn(delegate: flow)` or return to the sign-in screen. Don't pass another parameter object. |

MSAL for iOS doesn't support SMS as a primary sign-in method, even if your tenant uses SMS verification for recovery or multifactor authentication (MFA).

## Handle errors and completion

In `onFlowError`, stop the loading indicator. Show a message the customer can act on, not the raw error. Don't log passwords, codes, tokens, or profile values.

- For `isInvalidPassword`, `isInvalidCode`, or `isInvalidChallenge`, let the customer correct the input if the state is still usable.
- For `isInvalidAttributes` after `onAttributesRequired`, keep the form and its metadata. Correct and resubmit the values with the active attribute state. Don't wait for a replacement callback.
- MSAL can automatically submit values from `parameters.attributes` before calling `onAttributesRequired`. If the service rejects those values and no attribute state was returned, don't try to resubmit through another state. Let the customer correct the values and restart with a new `signUpV2` call and corrected `parameters.attributes`. Alternatively, restart with `parameters.attributes` set to `nil` and collect the values when `onAttributesRequired` returns an attribute state.
- If the transaction expires or the state is no longer usable, discard it and restart. For `isBrowserRequired`, offer [browser fallback](concept-native-authentication-web-fallback.md) if you've configured it.

Account creation and password reset don't sign the customer in. Wait for `onFlowCompleted` before showing authenticated content. Retain the `MSALNativeAuthUserAccountResult` and use `getAccessToken(parameters:delegate:)` with a separate `CredentialsDelegate` to request an access token for your API. Handle both success and failure.

On the next launch, call `client.getNativeAuthUserAccount()`. If it returns `nil`, show sign-in. For local sign-out, call `signOut()` on the account result and clear the app's account information.

## Verify the integration

1. Use a test account to sign in. Check that an incorrect password lets you retry without starting a second flow.
1. Create a test account and verify that your app waits for sign-in to finish before showing authenticated content.
1. Reset the password and sign in with the new password. If the user flow requires MFA, test with a registered factor and request a replacement code.

## Upgrade from a preview

If you used a preview of native authentication V2, [update MSAL to the latest stable release](#add-msal-and-create-a-client). Replace the entry parameters with the V2 types shown above, move password collection into the state callbacks, and remove parameters other than the delegate from post-journey sign-in. Replace `onAttributesInvalid` with the `isInvalidAttributes` error check.

If your app uses V1, follow [Migrate embedded native authentication from V1 to V2](how-to-migrate-native-authentication-v1-v2.md#ios-migration). Updating the package alone doesn't switch your app to V2.
