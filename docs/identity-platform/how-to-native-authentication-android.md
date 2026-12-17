---
title: Use Android Native Authentication with Microsoft Entra External ID
description: Add embedded native authentication V2 to an Android app with Kotlin. Sign customers in, create accounts, and reset passwords with Microsoft Entra External ID.
author: djanardhan98
ms.author: djanardhan
ms.topic: how-to
ms.custom: msecd-doc-authoring-1033
ms.date: 12/17/2026
ai-usage: ai-generated
#customer intent: As an Android developer, I want to handle the result of each authentication step so that customers see the screen my external tenant requests next.
---

# Use embedded native authentication V2 on Android with Microsoft Entra External ID

With embedded native authentication, customers sign in, create an account, or reset a password on screens you build. Microsoft Entra External ID determines which screen comes next. For example, after a customer enters an email address, your app might need to ask for a password, collect a code, or let the customer choose a verification method.

This guide uses Kotlin coroutines and the Microsoft Authentication Library (MSAL) for Android. All three journeys return the same result type, so your screens can share one result handler.

Before you begin, configure an app registration and user flow in an external tenant. Prepare an Android app with Kotlin coroutine support.

## Prerequisites

- [Configure an app for embedded native authentication](how-to-native-authentication-configure-app.md) in an external tenant. Enable public client and native authentication flows, and associate the app with a sign-up and sign-in user flow.
- Have the application (client) ID, directory (tenant) ID, and tenant subdomain ready. Don't put a client secret in the Android app.
- Use an Android app with Kotlin coroutine support. For a working project, see the [Android sample](https://github.com/Azure-Samples/ms-identity-ciam-native-auth-android-sample).
- If you plan to use browser fallback, register the Android redirect URI for your package name and signing certificate. Set `redirect_uri` in the MSAL configuration used for browser sign-in to that same URI, and configure the matching intent filter in your app manifest. The native-only JSON example below doesn't need `redirect_uri`.
- If you call a protected API, configure its delegated permissions and consent.

## Add MSAL and create the client

Configure one client for your registered app. You can use it for all three journeys.

1. In your app module's Gradle dependencies, add the latest stable release of [MSAL for Android](https://github.com/AzureAD/microsoft-authentication-library-for-android/releases) (`com.microsoft.identity.client:msal`) and sync the project.
1. Create `res/raw/native_auth_config.json`. Replace the three placeholders with your app and tenant values:

    ```json
    {
      "client_id": "<application-client-id>",
      "authorities": [
        {
          "type": "CIAM",
          "authority_url": "https://<tenant-subdomain>.ciamlogin.com/<tenant-id>"
        }
      ],
      "challenge_types": ["oob", "password"]
    }
    ```

    Native Android requests don't require a custom domain or a cross-origin resource sharing (CORS) proxy. If you use a tenant-verified custom domain, use its full authority URL. Keep any `challenge_types` and `capabilities` your V1 calls need; V2 doesn't use them to choose the next step.
1. Create the client once and pass it to the screens that start a journey. Call this function from a coroutine with your application context and `R.raw.native_auth_config`. The factory is synchronous, so the example calls it off the main thread. If initialization fails, show a setup error instead of starting a journey.

    ```kotlin
    import android.content.Context
    import com.microsoft.identity.client.PublicClientApplication
    import com.microsoft.identity.nativeauth.INativeAuthPublicClientApplication
    import kotlinx.coroutines.Dispatchers
    import kotlinx.coroutines.withContext

    suspend fun createClient(context: Context, configResource: Int): INativeAuthPublicClientApplication =
        withContext(Dispatchers.IO) {
            PublicClientApplication.createNativeAuthPublicClientApplication(
                context.applicationContext, configResource
            )
        }
    ```

## Start sign-in, sign-up, or password reset

The entry point determines how the journey starts. Its result tells you how to continue.

1. From the corresponding screen, collect the customer's username. Pass it to the V2 entry point for the journey they chose. Supply any delegated scopes or claims on the entry parameters, not when you submit a credential. Don't collect a password until the result asks for one.

    ```kotlin
    import com.microsoft.identity.nativeauth.INativeAuthPublicClientApplication
    import com.microsoft.identity.nativeauth.parameters.NativeAuthResetPasswordParametersV2
    import com.microsoft.identity.nativeauth.parameters.NativeAuthSignInParametersV2
    import com.microsoft.identity.nativeauth.parameters.NativeAuthSignUpParametersV2
    import com.microsoft.identity.nativeauth.statemachine.results.NativeAuthResultV2

    suspend fun signIn(client: INativeAuthPublicClientApplication, username: String, requestedScopes: List<String>) =
        client.signInV2(NativeAuthSignInParametersV2(username).apply { scopes = requestedScopes })

    suspend fun signUp(client: INativeAuthPublicClientApplication, email: String): NativeAuthResultV2 =
        client.signUpV2(NativeAuthSignUpParametersV2(email))

    suspend fun resetPassword(client: INativeAuthPublicClientApplication, username: String): NativeAuthResultV2 =
        client.resetPasswordV2(NativeAuthResetPasswordParametersV2(username))
    ```

1. Pass the result of each call to the same handler. Show a screen based on the **returned result**, not the journey you started. For example, sign-up can find an existing account and return a sign-in step. Tell the customer they're signing in, not choosing a new password.

## Connect a verification screen to the result handler

The code screen needs two things from the result: the destination to show the customer and the state to use when they respond.

1. Dispatch each `NativeAuthResultV2` by type. The example below connects a one-time code screen. Supply your own functions to show that screen, show the signed-in account, handle errors, and route the [other supported steps](#handle-the-other-steps). A result you don't recognize isn't a successful sign-in.

    ```kotlin
    import com.microsoft.identity.nativeauth.statemachine.errors.NativeAuthErrorV2
    import com.microsoft.identity.nativeauth.statemachine.results.NativeAuthResultV2
    import com.microsoft.identity.nativeauth.statemachine.states.AccountState

    fun handleResult(
        result: NativeAuthResultV2,
        showCode: (NativeAuthResultV2.CodeRequired) -> Unit,
        signedIn: (AccountState) -> Unit,
        showError: (NativeAuthErrorV2) -> Unit,
        handleOtherStep: (NativeAuthResultV2) -> Unit
    ) {
        when (result) {
            is NativeAuthResultV2.CodeRequired -> showCode(result)
            is NativeAuthResultV2.Complete -> signedIn(result.resultValue)
            is NativeAuthErrorV2 -> showError(result)
            else -> handleOtherStep(result)
        }
    }
    ```

1. When `showCode` runs, retain the supplied `CodeRequired` result for that screen. Use `sentTo`, `channel`, and `codeLength` from the result to tell the customer where to look and what to enter. On **Verify**, submit the code through that result's `nextState`. Disable repeat submissions while the request runs.

    ```kotlin
    import com.microsoft.identity.nativeauth.statemachine.errors.NativeAuthErrorV2
    import com.microsoft.identity.nativeauth.statemachine.results.NativeAuthResultV2

    suspend fun verifyCode(
        step: NativeAuthResultV2.CodeRequired,
        code: String,
        showInvalidCode: () -> Unit,
        dispatch: (NativeAuthResultV2) -> Unit
    ) {
        val result = step.nextState.submitCode(code)
        if (result is NativeAuthErrorV2 && result.isInvalidCode()) {
            showInvalidCode()
        } else {
            dispatch(result)
        }
    }
    ```

1. In `showInvalidCode`, keep the current screen open so the customer can correct a rejected code. On **Resend**, call `step.nextState.resendCode()` and dispatch its result. Resend is available only if the service returned a resend link for that step. If it's unavailable, tell the customer instead of showing a "code sent" message. If MSAL returns a new verification step, use its state and delivery details instead of the old ones. The same rule applies to `resendChallenge()`.

## Handle the other steps

Your tenant's user flow can request more than a first-factor code. Use the result type to distinguish a sign-in challenge from registration or recovery.

1. Add a branch for each result your app supports. In the table, `nextState` belongs to the result you just received. Feed the result of every operation back to the handler.

    | Result | What to show and call |
    | --- | --- |
    | `AuthMethodSelectionRequired` | Show only `result.authMethods`. Pass the selected `AuthMethod` object to `nextState.selectAuthMethod(method)`. Selection can occur during sign-in, recovery, or multifactor authentication (MFA). |
    | `PasswordRequired` or `ExistingAccountPasswordRequired` | Collect a password and call `nextState.submitPassword(password)` with a `CharArray`. The existing-account prompt asks for the **current** password. |
    | `ExistingAccountCodeRequired` | Explain that the code signs the customer in to their existing account. Use `nextState.submitCode(code)` or `nextState.resendCode()`. |
    | `AttributesRequired` | Build the form from `result.requiredAttributes`. Pass the collected `UserAttributes` to `nextState.submitAttributes(attributes)`. Don't include the reserved names `email` or `password`. |
    | `MFAVerificationRequired` | Ask for the code sent to the registered factor. Call `nextState.submitChallenge(code)` or `nextState.resendChallenge()`. |
    | `StrongAuthRegistrationRequired` | Let the customer choose an offered method from `result.authMethods` and supply a verification contact. Call `nextState.selectAuthMethod(method, verificationContact)` to register it. |
    | `StrongAuthVerificationRequired` | Verify the new contact with `nextState.submitChallenge(code)`, or request another code with `nextState.resendChallenge()`. |
    | `NewPasswordRequired` | Collect and confirm the new password, then pass it as a `CharArray` to `nextState.submitNewPassword(password)`. |
    | `SignInAfterSignUpRequired` or `SignInAfterResetPasswordRequired` | The account was created or the password was changed, but the customer isn't signed in. To sign in now, call `nextState.signIn()` without parameters. Otherwise, return to the sign-in screen. |

1. During a new native journey, wait for `Complete` before showing signed-in content. Keep its `resultValue` (`AccountState`).
1. On app launch, call `client.getCurrentAccount()`. For `GetAccountResult.AccountFound`, restore the signed-in screen using its `resultValue`; no new `Complete` result is needed. For `GetAccountResult.NoAccountFound`, show sign-in. Handle a cache lookup error separately from an empty cache.
1. To call a protected API, set `NativeAuthGetAccessTokenParameters.scopes` to the delegated scopes your API requires, then call `accountState.getAccessToken(parameters)` and handle the result. Set the scopes on this request even if you supplied them at sign-in. If `scopes` is null, MSAL requests only the default OpenID Connect scopes, not your API's permissions. An empty list is invalid.

## Handle errors and verify the journeys

Distinguish errors the customer can correct on the current screen from errors that require a new journey.

1. Handle `NativeAuthErrorV2` after both entry points and continuations. For example, use `isInvalidPassword()` for a rejected password, `isInvalidCode()` for a first-factor code, and `isInvalidChallenge()` for an MFA or registration code. If `isInvalidAttributes()` follows an attribute submission, correct the values and retry on the retained attribute state; the error doesn't supply a replacement state.
1. If the transaction is no longer usable, discard it and let the customer restart. If `isBrowserRequired()` is true, offer [browser fallback](concept-native-authentication-web-fallback.md) if you've configured it. Show actionable messages, not raw service errors. Don't log passwords, codes, tokens, or profile values.
1. Test sign-in with a test account, including an incorrect code and a resend when available. Relaunch the app and confirm that it restores the cached account without starting another sign-in.
1. Before testing sign-up or password reset, sign out any signed-in account with `accountState.signOut()` and confirm sign-out succeeded. All three V2 entry points reject a new journey while an account is signed in. If you finish sign-up without taking the optional sign-in step, there's no new session to sign out of before testing reset.
1. Create a test account and reset its password. Verify that neither operation alone opens signed-in content. If your tenant requires method selection, MFA, or registration, test those screens with the tenant policy enabled.

## Related content

- [Migrate an Android app from V1 to V2](how-to-migrate-native-authentication-v1-v2.md#android-migration).
- [Configure user attributes for embedded native authentication](concept-native-authentication-user-attributes.md).
