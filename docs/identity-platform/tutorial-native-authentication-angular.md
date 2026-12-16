---
title: "Tutorial: Use Microsoft Entra native authentication V2 in Angular"
description: Run the Angular sample with the Microsoft Entra native authentication V2 JavaScript SDK for sign-up, sign-in, MFA, and password reset.
ms.topic: tutorial
ms.date: 12/16/2026
ms.custom: msecd-doc-authoring-1026
ai-usage: ai-generated
# Customer intent: As an Angular developer, I want to follow the native authentication V2 sample so that I can handle authentication results and user interactions in my application.
---

# Tutorial: Use Microsoft Entra native authentication V2 in an Angular app

In this tutorial, you configure an Angular sample for Microsoft Entra native authentication with Microsoft Authentication Library (MSAL) for JavaScript. You follow the sample's sign-up, sign-in, multifactor authentication (MFA), and password-reset flows without rebuilding its UI components.

The sample uses returned states to select the next interaction. Review the tenant, application, and browser-transport prerequisites before you begin.

In this tutorial, you:

> [!div class="checklist"]
> - Configure the Angular sample.
> - Trace client initialization and shared result handling.
> - Follow sign-up, sign-in, and MFA.
> - Follow password reset and authentication-method registration.
> - Run the sample and verify the enabled journeys.

[!INCLUDE [applies-to-external-only](../external-id/includes/applies-to-external-only.md)]

[!INCLUDE [applies-to-authentication-native](../external-id/includes/applies-to-authentication-native.md)]

[!INCLUDE [native-authentication-public-preview](~/external-id/includes/native-authentication-public-preview.md)]

## Prerequisites

