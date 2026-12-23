---
title: Migrate SMS and voice users to Microsoft Authenticator phone sign-in
description: Set up and verify Microsoft Authenticator passwordless phone sign-in before the retirement of Microsoft-provided SMS and voice authentication.
author: marinasanchezz1
ms.author: marisanchez
ms.topic: how-to
ms.date: 12/23/2026
ms.custom: msecd-doc-authoring-1026
ai-usage: ai-generated
#customer intent: As an identity administrator, I want to move SMS and voice users to passwordless phone sign-in so that they can still sign in after retirement.
---

# Migrate SMS and voice users to Microsoft Authenticator passwordless phone sign-in

Move users from SMS and voice to Microsoft Authenticator passwordless phone sign-in by enabling it for the same groups, then helping users activate and test it. Users sign in with number matching and their device PIN or biometrics instead of a password. Phone sign-in isn't the same as Authenticator push for multifactor authentication (MFA) or an Authenticator passkey. Microsoft recommends phishing-resistant methods such as passkeys where possible.

Complete migration before **February 1, 2027**, when retirement starts rolling out to in-scope users, including internal guest users. The rollout for Global Administrators and external users starts **July 1, 2027**. The Authenticator registration campaign registers push, not phone sign-in. The blocking sign-in prompt for users who only have SMS or voice doesn't offer phone sign-in registration. Don't wait for either prompt to activate this method.

## Prerequisites

Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) in the affected tenant. Check the roles and licenses for your path.

| Task | Role | License |
| --- | --- | --- |
| Enable Authenticator or Temporary Access Pass (TAP) | Authentication Policy Administrator | Phone sign-in doesn't need a Conditional Access policy. Confirm license coverage for phone sign-in and for TAP if you use it. |
| Review or change device registration settings | Cloud Device Administrator | No Conditional Access license required for basic device registration. Intune enrollment is separate. |
| Manage assigned security groups | Groups Administrator or User Administrator | No P1 license required. |
| Require a strength across all resources | Security Administrator for a custom strength; Conditional Access Administrator for the policy | Microsoft Entra ID P1 or P2 for users in scope. |
| Check registration or sign-in | Reports Reader; Security Reader for applied Conditional Access policies | Sign-in logs: Free and higher. Authentication methods reports: P1 or P2. |
| Inspect or recover user methods | Authentication Administrator for eligible nonadmins; Privileged Authentication Administrator for admins | Issue a TAP only for the direct setup or recovery path. |

