---
title: On-premises password writeback with self-service password reset
description: Learn how Microsoft Entra ID writes password resets and changes back to on-premises Active Directory for users synchronized from AD.
ms.topic: concept-article
ms.date: 11/25/2026
ms.reviewer: tilarso
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1023
#customer intent: As an IT administrator, I want to understand Microsoft Entra password writeback so that I can plan password resets for users who need on-premises AD access.
---
# How does self-service password reset writeback work in Microsoft Entra ID?

Microsoft Entra self-service password reset (SSPR) lets users reset their passwords in the cloud. For users managed in on-premises Active Directory Domain Services (AD DS) and synchronized to Microsoft Entra ID, password writeback sends supported password resets and changes from Microsoft Entra ID to AD DS in real time. Use [Microsoft Entra Connect](~/identity/hybrid/whatis-hybrid-identity.md) or [Microsoft Entra Cloud Sync](tutorial-enable-cloud-sync-sspr-writeback.md) for this flow.

> [!IMPORTANT]
> This conceptual article explains to an administrator how self-service password reset writeback works. If you're an end user already registered for self-service password reset and need to get back into your account, go to https://aka.ms/sspr.
>
> If your IT team hasn't enabled the ability to reset your own password, reach out to your helpdesk for additional assistance.

Cloud-managed users provisioned from Microsoft Entra ID to AD use the same Cloud Sync password writeback component. See [Configure password writeback for Microsoft Entra ID users provisioned to AD](../hybrid/cloud-sync/how-to-configure-password-writeback.md) for guidance on that flow.

For AD-managed users synchronized to Microsoft Entra ID, password writeback is supported with the following hybrid identity models:

* [Password hash synchronization](~/identity/hybrid/connect/how-to-connect-password-hash-synchronization.md)
* [Pass-through authentication](~/identity/hybrid/connect/how-to-connect-pta.md)
* [Active Directory Federation Services](~/identity/hybrid/connect/how-to-connect-fed-management.md)