- An external tenant and public client application configured according to [Configure an application for native authentication](how-to-native-authentication-configure-app.md).
- The application ID, directory tenant GUID, and tenant-verified custom authentication domain.
- Familiarity with the [local cross-origin resource sharing (CORS) proxy implementation](how-to-native-authentication-cors-local.md#create-the-local-proxy).
- Node.js 22.x, npm 8.0.0 or later, and Git.
- Test accounts and a user flow configured for the methods you want to test. Prepare access to the offered email or SMS verification methods.
- Ports 4200 and 3001 available for the application and proxy.
- Familiarity with the [JavaScript SDK scenarios and result states](concept-native-authentication-javascript-sdk.md).

## Get and configure the sample

Install the dependencies defined by the sample and configure the local CORS proxy. Keep the proxy on your development computer, not shared hosting or production.

1. Clone the repository and open the Angular project:

    ```bash
    git clone https://github.com/Azure-Samples/ms-identity-ciam-native-javascript-samples
    cd ms-identity-ciam-native-javascript-samples/typescript/native-auth/angular-sample
    ```

1. Install the sample dependencies:

    ```bash
    npm install
    ```

1. Open `src/app/config/auth-config.ts` and replace `Enter_the_Application_Id_Here` with your application ID.
1. Set the complete `auth.authority` value to `https://<tenant-verified-custom-domain>/<tenant-GUID>`, substituting your verified hostname and tenant GUID.
1. Replace the sample's `proxy.config.js` and `cors.js` with the implementations in **Create the local proxy** in the local CORS proxy guide. Use the same custom domain and tenant GUID as `auth.authority`. Set `allowedOrigin` to `http://localhost:4200`.
1. Set `customAuth.authApiProxyUrl` to `http://localhost:3001/api` and save the file. Keep credentials and client secrets out of the browser configuration.

The sample's V2 start methods use the SDK's default scopes without custom claims. Its V1 challenge-type configuration doesn't select V2 methods.

## Trace the client and result handler

The existing service shares an initialization promise across components. The excerpts in this tutorial come from the sample's existing service, components, and result handler. They aren't standalone components: keep the surrounding imports, state getters, form bindings, loading controls, and error handling.

1. Open `src/app/services/auth.service.ts`. Its constructor stores the promise returned by `init()`, which calls `CustomAuthPublicClientApplication.create(customAuthConfig)`.
1. Follow `getClient()`. Components await its `ICustomAuthPublicClientApplicationV2` result before starting a journey. These methods in `AuthService` initialize the client once and expose that shared promise:

    ```typescript
    private async init(): Promise<ICustomAuthPublicClientApplicationV2> {
      this.authClient = await CustomAuthPublicClientApplication.create(customAuthConfig);
      return this.authClient;
    }

    getClient(): Promise<ICustomAuthPublicClientApplicationV2> {
      return this.authClientPromise;
    }
    ```

1. Open `src/app/components/v2/v2-result-handler.ts`. The shared `handleV2Result` function dispatches failures, interactive states, sign-in continuation, and completion.
1. Follow each component's `resultContext`. The sign-up component uses the following context to connect the shared handler to its forms, completion callback, and sign-in continuation:

    ```typescript
    private readonly resultContext: V2ResultContext = {
        flow: "signUp",
        view: this,
        rememberError: (presentation) => {
            this.initialErrorPresentation = presentation;
        },
        complete: (state, account) => this.complete(state, account),
        continueSignIn: (state) => this.continueSignIn(state),
        startResendCountdown: () => this.startResendCountdown(),
        stopResendCountdown: () => this.stopResendCountdown(),
    };
    ```

1. Review `v2-flow-utils.ts` in the same directory. In the shared handler's `failed` branch, these helpers turn the failure into a message and field errors:

    ```typescript
    const presentation = getV2ErrorPresentation(result.error);
    view.error = formatV2ErrorPresentation(presentation);
    view.fieldErrors = getV2FieldErrors(presentation);
    context.rememberError(presentation);
    ```

    Retryable failures retain the form. Sign-up attribute errors during attribute submission or new-account code verification require restarting sign-up.
1. Follow the component's completion callback. For example, `SignInV2Component` records the account and emits completion only after the handler receives a completed result:

    ```typescript
    private complete(state: CompletedStateV2, account?: CustomAuthAccountData): void {
        this.stopResendCountdown();
        this.state = state;
        this.code = "";
        this.fieldErrors = {};
        this.userData = account;
        this.completed.emit(account);
    }
    ```

Continue an active journey through its returned state instead of creating a new client for every operation. Keep V1 and V2 active states separate.

## Follow sign-up and existing-account verification

The sign-up component collects only the account information requested by the service. Start with a new test account, then compare the existing-account path.

1. Open `src/app/components/v2/sign-up-v2.component.ts`. Find the call that starts sign-up with the username and passes its result to the shared handler:

    ```typescript
    const client = await this.auth.getClient();
    const result = await client.signUpV2({
        username: this.username,
    });

    await handleV2Result(result, this.resultContext);
    ```

1. Follow `AttributesRequiredStateV2` to `submitAttributes(...)`. The component collects the service-requested profile attributes separately from the password. In `submitAttributes()`, it obtains `state` from `this.attributesState`, checks that the state exists, and submits the collected values:

    ```typescript
    const result = await state.submitAttributes(this.buildAttributes());
    await handleV2Result(result, this.resultContext, { type: "submitAttributes" });
    ```

1. Follow `PasswordRequiredStateV2` to `submitPassword(...)`. The new-password field uses `requestedPasswordAttribute`. The component's password handler accepts either the new-account password state or the existing-account password state:

    ```typescript
    async submitPassword(): Promise<void> {
        const state = this.passwordState ?? this.existingAccountPasswordState;
        if (!state) {
            this.error = "Restart sign-up before submitting a password.";
            return;
        }

        this.error = "";
        this.fieldErrors = {};
        this.loading = true;
        try {
            const result = await state.submitPassword(this.password);
            await handleV2Result(result, this.resultContext);
        } catch (error) {
            this.error = getThrownErrorMessage(error, "An unexpected sign-up error occurred.");
        } finally {
            this.loading = false;
        }
    }
    ```

1. If existing-account sign-up returns `AuthMethodSelectionRequiredStateV2`, show `state.methods`. In `selectAuthMethod()`, the component checks the active state and finds the selected method in that list before requesting its challenge:

    ```typescript
    const result = await state.selectAuthMethod(method);
    await handleV2Result(result, this.resultContext);
    ```

    Process the returned state before presenting a password or email-code prompt.
1. Compare `ExistingAccountPasswordRequiredStateV2` and `ExistingAccountCodeRequiredStateV2`. They verify the existing account's current password or email code rather than create another account.
1. Follow `CodeRequiredStateV2` to `submitCode(...)`. The component's `codeState` getter also accepts `ExistingAccountCodeRequiredStateV2`. After checking that state, `submitCode()` verifies the entered code and identifies the operation to the result handler:

    ```typescript
    const result = await state.submitCode(this.code);
    await handleV2Result(result, this.resultContext, { type: "submitCode", state });
    ```

1. Follow `resendCode()`. It reacquires the active code state before requesting another code. The operation type lets the handler update the resend countdown:

    ```typescript
    const result = await state.resendCode();
    await handleV2Result(result, this.resultContext, { type: "resend" });
    ```

1. Find `continueSignIn()`. When the service returns `signInContinuation`, the component calls `state.signIn()` without replacement scopes or claims and processes the next result:

    ```typescript
    const result = await state.signIn();
    await handleV2Result(result, this.resultContext);
    ```

Existing-account verification can complete sign-in directly, including required MFA or registration. Don't call `signIn()` again after `completed`; read account data only on completion.

## Follow sign-in and MFA

The sign-in component handles primary verification and any additional method returned for the same journey.

1. Open `src/app/components/v2/sign-in-v2.component.ts`. Its `resultContext` uses `flow: "signIn"`. Find the entry call:

    ```typescript
    const client = await this.auth.getClient();
    const result = await client.signInV2({
        username: this.username,
    });

    await handleV2Result(result, this.resultContext);
    ```

1. Follow the narrowed state getters. `submitPassword(password)` checks `this.passwordState` before submitting a password through `PasswordRequiredStateV2`:

    ```typescript
    const result = await state.submitPassword(password);
    await handleV2Result(result, this.resultContext);
    ```

    For email one-time passcode (OTP) sign-in, `submitCode()` checks `this.codeState` and processes the code result:

    ```typescript
    const result = await state.submitCode(this.code);
    await handleV2Result(result, this.resultContext, { type: "submitCode", state });
    ```

    Its `resendCode()` method uses the same primary-code resend pattern shown for sign-up.
1. When method selection is returned, follow `selectAuthMethod(methodId)`. It validates the active state and the selected ID before requesting the challenge:

    ```typescript
    async selectAuthMethod(methodId: string): Promise<void> {
        const state = this.methodSelectionState;
        if (!state) {
            this.error = "Restart sign-in before selecting an authentication method.";
            return;
        }

        const method = state.methods.find((item) => item.id === methodId);
        if (!method) {
            this.error = "The selected authentication method is no longer available.";
            return;
        }

        this.error = "";
        this.fieldErrors = {};
        this.loading = true;
        try {
            const result = await state.selectAuthMethod(method);
            await handleV2Result(result, this.resultContext);
        } catch (error) {
            this.error = getThrownErrorMessage(error, "An unexpected sign-in error occurred.");
        } finally {
            this.loading = false;
        }
    }
    ```

1. Follow `MFAVerificationRequiredStateV2`. `submitMfaCode()` obtains the active MFA state, checks it, and submits the verification code:

    ```typescript
    const result = await state.submitChallenge(this.code);
    await handleV2Result(result, this.resultContext);
    ```

    To request another MFA code, `resendMfaCode()` uses the challenge API, not the primary-code API:

    ```typescript
    const result = await state.resendChallenge();
    await handleV2Result(result, this.resultContext, { type: "resend" });
    ```

1. Follow `selectRegistrationMethod()` and `enrollAuthMethod()`. The first stores an offered registration method. The second checks that method and the trimmed verification contact before calling the registration state:

    ```typescript
    const result = await state.selectAuthMethod(method, contact);
    await handleV2Result(result, this.resultContext);
    ```

1. Follow `submitActivationCode()`. It obtains `AuthMethodVerificationRequiredStateV2` from `this.activationState` and verifies the new contact:

    ```typescript
    const result = await state.submitChallenge(this.code);
    await handleV2Result(result, this.resultContext);
    ```

    `resendActivationCode()` reacquires the activation state and requests another activation code:

    ```typescript
    const result = await state.resendChallenge();
    await handleV2Result(result, this.resultContext, { type: "resend" });
    ```

The verification form uses the returned `sentTo` and `codeLength`. Show only offered methods; SDK support doesn't enable an authentication method in the tenant.

## Follow password reset and continuation

The reset component verifies the account before accepting a replacement password. It continues handling MFA or registration when required.

1. Open `src/app/components/v2/reset-password-v2.component.ts`. Its `resultContext` uses `flow: "resetPassword"` and supplies a sign-in continuation callback.
1. Find the operation that starts reset:

    ```typescript
    const client = await this.auth.getClient();
    const result = await client.resetPasswordV2({
        username: this.username,
    });

    await handleV2Result(result, this.resultContext);
    ```

1. Follow `selectAuthMethod(methodId)`. It checks the active `AuthMethodSelectionRequiredStateV2` and finds the method in `state.methods` before requesting its verification challenge:

    ```typescript
    const result = await state.selectAuthMethod(method);
    await handleV2Result(result, this.resultContext);
    ```

1. Follow `submitCode()`. It obtains the active `CodeRequiredStateV2` and verifies the code:

    ```typescript
    const result = await state.submitCode(this.code);
    await handleV2Result(result, this.resultContext, { type: "submitCode", state });
    ```

    `resendCode()` uses `state.resendCode()` and the `"resend"` operation type, as in the other primary-code flows.
1. Follow `NewPasswordRequiredStateV2` to `submitNewPassword(newPassword)`. The component checks `this.newPasswordState` before updating the password and processing the result through the reset context:

    ```typescript
    const result = await state.submitNewPassword(newPassword);
    await handleV2Result(result, this.resultContext);
    ```

1. Follow any returned MFA or registration state in the reset context. The component uses `registerAuthMethod()`, `submitVerificationCode()`, and `resendVerificationCode()` for these interactions. When `signInContinuation` is returned, `continueSignIn()` calls `signIn()` without arguments:

    ```typescript
    const result = await state.signIn();
    await handleV2Result(result, this.resultContext);
    ```

Keep controls disabled while a submission or resend is active. Display safe failure messages without logging passwords, verification codes, tokens, or authentication bodies.

## Run and verify the sample

Run the local proxy and application in separate terminals.

1. Start the local CORS proxy from the sample directory:

    ```bash
    npm run cors
    ```

1. In another terminal, start the Angular development server from the sample directory:

    ```bash
    npm run start
    ```

1. Open `http://localhost:4200` and select **V2**. Keep the application and proxy processes running while you test.
1. Enter a new test email address and select **Sign Up**. Complete the displayed password, code, and attribute requirements. Confirm that the sample continues sign-in and displays the account.
1. Repeat sign-up with an existing test account. If method selection appears, choose an offered method before completing its current-password or email-code challenge and any required MFA or registration.
1. Enter a test account's email address and select **Sign In**. Complete the offered primary verification, registration, and MFA requirements.
1. Enter the test account's email address and select **Reset Password**. Complete verification, submit a new password, and confirm sign-in after any additional challenges.
1. Try an invalid verification code. Confirm that a safe error is shown and that a retry or resend uses the active form.
1. For a user flow that collects profile attributes, test a service-rejected attribute during attribute submission or new-account code verification. Confirm that the sample asks you to restart sign-up rather than resubmit through the failed state. Correct the values in the restarted journey.
1. In browser developer tools, confirm that authentication requests use the local proxy at `http://localhost:3001`, including requests selected through returned links. Don't capture tokens or request bodies in screenshots or support output.

## Clean up the session

End the local test without deleting shared tenant configuration.

1. Close the sample's browser tab.
1. Stop the Angular development server and local proxy in their terminals. Keep your tenant and application registration.

## Related content

- [JavaScript SDK scenarios and result handling](concept-native-authentication-javascript-sdk.md).
- [Migrate a V1 integration to V2](how-to-migrate-native-authentication-v1-v2.md#javascript-migration).
- [Run the React Next.js native authentication tutorial](tutorial-native-authentication-react.md).
- [Configure an Azure Front Door CORS proxy for production](how-to-native-authentication-cors-front-door.md).