Users need the latest Authenticator app on a supported Android or iOS phone with notifications on and a PIN or biometrics. Register the phone with each tenant where users sign in. Combined security information registration is already available in the public cloud and Government Community Cloud (GCC). For cloud and tenant exclusions, see [when retirement applies](concept-sms-voice-retirement-experience.md#when-the-changes-apply).

## Set up

Enable phone sign-in for your existing SMS and voice groups. You don't need to create new migration groups or build a user-by-user list.

<a name='identify-affected-users'></a>

### Find the groups enabled for SMS and voice

Check both methods so you cover users enabled for either one.

1. Go to **Entra ID** > **Authentication methods** > **Policies** > **SMS**. If enabled, note the groups under **Include**, or whether it targets **All users**.
1. Return to **Policies** and check **Voice call** the same way.

Check **Exclude** on each method when confirming who's in scope. Someone excluded from SMS might still be enabled for voice. Don't copy those exclusions to Authenticator automatically or remove existing Authenticator assignments. If either method targets **All users**, enable the destination for **All users** too, or roll out in groups until everyone is covered.

If **Manage migration** isn't **Migration Complete**, also check the legacy **Per-user MFA** > **service settings** for **Text message to phone** and **Call to phone**. Check the legacy SSPR policy's user scope and **Mobile phone** and **Office phone** authentication methods too. Include users who still have access through either policy. See [how authentication method policies work together](concept-authentication-methods-manage.md#how-policies-work-together).

Review external identities before applying an **All users** authentication strength policy. External Microsoft Entra users can satisfy a phone-sign-in strength through their home tenant when your cross-tenant settings trust its MFA, but not through MFA in the resource tenant. Don't direct them to activate phone sign-in for their resource-tenant guest account. Coordinate home-tenant setup and trust, or use a supported resource-tenant method with an appropriately scoped policy. Don't treat an internal guest with local credentials as an external identity solely because its user type is **Guest**. See [authentication strengths for external users](concept-authentication-strength-external-users.md).

Note whether **Enable first factor sign-in** is selected for SMS. Phone sign-in can replace that first factor, but users still need working verification or a Temporary Access Pass (TAP) to enroll.

<a name='enable-authenticator-phone-sign-in'></a>

### Enable phone sign-in for the same groups

If Authenticator already allows phone sign-in for these users, skip to the device registration check. To test policy changes with fewer users first, use a small pilot group.

1. As an Authentication Policy Administrator, go to **Entra ID** > **Authentication methods** > **Policies** > **Microsoft Authenticator**.
1. Turn on **Enable**. Under **Include** > **Select groups** > **Add groups**, add the groups you found in SMS and voice. Keep existing assignments. If **All users** already covers them, leave that target in place.
1. Set **Authentication mode** to **Any** to allow phone sign-in and MFA push. Use **Passwordless** only if you don't want this assignment to allow push; new Authenticator users then need direct setup in the app with a TAP. **Push** alone doesn't allow phone sign-in.

    :::image type="content" source="./media/how-to-migrate-sms-voice-passwordless-phone-sign-in/authentication-mode-column.png" alt-text="Screenshot of the Authentication mode dropdown set to Any in Microsoft Authenticator settings.":::
1. Check **Exclude** for groups that would prevent these users from using Authenticator. Exclusions override inclusion; resolve any conflict with your organization's policy before proceeding.
1. Leave **Configure** unchanged and select **Save**.

Users still need to activate phone sign-in in the app. If you need to prevent push, also check whether another assignment allows it.

If your tenant already uses single-factor certificate-based authentication with phone sign-in as the second factor, that flow requires **Passwordless** mode, not **Any**. Test it separately from the passwordless primary sign-in in this guide. See [Microsoft Entra certificate-based authentication technical concepts](concept-certificate-based-authentication-technical-deep-dive.md).

### Check device registration settings

Phone sign-in requires Microsoft Entra device registration, not Microsoft Entra join or Intune enrollment.

1. As a Cloud Device Administrator, go to **Entra ID** > **Devices** > **Overview** > **Device settings**.
1. Under **Microsoft Entra join and registration settings**, check **Users may register their devices with Microsoft Entra**. Keep **All** if already set. If set to **None**, new personal devices can't register. Use an already registered approved phone or another method unless your organization approves changing the setting to **All**. If approved, select **Save** and reopen to verify. Don't change **Users may join devices to Microsoft Entra**.
1. Check **Maximum number of devices per user**. If a user is at the limit, open **Entra ID** > **Devices** > **All devices** to confirm their registered devices. Use an approved registered phone or follow your stale-device process. Don't delete an active device or raise the limit for the pilot.

    :::image type="content" source="./media/how-to-migrate-sms-voice-passwordless-phone-sign-in/device-registration-settings.png" alt-text="Screenshot of Device settings showing the device registration controls and per-user device limit.":::

If you use Conditional Access, [check device and security information policies](#keep-registration-and-recovery-available) before enrolling users.

<a name='register-and-activate-phone-sign-in'></a>
<a name='choose-how-users-enroll'></a>

## Deployment

Choose a deployment option for the groups you enabled:

- **Authentication strengths:** Require phone sign-in or another allowed passwordless method across all resources for the affected users, after they complete setup and testing.
- **Manual registration:** Help users register Authenticator, then activate and test phone sign-in in the app without adding an authentication strength requirement.

Authentication strengths enforce sign-in requirements; they don't enroll users in phone sign-in. Users need to register, activate, and test phone sign-in before you enforce a strength that requires it.

Start with a few users, send them their deadline and help desk contact, and keep existing methods until testing succeeds.

<a name='option-1-registration-campaign'></a>

The [registration campaign](how-to-mfa-registration-campaign.md) isn't a supported enrollment path for passwordless phone sign-in. The Authenticator campaign registers push, not phone sign-in. Users who already registered push still need to [activate and test phone sign-in in the app](#activate-and-test-passwordless-phone-sign-in). Don't treat campaign completion as phone sign-in readiness.

<a name='require-passwordless-sign-in-for-apps-with-conditional-access'></a>
<a name='option-2-authentication-strengths'></a>
<a name='optional-enforce-passwordless-sign-in-with-authentication-strengths'></a>

### Option 1: Authentication strengths

Use an [authentication strength](concept-authentication-strength-advanced-options.md) across **All resources** for all affected SMS and voice users, not just for a selected app. It requires Microsoft Entra ID P1 or P2. First have users [register, activate, and test phone sign-in](#option-3-manual-registration). You can configure the policy for the full migration scope in **Report-only** while users complete setup, but don't enforce it until users in scope can meet the strength. Don't turn off security defaults just to migrate users.

- **Allow phone sign-in or another passwordless method:** Use the built-in **Passwordless MFA** strength. It also accepts methods such as passkeys and Windows Hello for Business. [Apply the built-in strength](#apply-the-selected-strength-to-apps) without creating a custom one.
- **Require Authenticator phone sign-in specifically:** [Create a custom strength](#create-a-phone-sign-in-only-strength) for just that method. Push, a TAP, and a passkey don't satisfy this custom strength.

At the next sign-in evaluated by the enabled policy, users whose authentication doesn't meet the strength must use phone sign-in or another allowed method. Existing sessions aren't immediately interrupted, and a session that already meets the strength doesn't trigger another prompt.

Unlike push or software OATH, phone sign-in can't be activated from interrupted combined registration. An **All resources** policy doesn't change this limitation or force phone sign-in setup at the next MFA. Users who haven't activated an allowed method are blocked. Before turning on the policy, [test registration, recovery, and emergency access](#keep-registration-and-recovery-available).

#### Create a phone-sign-in-only strength

Choose the passwordless phone sign-in combination, not the password-plus-push combination.

1. As a Security Administrator, go to **Entra ID** > **Authentication methods** > **Authentication strengths** > **New authentication strength**.
1. On **Configure**, enter `SMS voice - require Authenticator phone sign-in` for **Name**. Under **Passwordless MFA**, select only **Microsoft Authenticator (Phone Sign-in)**. Leave every other combination unchecked.

    :::image type="content" source="./media/how-to-migrate-sms-voice-passwordless-phone-sign-in/phone-sign-in-strength-option.png" alt-text="Screenshot of the Microsoft Authenticator Phone Sign-in option under Passwordless MFA in the strength editor.":::
1. Select **Next**. On **Review**, confirm only that combination is selected, then choose **Create**. Reopen the strength and verify **Authentication Flows**.

<a name='apply-the-selected-strength-to-apps'></a>

#### Apply the selected strength across all resources

<a name='create-groups-for-pilot-and-rollout'></a>

Use the same SMS and voice groups you enabled for phone sign-in. If SMS or voice targets **All users**, use **All users** in the migration policy too, with emergency access and approved exceptions excluded. Keep the policy in **Report-only** until users in its scope have activated and tested a method that satisfies the selected strength.

For a brief validation before broad rollout, you can create a test group. In **Entra ID** > **Groups** > **All groups** > **New group**, select **Security**, name it `SMS voice - phone sign-in verified`, and select **Assigned** membership. Leave role assignment off and **Members** empty, then select **Create**. For an authorized TAP recipient group, use a separate group and name.

1. If you're using a test group, as a Groups Administrator, open **Entra ID** > **Groups** > **All groups** > the test group > **Members**. Select **+ Add**, pick users who've activated and tested phone sign-in, and select **Select**.
1. As a Conditional Access Administrator, go to **Entra ID** > **Conditional Access** > **Policies** > **New policy**. Set **Name** to `SMS voice - passwordless for apps`.
1. Under **Assignments** > **Users or workload identities**, set **What does this policy apply to?** to **Users and groups**. On **Include**, choose **Select users and groups**, check **Users and groups**, pick all affected SMS and voice groups, and choose **Select**. If the picker doesn't open, choose the count link under **Select**. Use **All users** if either source method targets everyone. A test group can temporarily replace this scope during validation, but isn't the final rollout scope.

    :::image type="content" source="./media/tutorial-enable-azure-mfa/tutorial-enable-azure-mfa-conditional-access-select-mfa-test-group.png" alt-text="Screenshot of the Conditional Access Users and groups picker with an example test group selected.":::
1. On **Exclude**, select **Users and groups**. Add your emergency access accounts (backup administrator accounts) or their group, plus any other users or groups approved to stay outside this policy. Select **Select** to confirm.
1. Under **Target resources** > **Resources (formerly cloud apps)** > **Include**, choose **All resources (formerly 'All cloud apps')**. Don't select individual apps or add resource exclusions for this migration policy. Leave **Conditions** and **Session** unconfigured so the new policy isn't limited to a location, device, or risk condition. Keep existing policies in place.
1. Under **Access controls** > **Grant**, choose **Grant access** > **Require authentication strength**. Choose **Passwordless MFA** or `SMS voice - require Authenticator phone sign-in`, then choose **Select**. Don't also choose **Require multifactor authentication** in this policy.

    :::image type="content" source="./media/concept-authentication-strengths/conditional-access-policy-authentication-strength-grant-control.png" alt-text="Screenshot of the Grant pane with Require authentication strength and an example strength selected.":::
1. Set **Enable policy** to **Report-only**, then select **Create**. Reopen the policy to verify all affected groups, user exclusions, **All resources**, and the strength.
1. As a Security Reader, open a fresh pilot sign-in in **Entra ID** > **Monitoring & health** > **Sign-in logs**. On **Report-only**, check that the policy evaluated for the user and app. Resolve unexpected failures or not-applied results. **Report-only: User action required** isn't proof the user can comply.
1. As a Conditional Access Administrator, reopen the policy. For a small validation, first replace the **Include** selection with only your validation group, select **Save**, and reopen to confirm that scope. If you aren't using a validation group, confirm everyone included has activated and tested a method that satisfies the selected strength. Set **Enable policy** to **On** and select **Save**. Test an included and an excluded user. On each sign-in event's **Conditional Access** tab, confirm success for the included user and that the policy didn't apply to the excluded user.
1. After validation, replace any test-only inclusion with all affected SMS and voice groups, or **All users** if applicable. Enforce the policy only after users in the expanded scope have activated and tested an allowed method. Retain the user exclusions and **All resources**. Verify enforcement across different resources, not just the app used for validation.

<a name='option-3-manual-registration'></a>
<a name='register-and-activate-phone-sign-in-manually'></a>

### Option 2: Manual registration

Send users the steps for their situation. Users who already registered Authenticator can go straight to activating phone sign-in.

| What the user already has | What to do |
| --- | --- |
| Authenticator push on a usable phone | [Activate phone sign-in in the app](#activate-and-test-passwordless-phone-sign-in). |
| Working credentials and verification, but no Authenticator registration | In **Any** mode, [register Authenticator in Security info](#set-up-authenticator-from-security-info), then activate phone sign-in. |
| No working verification or needs to enroll without push | [Issue a TAP for direct setup in the app](#issue-a-temporary-access-pass-for-direct-setup-or-recovery). Use **Passwordless** mode if you don't want to allow push. |

Phone sign-in can replace SMS as a first factor. Those users still need working verification to open **Security info**, or a TAP for direct enrollment. If neither path works, use an approved alternative such as a passkey that satisfies every applicable policy. A passkey doesn't satisfy the phone-sign-in-only strength; configure the user's applicable policies for the approved alternative and test access.

#### Set up Authenticator from Security info

In **Any** mode, users who can sign in and complete MFA can set up Authenticator in a browser. Users who already registered the app can skip to activation.

1. On a computer, sign in at [My Sign-Ins > Security info](https://mysignins.microsoft.com/security-info) and complete your current verification. Select **Add sign-in method** > **Microsoft Authenticator** > **Add**. If the picker shows **Authenticator app**, select it instead.
1. Install the [Microsoft Authenticator app](https://support.microsoft.com/authenticator/download-microsoft-authenticator) and allow notifications. In the browser, select **Next** to continue setup and **Next** on **Set up your account** to show the QR code.

    :::image type="content" source="./media/how-to-mfa-registration-campaign/setup.png" alt-text="Screenshot of Authenticator setup asking users to allow notifications and add a work or school account.":::
1. In Authenticator, select **Add account** > **Work or school account** > **Scan a QR code**. Allow camera access and scan the code. Don't share it.
1. In the browser, select **Next**. Enter the displayed number in the test notification and approve it. Select **Next** on the confirmation, then **Done** if shown. Confirm the Authenticator entry in **Security info**. This registers push, not phone sign-in.

#### Issue a Temporary Access Pass for direct setup or recovery

Use a TAP when users can't complete existing verification or must enroll without push. Verify their identity before issuing a pass.

1. As an Authentication Policy Administrator, go to **Entra ID** > **Authentication methods** > **Policies** > **Temporary Access Pass**. On **Enable and Target**, turn on **Enable**.
1. Under **Include** > **Select groups** > **Add groups**, pick the authorized TAP recipient group and choose **Select**. If you need a group, use the [assigned security group procedure](#create-groups-for-pilot-and-rollout) for just the users who need a pass. Check **Exclude**, select **Save**, and reopen to verify scope. Retain working assignments.
1. As an Authentication Administrator (Privileged Authentication Administrator for admins), go to **Entra ID** > **Users** > **All users** > the user > **Authentication methods** > **Add authentication method**. Under **Choose method**, select **Temporary Access Pass**. Clear **Delayed start time** for immediate use. Set **Activation duration** within policy and set **One-time use** to **Yes** if the user can finish in one session.
1. Select **Add**. Deliver the displayed pass securely, then select **OK** and verify the TAP entry. The pass value isn't shown again. Internal guests with local credentials can receive a TAP; resource tenants can't issue one to external guests.
1. Have the user install and open Authenticator, then select **Add account** > **Work or school account** > **Sign in**. Have them enter their user principal name (UPN), then the TAP when prompted. Continue to phone sign-in setup. With a one-time TAP, finish registration within 10 minutes of sign-in. If the pass expires or is used before setup finishes, verify the user again before issuing a new one.

#### Activate and test passwordless phone sign-in

Adding the account isn't enough. Make sure users activate phone sign-in in the app and test without a password.

1. In Authenticator, select the work or school account. Select **Set up Passwordless sign-in requests** if it isn't already active. Follow the app prompts to register the phone if asked. Confirm with your device PIN or biometrics.
1. In **Security info**, confirm the **Passwordless sign-in** entry under Microsoft Authenticator. Keep any **MFA Push** entry until you've checked what your policies require.

    :::image type="content" source="./media/how-to-migrate-sms-voice-passwordless-phone-sign-in/registered-phone-sign-in.png" alt-text="Screenshot of Microsoft Authenticator in Security info with the Passwordless sign-in entry.":::
1. In a private browser window, start a sign-in to a required app. Enter your work or school account and select **Next**. If offered a password, select **Other ways to sign in** > **Approve a request on my Authenticator app**.
1. In Authenticator, enter the browser's number, select **Approve**, and verify with your PIN or biometrics. Confirm the app opens without a password. Approve only the request you started.

    :::image type="content" source="./media/how-to-migrate-sms-voice-passwordless-phone-sign-in/phone-sign-in-number-match.png" alt-text="Screenshot of a passwordless sign-in prompt showing a number to enter in Authenticator.":::

<a name='roll-out-and-verify-completion'></a>

### Verify registration and use

Check a few users before contacting the rest. Test the phones and apps they need, including federation, internal guests, SMS first-factor users, and phone replacement where applicable. Authenticator doesn't support multiple account sign-ins on a device for guests. Verify [password reset](concept-sms-voice-retirement-experience.md#what-happens-to-sspr) and [NPS and RADIUS](concept-sms-voice-retirement-experience.md#what-happens-to-nps-and-radius) separately; phone sign-in isn't a password reset method.

1. With P1 or P2, open **Entra ID** > **Authentication methods** > **User registration details** as a Reports Reader. Under **Methods registered**, select **Microsoft Passwordless phone sign-in**. **Passwordless capable** and **Microsoft Authenticator app** don't prove phone sign-in is registered. Most users' details update within 36 hours, but rare delays can take longer. The report omits disabled and soft-deleted accounts.

    :::image type="content" source="./media/how-to-migrate-sms-voice-passwordless-phone-sign-in/registration-report-controls.png" alt-text="Screenshot of User registration details showing Methods registered, Passwordless capable, and Download.":::
1. On Free, or if the result is unclear, have an Authentication Administrator check the user's **Authentication methods** and confirm the **Passwordless sign-in** entry in **Security info**.
1. Open the user's test event in **Entra ID** > **Monitoring & health** > **Sign-in logs**. Confirm **Status** is **Success** and **Authentication Details** shows a successful passwordless phone sign-in. A password followed by push or a previously satisfied MFA claim doesn't prove phone sign-in works.

<a name='add-the-remaining-users'></a>

### Roll out to the remaining users

Once testing succeeds, help the rest of the users activate phone sign-in.

1. Send the appropriate registration and activation steps, deadline, and help desk contact to the remaining users in your SMS and voice groups. If you started with a smaller pilot group, add the remaining groups to the Authenticator policy. If you use an authentication strength, expand its **All resources** policy to cover all affected groups after they activate and test an allowed method. Don't wait for a registration campaign or a blocking MFA prompt to activate phone sign-in.
1. Check registration and successful phone sign-ins, and follow up with users who haven't finished. Use [registration and usage reports](#check-registration-and-recent-telephony-use) to prioritize follow-up, not to exclude users who haven't signed in recently.
1. Before the applicable deadline, confirm every affected user has tested phone sign-in or an approved alternative, such as a passkey, that satisfies every applicable policy. A passkey meets the built-in **Passwordless MFA** strength but doesn't satisfy the phone-sign-in-only custom strength. If a user follows another approved migration path, configure their applicable policies for that method and test access before counting them as migrated. Keep SMS and voice available during registration and testing; enabling Authenticator alone doesn't complete migration.

## Check registration and recent telephony use

Use reports to prioritize users without a working replacement. Check users in all the groups enabled for SMS or voice, not just those who appear in recent sign-ins.

1. With P1 or P2, as a Reports Reader, go to **Entra ID** > **Authentication methods** > **User registration details**. In **Methods registered**, look for **Mobile phone**, **Alternate Mobile Phone**, or **Office phone**. Select **Download** and compare with the phone sign-in registrations. A phone registration doesn't prove the user relies on it.
1. In any edition, go to **Entra ID** > **Monitoring & health** > **Sign-in logs** > **User sign-ins (interactive)**. Set **Date**, open the event, and check **Authentication Details** for SMS or calls. Note whether SMS was the first or second factor. The default retention is seven days on Free and 30 days on P1 and P2.
1. For a bulk review, select **Download** > **JSON**, then select **Download** under both `InteractiveSignIns_` and `InteractiveSignIns_AuthDetails_`. Match the files by sign-in ID. Split large downloads by date. Verify separately if a user is already using customer-managed telephony; registration and method names don't establish the provider.

**Activity** > **Usage** > **Sign-ins by authentication method** shows tenant-level attempts, not who needs to move.

## Keep registration and recovery available

Before rollout, test that a pilot user can register a phone and recover if they lose it. Keep emergency access separate from the new phone sign-in policy.

If retirement has reached the tenant and passkey registration isn't supported in the user's session, existing SMS or voice registrations can still verify identity for [My Sign-Ins](https://aka.ms/mysignins) so the user can register another method. This doesn't restore normal SMS or voice application sign-in or bypass Conditional Access. Users who register Authenticator for push there must still activate phone sign-in in the app. See the [unsupported passkey registration recovery path](concept-sms-voice-retirement-experience.md#scenario-4-the-user-cant-register-or-use-a-passkey).

1. As a Conditional Access Administrator, open **Entra ID** > **Conditional Access** > **Policies**. Under **Target resources** > **User actions**, review policies for **Register or join devices** and **Register security information**. Also review policies for **All resources**. Check **Grant**, **Conditions**, and **Session** so users can meet existing requirements during setup and recovery. A TAP doesn't bypass other grant controls. Don't weaken a phishing-resistant requirement to allow phone sign-in.
1. Have users register an approved backup method if policy permits it. For a lost or replaced phone, use a tested backup to open **Security info**, then register and activate Authenticator on the replacement. If no usable verification remains, [issue a TAP after verifying the user's identity](#issue-a-temporary-access-pass-for-direct-setup-or-recovery). Test an approved recovery path before enforcing the **All resources** policy; a backup method or a TAP doesn't satisfy a phone-sign-in-only strength. If recovery requires a temporary user exclusion, authorize and monitor it, then remove it as soon as phone sign-in is restored and tested.
1. Test [emergency access accounts](~/identity/role-based-access-control/security-emergency-access.md) with independent phishing-resistant credentials. If the new policy blocks access unexpectedly, have an administrator who can still sign in open **Entra ID** > **Conditional Access** > **Policies** > the new policy. Set **Enable policy** to **Report-only**, then select **Save**. Leave baseline protections in place and fix the issue before turning the policy back on.

## Troubleshoot phone sign-in

| Symptom | What to check |
| --- | --- |
| **Set up Passwordless sign-in requests** isn't available. | Verify the group is in **Any** or **Passwordless** mode, isn't excluded, and the correct work or school account is open. Check the app version, screen lock, and device registration in the correct tenant. If the user is new and in **Passwordless** mode, use direct setup in the app with a TAP rather than the QR flow. |
| Device registration doesn't complete. | Check **Device settings**, **Maximum number of devices per user**, and whether the device exists in **All devices**. Check **Register or join devices** policy requirements, including MFA. Test from an approved device and network; don't relax the policy without an approved replacement. |
| User sees a password prompt instead. | Check **Other ways to sign in** for **Approve a request on my Authenticator app**. On the phone, open Authenticator and resolve any pending request the user started. Verify that **Passwordless sign-in** appears in **Security info**, and that the app and tenant support the flow. For federation, test a fresh Microsoft Entra sign-in rather than assuming the federated prompt offers phone sign-in. |
| The user is blocked by the phone-sign-in strength before enrolling. | Verify the named policy and the effective group membership. Use approved registration or recovery before adding the user to enforcement. For a lost phone, use the recovery path and activate phone sign-in on the replacement device. Combined registration during an interrupted app sign-in can't activate this method. |
| The app test works, but access fails. | In the failed event, inspect **Authentication Details** and every applied policy in **Conditional Access**. A phishing-resistant strength doesn't accept phone sign-in. Check device or location restrictions and the selected strength. Don't count an alternate allowed method as proof of phone sign-in. |

## Related content

- [Passkeys by default and retirement of Microsoft-provided SMS and voice authentication](concept-sms-voice-retirement.md)
- [Passwordless sign-in with Authenticator](howto-authentication-passwordless-phone.md)
- [How authentication strengths work in Conditional Access](concept-authentication-strength-how-it-works.md)