> [!NOTE]
> SSPR with password writeback is supported for users in [password hash synchronization (PHS) staged rollout](~/identity/hybrid/connect/how-to-connect-staged-rollout.md#supported-scenarios) when you use [Microsoft Entra Cloud Sync](tutorial-enable-cloud-sync-sspr-writeback.md). Password writeback through Microsoft Entra Connect Sync isn't supported for users in staged rollout.

For users synchronized from AD to Microsoft Entra ID, password writeback provides the following features:

* **Enforcement of on-premises Active Directory Domain Services (AD DS) password policies**: When a user resets their password, it's checked to ensure it meets your on-premises AD DS policy before committing it to that directory. This review includes checking the history, complexity, age, password filters, and any other password restrictions that you define in AD DS.
* **Zero-delay feedback**: Password writeback is a synchronous operation. Users are notified immediately if their password doesn't meet the policy or can't be reset or changed for any reason.
* **Supports password changes from the access panel and Microsoft 365**: When federated or password hash synchronized users come to change their expired or non-expired passwords, those passwords are written back to AD DS.
* **Supports password writeback when an admin resets them from the Microsoft Entra admin center**: When an admin resets a user's password in the [Microsoft Entra admin center](https://entra.microsoft.com), if that user is federated or password hash synchronized, the password is written back to on-premises. This functionality is currently not supported in the Office admin portal.
* **Doesn't require any inbound firewall rules**: Password writeback uses an Azure Service Bus relay as an underlying communication channel. All communication is outbound over port 443.
* **Supports side-by-side domain-level deployment** using [Microsoft Entra Connect](tutorial-enable-sspr-writeback.md) or [cloud sync](tutorial-enable-cloud-sync-sspr-writeback.md) to target different sets of users depending on their needs, including users who are in disconnected domains.  

> [!NOTE]
> The on-premises service account that handles password write-back requests cannot change the passwords for users that belong to protected groups. Administrators can change their password in the cloud but they cannot use password write-back to reset a forgotten password for their on-premises user. For more information about protected groups, see [Protected accounts and groups in AD DS](/windows-server/identity/ad-ds/plan/security-best-practices/appendix-c--protected-accounts-and-groups-in-active-directory).

To get started with SSPR writeback, complete either one or both of the following tutorials:

- [Tutorial: Enable self-service password reset (SSPR) writeback](tutorial-enable-sspr-writeback.md)
- [Tutorial: Enable Microsoft Entra Connect cloud sync self-service password reset writeback to an on-premises environment](tutorial-enable-cloud-sync-sspr-writeback.md)

<a name='azure-ad-connect-and-cloud-sync-side-by-side-deployment'></a>

## Microsoft Entra Connect and cloud sync side-by-side deployment

You can deploy Microsoft Entra Connect and cloud sync side-by-side in different domains to target different sets of users. This helps existing users continue to writeback password changes while adding the option in cases where users are in disconnected domains because of a company merger or split. Microsoft Entra Connect and cloud sync can be configured in different domains so users from one domain can use Microsoft Entra Connect while users in another domain use cloud sync. Cloud sync can also provide higher availability because it doesn't rely on a single instance of Microsoft Entra Connect. For a feature comparison between the two deployment options, see [Comparison between Microsoft Entra Connect and cloud sync](~/identity/hybrid/cloud-sync/connect-to-cloud-sync-decision-guide.md#comparison-between-microsoft-entra-connect-and-cloud-sync). 

> [!NOTE]
> When Microsoft Entra Connect Cloud Sync and Microsoft Entra Connect Sync coexist and are configured for the same domain, all password writeback operations for users synchronized from that domain are processed by the Cloud Sync agent.

## How password writeback works

The connector-space and metaverse lookup described in this section applies to Microsoft Entra Connect Sync.

When a user account configured for federation, password hash synchronization (or, in the case of a Microsoft Entra Connect deployment, pass-through authentication) attempts to reset or change a password in the cloud, the following actions occur:

1. A check is performed to see what type of password the user has. If the password is managed on-premises:
   * A check is performed to see if the writeback service is up and running. If it is, the user can proceed.
   * If the writeback service is down, the user is informed that their password can't be reset right now.
1. Next, the user passes the appropriate authentication gates and reaches the **Reset password** page.
1. The user selects a new password and confirms it.
1. When the user selects **Submit**, the plaintext password is encrypted with a public key created during the writeback setup process.
1. The encrypted password is included in a payload that gets sent over an HTTPS channel to your tenant-specific service bus relay (that is set up for you during the writeback setup process). This relay is protected by a randomly generated password that only your on-premises installation knows.
1. After the message reaches the service bus, the password-reset endpoint automatically wakes up and sees that it has a reset request pending.
1. The service then looks for the user by using the cloud anchor attribute. For this lookup to succeed, the following conditions must be met:

   * The user object must exist in the AD DS connector space.
   * The user object must be linked to the corresponding metaverse (MV) object.
   * The user object must be linked to the corresponding Microsoft Entra connector object.
   * The link from the AD DS connector object to the MV must have the synchronization rule `Microsoft.InformADUserAccountEnabled.xxx` on the link.

   When the call comes in from the cloud, the synchronization engine uses the **cloudAnchor** attribute to look up the Microsoft Entra connector space object. It then follows the link back to the MV object, and then follows the link back to the AD DS object. Because there can be multiple AD DS objects (multi-forest) for the same user, the sync engine relies on the `Microsoft.InformADUserAccountEnabled.xxx` link to pick the correct one.

1. After the user account is found, an attempt to reset the password directly in the appropriate AD DS forest is made.
1. If the password set operation is successful, the user is told their password has been changed.

   > [!NOTE]
   > If the user's password hash is synchronized to Microsoft Entra ID by using password hash synchronization, there's a chance that the on-premises password policy is weaker than the cloud password policy. In this case, the on-premises policy is enforced. This policy ensures that your on-premises policy is enforced in the cloud, no matter if you use password hash synchronization or federation to provide single sign-on.

1. If the password set operation fails, an error prompts the user to try again. The operation might fail because of the following reasons:
    * The service was down.
    * The password they selected doesn't meet the organization's policies.
    * Unable to find the user in local AD DS environment.

   The error messages provide guidance to users so they can attempt to resolve without administrator intervention.

## Password writeback security

Password writeback is a highly secure service. To ensure your information is protected, a four-tiered security model is enabled as follows:

* **Tenant-specific service-bus relay**
   * When you set up the service, a tenant-specific service bus relay is set up that's protected by a randomly generated strong password that Microsoft never has access to.
* **Locked down, cryptographically strong, password encryption key**
   * After the service bus relay is created, a strong symmetric key is created that is used to encrypt the password as it comes over the wire. This key only lives in your company's secret store in the cloud, which is heavily locked down and audited, just like any other password in the directory.
* **Industry standard Transport Layer Security (TLS)**
   1. When a password reset or change operation occurs in the cloud, the plaintext password is encrypted with your public key.
   1. The encrypted password is placed into an HTTPS message that's sent over an encrypted channel by using Microsoft TLS/SSL certs to your service bus relay.
   1. After the message arrives in the service bus, your on-premises agent wakes up and authenticates to the service bus by using the strong password that was previously generated.
   1. The on-premises agent picks up the encrypted message and decrypts it by using the private key.
   1. The on-premises agent attempts to set the password through the AD DS SetPassword API. This step is what allows enforcement of your AD DS on-premises password policy (such as the complexity, age, history, and filters) in the cloud.
* **Message expiration policies**
   * If the message sits in service bus because your on-premises service is down, it times out and is removed after several minutes. The time-out and removal of the message increases security even further.

### Password writeback encryption details

After a user submits a password reset, the reset request goes through several encryption steps before it arrives in your on-premises environment. These encryption steps ensure maximum service reliability and security. They are described as follows:

1. **Password encryption with 2048-bit RSA Key**: After a user submits a password to be written back to on-premises, the submitted password itself is encrypted with a 2048-bit RSA key.
1. **Package-level encryption with 256-bit AES-GCM**: The entire package, the password plus the required metadata, is encrypted by using AES-GCM (with a key size of 256 bits). This encryption prevents anyone with direct access to the underlying Service Bus channel from viewing or tampering with the contents.
1. **All communication occurs over TLS/SSL**: All the communication with Service Bus happens in an SSL/TLS channel. This encryption secures the contents from unauthorized third parties.
1. **Automatic key rollover every six months**: All keys roll over every six months, or every time password writeback is disabled and then re-enabled on Microsoft Entra Connect, to ensure maximum service security and safety.

### Password writeback bandwidth usage

Password writeback is a low-bandwidth service that only sends requests back to the on-premises agent under the following circumstances:

* Two messages are sent when the feature is enabled or disabled through Microsoft Entra Connect.
* One message is sent once every five minutes as a service heartbeat for as long as the service is running.
* Two messages are sent each time a new password is submitted:
   * The first message is a request to perform the operation.
  * The second message contains the result of the operation, and is sent in the following circumstances:
      * Each time a new password is submitted during a user self-service password reset.
      * Each time a new password is submitted during a user password change operation.
    * Each time a new password is submitted during an admin-initiated user password reset (only from Entra admin portals).
        
#### Message size and bandwidth considerations

The size of each of the message described previously is typically under 1 KB. Even under extreme loads, the password writeback service itself is consuming a few kilobits per second of bandwidth. Because each message is sent in real time, only when required by a password update operation, and because the message size is so small, the bandwidth usage of the writeback capability is too small to have a measurable impact.

## Supported writeback operations

For AD-managed users synchronized to Microsoft Entra ID, passwords write back in the following situations. For Cloud Sync, see the [password operation support matrix](tutorial-enable-cloud-sync-sspr-writeback.md#password-operation-support-matrix).

* **Supported end-user operations**
   * Any end-user self-service voluntary change password operation.
   * Any end-user self-service force change password operation, for example, password expiration.
   * Any end-user self-service password reset that originates from the [password reset portal](https://passwordreset.microsoftonline.com).

* **Supported administrator operations**
   * Any administrator self-service voluntary change password operation.
   * Any administrator self-service force change password operation, for example, password expiration.
   * Any administrator self-service password reset that originates from the [password reset portal](https://passwordreset.microsoftonline.com).
   * Any administrator-initiated end-user password reset from the Microsoft Entra admin center.
   * Any administrator-initiated end-user password reset from the [Microsoft Graph API](/graph/api/authenticationmethod-resetpassword).

## Unsupported writeback operations

For AD-managed users synchronized to Microsoft Entra ID, passwords don't write back in any of the following situations:

* **Unsupported end-user operations**
   * Any end user resetting their own password by using PowerShell version 1, version 2, or the Microsoft Graph API.
* **Unsupported administrator operations**

   * Any administrator-initiated end-user password reset from PowerShell version 1, or version 2.
  * Any administrator-initiated end-user password reset from the [Microsoft 365 admin center](https://admin.microsoft.com).
   * Any administrator cannot use password reset tool to reset their own password for password writeback.

> [!NOTE]
> If a user has the option "Password never expires" set in Active Directory (AD), the force password change flag will not be set in Active Directory (AD), so the user will not be prompted to change the password during the next sign-in even if the option to force the user to change their password on next logon option is selected during an administrator-initiated end-user password reset.

## Next steps

To get started with SSPR writeback, complete the following tutorial:

> [!div class="nextstepaction"]
> [Tutorial: Enable self-service password reset (SSPR) writeback](./tutorial-enable-sspr-writeback.md)
