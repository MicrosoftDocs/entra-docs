---
title: Passkeys by default and retirement of Microsoft-provided SMS and voice authentication
description: Learn how to prepare for the retirement of Microsoft provided SMS and Voice authentication in Microsoft Entra ID and migrate users to passkeys.
ms.topic: how-to
ms.date: 12/17/2026
author: marinasanchezz1
ms.author: marisanchez
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1026
#customer intent: As an IT admin, I want to understand the SMS and Voice retirement timeline so that I can migrate my users to passkeys before the deadline.
---

# Passkeys by default and retirement of Microsoft-provided SMS and voice authentication

To help enterprises adopt AI at scale, it is imperative for users to use secure authentication and move from phishable authentication methods to phishing-resistant authentication methods like [passkeys](concept-authentication-passkeys-fido2.md). Therefore, Microsoft Entra ID is making passkeys the default sign-in experience, so every organization gets phishing-resistant security by default. SMS and voice are no longer positioned as secure authentication methods and will no longer be provided natively in Entra ID.

Starting September 1, 2026, passkeys become the default authentication experience and will be automatically enabled for users enabled for SMS or voice. From February 1, 2027, Microsoft-provided telephony delivery for SMS and voice will be retired for all users except Global Administrators and external users. For Global Administrators and external users, Microsoft-provided SMS and voice authentication will be retired on July 1, 2027. Customers who still require these methods should configure a telephony provider through Microsoft Security Store. [Choose Your Own Telephony Provider (CYOT)](concept-telephony-providers.md#available-telephony-providers) is generally available, with providers including Soprano and Telesign. For provider and offer information, see [Choose a telephony provider for SMS and voice authentication](concept-telephony-providers.md#available-telephony-providers).

If your organization uses SMS-based single-factor authentication (SMS 1F), where users sign in with an SMS code instead of a password, plan to migrate those users to passkeys. If passkeys aren't suitable, choose another supported authentication method that meets your organization's security and sign-in requirements.

For organizations that choose passwordless phone sign-in as an alternative, see [Migrate SMS and voice users to Microsoft Authenticator passwordless phone sign-in](how-to-migrate-sms-voice-passwordless-phone-sign-in.md).

Users who already sign in with passkeys, Windows Hello for Business, or another phishing-resistant method can continue using those methods. However, users who remain enabled for SMS or voice might still receive prompts to register passkeys on eligible devices. The July 1, 2027 retirement date applies to Global Administrators and external users. Internal guest users aren't included in that July 1 group and still follow the February 1, 2027 retirement date. To check who in your tenant still uses SMS or Voice, see [Find active SMS or Voice users in your tenant](#1-find-users-enabled-for-sms-or-voice).

## Retirement timeline

| Date | Milestone | What you should do |
|------|-----------|--------------------|
| September 1, 2026 | Tenants with users enabled for SMS or voice, those users are auto-enabled and nudged for Passkey registration upon MFA sign-in. | Notify end users of the changes happening. Use the [passkey deployment guide](how-to-deploy-phishing-resistant-passwordless-authentication.md) to prepare your environment for passkey use. |
| February 1, 2027 | Microsoft-provided SMS and voice authentication is retired for all users except Global Administrators and external users. Internal guest users remain in scope for the February 1 retirement. | Make sure users in scope for the February 1 retirement are on a phishing-resistant method (passkeys, Windows Hello, or FIDO2) before this date, or they might experience sign-in disruption. |
| After February 1, 2027 | Users in scope for the February 1 retirement whose **only available MFA method is SMS or voice** are required to register a passkey during sign-in to continue accessing their account. This prompt is **blocking**. Users must **register a passkey before they can continue to sign in** to their account.<br>**There is no opt out from this February 1 behavior for users in scope of the February 1 retirement.** | Migrate users in scope for the February 1 retirement to a phishing-resistant method or choose a telephony provider to continue using SMS or voice. |
| July 1, 2027 | Microsoft-provided SMS and voice authentication is retired for Global Administrators and external users. Internal guest users aren't included in this July 1 group and still follow the February 1, 2027 retirement date. | Make sure Global Administrators and external users are on a phishing-resistant method before this date, or they might experience sign-in disruption. |
| After July 1, 2027 | Global Administrators and external users whose **only available MFA method is SMS or voice** are required to register a passkey during sign-in to continue accessing their account. This prompt is **blocking**. Users must **register a passkey before they can continue to sign in** to their account.<br>**There is no opt out from this July 1 behavior for Global Administrators and external users.** | Migrate Global Administrators and external users to a phishing-resistant method or choose a telephony provider to continue using SMS or voice. |

## Prepare for transition to passkeys

### 1. Find users enabled for SMS or Voice

Microsoft recommends that you identify which users are enabled for SMS or Voice, before you plan your migration. Use the following steps to find each group.

To find users enabled for SMS or Voice, run this [PowerShell script](https://github.com/microsoft/entra-sms-voice-usage-analyzer). Ensure you have one of global reader, Authentication policy administrator, or Security reader roles enabled.

### 2. Move users to passkeys

Passkeys are the default phishing-resistant credential for Microsoft Entra ID. They're tied to a device or a synced credential store, use cryptographic keys instead of shared secrets, and are resistant to phishing, SIM-swap, and replay attacks.

Microsoft Entra ID supports two types of [passkeys](concept-authentication-passkeys-fido2.md):

- [Synced passkeys](concept-authentication-passkeys-fido2.md#types-of-passkeys) — passkeys saved to a platform credential manager (such as iCloud Keychain, or Google Password Manager) and synced across the user's devices. Best for users who already use a platform credential manager.
- [Device bound passkey](howto-authentication-passwordless-security-key-windows.md) — the passkey is created and stored on a user's device, such as Passkey in Microsoft Authenticator, Entra Passkey on Windows, FIDO2 hardware security key, and so on.

To enable passkeys for your tenant and plan your rollout, see [Plan a passkey deployment in Microsoft Entra ID](how-to-deploy-phishing-resistant-passwordless-authentication.md) and [Enable passkeys (FIDO2) for your organization](how-to-authentication-passkeys-fido2.md).

To view the full list of passwordless authentication methods that Entra ID supports, see [Microsoft authentication overview](overview-authentication.md).

> [!IMPORTANT]
> Starting September 1, 2026, users enabled for SMS or voice in the Microsoft Entra Authentication Methods Policy (AMP), or in legacy MFA settings, are automatically enabled for passkeys in AMP. These users are scoped to a passkey profile that allows all types of passkeys. As a one-time change, your registration campaign settings are set to **Microsoft managed** to target passkeys and bring these users into scope.
>
> When these users next sign in and complete MFA, the registration campaign nudges them to register a passkey. By default, users have unlimited snoozes of the nudge prompt. If you don't want automatic passkey enablement, use the [temporary opt-out](#temporarily-opt-out-of-the-automatic-passkey-enablement). If the registration campaign already changed to **Microsoft managed**, disable it separately to stop campaign nudges.

#### Proactively drive adoption with a registration campaign

You can enable a passkey registration campaign before it is automatically enabled for your SMS and Voice enabled users on September 1, 2026. A registration campaign prompts users to set up a passkey the next time they sign in and complete MFA. It's the most effective way to move users off SMS and Voice at scale without adding help-desk load.

Before configuring the registration campaign, ensure Passkey (FIDO2) is enabled as an authentication method and that your SMS/Voice users are included in a passkey-enabled authentication methods policy.

To configure a registration campaign for passkeys:

1. Sign in to the Microsoft Entra admin center as an Authentication Policy Administrator.
1. Go to **Entra ID > Authentication methods > Registration campaign**.
1. Set **State** to **Microsoft Managed** and target the security group of SMS and Voice users you created in step 1.

### 3. Evaluate a telephony provider in Microsoft Security Store for operational needs

> [!IMPORTANT]
> Choose Your Own Telephony Provider (CYOT) won't support SMS-based single-factor authentication (SMS 1F). Organizations using SMS 1F should migrate users to passkeys or another supported authentication method. Configuring a CYOT provider won't enable users to continue using SMS 1F after retirement.

Microsoft recommends passkeys as the primary migration path for all users where possible. If you operate in a regulated industry or have an operational need for a telephony channel — for example, specific compliance regimes that require an out-of-band SMS, or scenarios where no other method is workable — you can use a telephony provider available through Microsoft Security Store for those user segments.

1. Identify the specific user segments where you have a genuine regulatory or operational need for a telephony channel. Document the requirement, such as the applicable regulation or scenario.
1. Review the available providers, including Soprano and Telesign, and their offers in [Choose a telephony provider for SMS and voice authentication](concept-telephony-providers.md#available-telephony-providers).
1. Beginning October 30, 2026, customers who need to continue using SMS or voice can select and configure a telephony provider from Microsoft Security Store.
1. Stand up the carrier contract through the marketplace flow and test with a pilot group before broad rollout.
1. For every other user segment in your tenant, default to passkeys.


### 4. Communicate the change to your users

With passkeys enabled in your tenant, give your users clear notice of what's changing, when, and what they need to do before you start driving registration. Coordinated communications are the single biggest predictor of a smooth passkey rollout.

Microsoft recommends a phased communication plan aligned with the retirement timeline:

1. **Awareness** — announce that SMS and Voice are retiring, explain why, and tell users which method they'll move to.
1. **Action** — direct users to register a passkey, with step-by-step guidance for their device type (Windows Hello, iOS, Android).
1. **Reminder** — remind users who haven't yet registered a phishing-resistant method on the actions they should take.

Use [end-user communication templates](https://aka.ms/mfatemplates) for email, Teams, and employee communications portals. Microsoft recommends that you scope your messaging to the security group of SMS and Voice users you created in step 1, so the right people hear from you at the right time.

### 5. After retirement

Beginning February 1, 2027, Microsoft-provided SMS and voice delivery will be retired in Microsoft Entra ID for all users except Global Administrators and external users. Internal guest users remain in scope for the February 1, 2027 retirement.

If your tenant still has users in scope for the February 1, 2027 retirement enabled for SMS or voice and you haven't configured a telephony provider through Microsoft Security Store, those users can no longer use SMS or voice to complete MFA and sign in as usual.

After this date, users in scope for the February 1, 2027 retirement whose only available MFA method is SMS or voice are required to register a passkey during sign-in to continue accessing their account. This prompt is blocking. Users must register a passkey before they can continue signing in to their account.

**There is no opt out from this February 1 behavior for users in scope of the February 1 retirement.**

Beginning July 1, 2027, Microsoft-provided SMS and voice delivery will be retired for Global Administrators and external users. Internal guest users aren't included in that July 1 group and still follow the February 1, 2027 retirement date.

After this date, Global Administrators and external users whose only available MFA method is SMS or voice are required to register a passkey during sign-in to continue accessing their account. This prompt is blocking. Users must register a passkey before they can continue signing in to their account.

**There is no opt out from this July 1 behavior for Global Administrators and external users.**

To avoid sign-in disruption, make sure users register a passkey or move to another phishing-resistant authentication method before their applicable retirement date. If your organization has a valid business, regulatory, or operational need to keep using SMS or voice, configure a telephony provider before that date.

## Temporarily opt out of the automatic passkey enablement

A temporary opt-out is available for the September 1, 2026 through February 1, 2027 changes. This lets you stop automatic passkey enablement while you complete transition activities, such as configuring a telephony provider or migrating to other authentication methods.

To opt out, you need the Microsoft Graph `Policy.ReadWrite.AuthenticationMethod` permission. Update your authentication methods policy using Microsoft Graph and set the `passkeyDynamicMigration` property to `true`.

**Request**

```http
PATCH https://graph.microsoft.com/beta/policies/authenticationmethodspolicy
Content-Type: application/json

{
   "optOutSettings": {
     "passkeyDynamicMigration": true
   }
}
```

After this setting is applied, your tenant is excluded from automatic passkey enablement during the opt-out period, and you can edit the passkey settings. The opt-out doesn't undo the one-time registration campaign change to **Microsoft managed**. To stop campaign nudges, go to **Entra ID** > **Authentication methods** > **Registration campaign**, select **Edit**, set **State** to **Disabled**, and select **Save**. For more information, see [Configure the registration campaign policy](how-to-mfa-registration-campaign.md#enable-the-registration-campaign-policy-by-using-the-microsoft-entra-admin-center).

Beginning February 1, 2027, standard passkey migration and enforcement timelines apply regardless of this setting for users in scope of the February 1 retirement. Global Administrators and external users instead follow the July 1, 2027 retirement date. Internal guest users remain on the February 1, 2027 retirement date.

If your tenant still has users enabled for Microsoft-managed SMS or voice on their applicable retirement date, and you haven't configured a telephony provider through Microsoft Security Store, those users can no longer use SMS or voice to satisfy MFA requirements and continue signing in.

**There is no opt out for enforcement. This requirement applies to all tenants on the applicable retirement date for each user population.**

## Frequently asked questions

For answers to common questions about the SMS and voice retirement, telephony providers, opt-out options, and passkey migration, see [Frequently asked questions about SMS and voice retirement](concept-sms-voice-retirement-faq.yml).

## Related links

- [User and admin experience during retirement](concept-sms-voice-retirement-experience.md)
- [What are authentication methods?](overview-authentication.md)
- [Plan a passkey deployment](how-to-deploy-phishing-resistant-passwordless-authentication.md)
- [Authentication methods activity report](howto-authentication-methods-activity.md)
- [Frequently asked questions about telephony providers](telephony-providers-faq.yml)
