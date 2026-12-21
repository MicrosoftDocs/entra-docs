---
title: Microsoft Entra native authentication V2 JavaScript SDK overview
description: Explore Microsoft Entra native authentication V2 JavaScript SDK scenarios, setup, result states, error handling, and V1 migration.
ms.topic: overview
ms.date: 12/15/2026
ms.custom: msecd-doc-authoring-1026
ai-usage: ai-generated
# Customer intent: As a JavaScript developer, I want to understand the native authentication V2 SDK so that I can implement the appropriate authentication flows in my application.
---

# Microsoft Entra native authentication V2 JavaScript SDK overview

The Microsoft Entra native authentication V2 JavaScript SDK is a set of APIs for sign-up, sign-in, and password reset. It also supports multifactor authentication (MFA), with your application presenting each flow in its own interface. JavaScript and TypeScript applications use these APIs through `@azure/msal-browser/custom-auth` in Microsoft Authentication Library (MSAL) for JavaScript.

The React Next.js and Angular samples share SDK entry points, result states, and error types. Handle interactions returned for the active flow instead of assuming a fixed sequence. Review the tenant, application, and browser-transport prerequisites before you choose a sample.

## Prerequisites

- An external tenant and an application configured for native authentication. Complete [Configure an application](how-to-native-authentication-configure-app.md).
- The application ID and directory tenant GUID for your configuration.
- Browser transport configured according to [Native authentication CORS concepts](concept-native-authentication-cors.md).
- A user flow and test accounts configured for the authentication methods you want to test.

## SDK availability and scope

Use MSAL Browser **5.31.0 or later** for the JavaScript V2 integration described here.

The [JavaScript samples](https://github.com/Azure-Samples/ms-identity-ciam-native-javascript-samples/tree/c599ab8c02caa0e7fa63232b9745a6db598ca781/typescript/native-auth) demonstrate both V1 and V2. The sample revision used by this documentation includes shared result handlers for React Next.js and Angular.

## Supported SDK scenarios

The SDK exposes states for the following scenarios. Display only methods returned for the current transaction; SDK implementation isn't a guarantee that a method is enabled for every tenant or journey.

| Scenario | SDK behavior |
| --- | --- |
| **Sign-up** | Handles email verification, password collection, and required user attributes. A new account can return a state for explicit sign-in. |
| **Sign-in** | Handles password or email one-time passcode (OTP) verification and method selection. |
| **Password reset** | Handles account verification and a replacement password, followed by any required MFA or registration before sign-in continuation. |
| **MFA** | Handles selection and verification of an offered email or SMS method. |
| **Existing account during sign-up** | Verifies the existing account's password or email code and completes sign-in, including additional challenges when required. |
| **Authentication-method registration** | Registers an offered email or SMS method and verifies the contact when the service requests enrollment. |

## Client initialization and result states

The factory `CustomAuthPublicClientApplication.create(customAuthConfig)` returns `ICustomAuthPublicClientApplicationV2`. The V2 entry points are `signUpV2`, `signInV2`, and `resetPasswordV2`. Each accepts a username and optional scopes and claims. Collect a password only when the returned state requests it.

Each operation returns a result. Check `result.isFailed()` before reading its state. For a successful operation, use `result.isState("stateName")` to identify the next interaction. Retain `result.state` for the next user action.

| Returned state | Next interaction |
| --- | --- |
| **`passwordRequired`** | Call `submitPassword(password)` on `PasswordRequiredStateV2`. For sign-up, use `requestedPasswordAttribute` to configure the password field and collect profile attributes separately. |
| **`codeRequired`** | Call `submitCode(code)` or `resendCode()`. |
| **`existingAccountPasswordRequired`** | Submit the existing account's current password with `submitPassword(password)`. |
| **`existingAccountCodeRequired`** | Submit or resend the existing account's email code with `submitCode(code)` or `resendCode()`. |
| **`attributesRequired`** | Collect the requested attributes and call `submitAttributes(attributes)`. |
| **`authMethodSelectionRequired`** | Choose a method from `state.methods` and call `selectAuthMethod(method)`. |
| **`mfaVerificationRequired`** | Call `submitChallenge(code)` or `resendChallenge()`. |
| **`authMethodRegistrationRequired`** | Choose a returned registration method and call `selectAuthMethod(method, verificationContact)`. |
| **`authMethodVerificationRequired`** | Verify the registration contact with `submitChallenge(code)` or `resendChallenge()`. |
| **`newPasswordRequired`** | Call `submitNewPassword(password)`. |
| **`signInContinuation`** | Call `signIn()` without arguments to continue with the original authorization context. |
| **`completed`** | Read the account data from `result.data` and finish the flow. |

An existing-account sign-up can return `authMethodSelectionRequired` before requesting a password or email code. Show the offered `state.methods` and call `selectAuthMethod(method)`. Handle the returned `existingAccountPasswordRequired` or `existingAccountCodeRequired` state instead of assuming that sign-up always creates a new account.

Handle every result in the flow that started it, including results after MFA or registration. New-account sign-up and password reset can require explicit sign-in continuation. Existing-account verification during sign-up can complete sign-in directly; don't call `signIn()` again when the result is already `completed`.

## Shared error handling

`AuthFlowErrorV2` provides checks for browser-required, invalid-input, invalid-username, account-not-found, password, code, challenge, and attribute failures. Use `isInvalidCode()` for primary verification failures and `isInvalidChallenge()` for MFA or registration verification failures.

The samples map these errors through a shared handler and retain the current form for retryable failures. Their sign-up handlers restart sign-up after attribute-validation failures during attribute submission or new-account code verification. Don't assume a failed result provides a replacement interactive state.

Show an error for an unsupported state rather than calling a method from another state. Keep V1 and V2 active states separate when switching the sample's version.

## Next steps

- [Run the native authentication SDK quickstart](quickstart-native-authentication.md).
- [Migrate an existing V1 integration to V2](how-to-migrate-native-authentication-v1-v2.md#javascript-migration).
- [Configure browser transport and CORS](concept-native-authentication-cors.md).
- [Follow the Angular native authentication tutorial](tutorial-native-authentication-angular.md).
- [Follow the React Next.js native authentication tutorial](tutorial-native-authentication-react.md).

## Related content

- [Native authentication overview](concept-native-authentication.md).
- [Native Authentication API reference](reference-native-authentication.md).
