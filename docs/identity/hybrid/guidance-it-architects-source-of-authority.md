---
title: "Microsoft Entra cloud-first identity guidance"
description: Learn how IT architects can plan a phased transition of user and group source of authority to Microsoft Entra ID while maintaining application access.
ms.reviewer: dhanyahk
ms.date: 12/15/2026
ms.topic: concept-article
ms.subservice: hybrid-cloud-sync
ms.custom: msecd-doc-authoring-1033
ai-usage: ai-assisted
#customer intent: As an IT architect, I want guidance for transferring user and group source of authority to Microsoft Entra ID so that I can plan a phased cloud-first transition while maintaining application access.
---

# Microsoft Entra cloud-first identity guidance for IT architects

This guide helps IT architects plan a phased transfer of user and group source of authority (SOA) from on-premises Active Directory (AD) to Microsoft Entra ID while maintaining application access. Start by identifying how each application authenticates users and what it needs to authorize them. Moving identity management to the cloud doesn't, by itself, change how an application authenticates users.

<a name='conclusion'></a>

## Choose an access path

Use your application inventory to choose an access path before transferring SOA. Different applications in the same deployment can need different paths.

| Application dependency | Access path | What to plan for |
|---|---|---|
| **Modern or federated authentication** | Use Microsoft Entra ID as the identity provider for applications that support SAML or OpenID Connect. | Check for separate AD account, group, or attribute dependencies before removing AD objects. |
| **Kerberos resource that supports cloud-only identities** | Evaluate [Microsoft Entra Kerberos for cloud-only identities (preview)](#cloud-only-identities-with-microsoft-entra-kerberos-preview). | No AD user account or user provisioning to Active Directory (UPAD) is needed for this path. AD DS infrastructure, group and Kerberos key synchronization, resource permissions, and network connectivity are still required. |
| **Kerberos access that requires an AD user account** | Evaluate [Application Proxy with Kerberos constrained delegation or cloud Kerberos trust](#access-paths-that-require-an-ad-user-account). | Retain or provision the required AD account. Check the requirements for the selected path. |
| **Lightweight Directory Access Protocol (LDAP)** | [Keep the required directory objects available](#step-7-handling-ldap-based-applications-directory-bound-apps) in AD or evaluate Microsoft Entra Domain Services. | Directory reads alone don't require password writeback. For password-based binds against AD by cloud-managed users provisioned through UPAD, evaluate [password writeback with self-service password reset (SSPR)](cloud-sync/how-to-configure-password-writeback.md). |

<a name='business-and-security-benefits'></a>

## Business and security benefits

Migrating application authentication to Microsoft Entra ID can enable Conditional Access, multifactor authentication (MFA), and passwordless authentication where supported and configured.

### Enhance IT efficiency and user experience

A cloud-first approach can help enhance IT efficiency and user experience in your organization in the following ways:

- IT administrators can manage user identities, groups, and federated or provisioned application access policies through Microsoft Entra ID’s admin center and Microsoft Graph APIs.

- Microsoft Entra ID governance features such as Entitlement Management, Access Reviews, and Lifecycle Workflows streamline governance for apps relying on groups formerly managed in AD. This introduces automation, which helps compliance throughout the identity lifecycle.

- Users benefit from **single sign-on** across both cloud, and on-premises, applications using modern access controls such as risk-based conditional access policies. After migration, employees can use their Microsoft Entra ID credentials, such as phishing-resistant passwordless methods, to seamlessly access legacy intranet applications. This reduces the need to manage multiple AD passwords and mitigates credential sprawl.

<a name='roadmap-to-cloud-identity-hybrid-to-cloud-firstad-minimized-state'></a>

## Roadmap to cloud identity: hybrid to cloud-first and AD-minimized states

SOA transfer lets you move from a hybrid environment toward a [cloud-first](../../architecture/road-to-the-cloud-posture.md#state-3-cloud-first) or [AD-minimized](../../architecture/road-to-the-cloud-posture.md#state-4-active-directory-minimized) state in phases. Move identity management to Microsoft Entra ID where you can, and retain AD objects while applications still depend on them.

> [!NOTE]
> Always begin with an application inventory before initiating SOA transfer. This helps you maintain access for users tied to legacy AD apps.

## Scenarios you can unlock

### Minimize AD footprint for users and groups no longer needed in AD

After you transition to cloud services and modern applications, certain AD accounts and groups might become obsolete. Today these users and groups are still created in AD through traditional identity management solutions such as MIM. This is done because manually creating these objects in the cloud is an intensive manual effort. When you begin deciding for whom you want to transfer SOA, you can decide to remove AD out of the picture for these users and groups. This allows you to remove them from both AD and Microsoft Entra, or if they're only needed in Microsoft Entra, they can have their SOA transferred before being [removed from AD alone](how-to-active-directory-group-cleanup.md). This targeted transition allows organizations to automate the migration, and monitor its progress while minimizing operational disruption. For more information, see: [Minimizing AD Users and Govern user lifecycle with Microsoft Entra ID Governance](user-source-of-authority-overview.md#minimizing-ad-users-and-governing-user-lifecycle-with-microsoft-entra-id-governance).

<a name='shifting-lifecycle-management-to-the-cloud'></a>

### Shift lifecycle management to the cloud

You can use Microsoft Entra ID Governance to enable lifecycle and access governance of SOA transferred users and groups from the cloud. For Users, this means you're now provisioning the users directly into Microsoft Entra ID and can use Microsoft Entra's ID Governance capabilities to govern these users. For groups, you can modernize your groups and enable access governance of apps tied to them from the cloud. Some caveats apply here where groups that are Exchange constructs like Mail-Enabled Security Groups (MESGs) and Distribution Lists (DLs), require modernization before being managed in the cloud. Refer to [Group SOA guidance for more info](../../identity/hybrid/concept-source-of-authority-overview.md).


## Is SOA the right solution for you?

The following diagram helps you assess readiness to transfer user and group SOA. Its Kerberos branches show paths that retain AD user accounts. The diagram doesn't show the [cloud-only Kerberos option](#choose-an-access-path), which doesn't require UPAD for supported resources.


:::image type="content" source="media/guidance-it-architects-source-of-authority/source-of-authority-readiness-diagram.png" alt-text="Diagram that shows readiness decisions for transferring user and group source of authority to Microsoft Entra ID." lightbox="media/guidance-it-architects-source-of-authority/source-of-authority-readiness-diagram.png":::

Use these decisions to interpret the readiness diagram:

- If you don't use on-premises AD, there's no on-premises SOA to transfer.
- If you still use on-premises Exchange, plan Exchange migration before transferring users or mail-enabled groups. Security groups can move first; retain their AD representation when applications still need it.
- If an application relies on AD passwords, first assess whether it can move to SAML or OpenID Connect. Modernizing authentication can remove the AD dependency.
- If a password-based LDAP application can't be modernized, provision its cloud-managed users to AD and enable password writeback (SSPR enrollment isn't required).
- For supported Kerberos-based on-premises resources, evaluate [Microsoft Entra Kerberos for cloud-only identities (preview)](../authentication/configure-cloud-only-identities-on-premises-access-kerberos.md). This path doesn't require an AD user account or user provisioning to Active Directory (UPAD).
- If an application doesn't require an AD password, assess whether it can move to the cloud or use the cloud-only Kerberos path. Retain AD user accounts only when the selected access path or another application dependency requires them, and use passwordless authentication where supported.

### Considerations

**Users:** Distinguish moving user management to Microsoft Entra ID from removing the user's AD account. Users without AD application dependencies can move toward an AD-minimized state. Users who still need AD applications can retain their AD accounts while Microsoft Entra Cloud Sync provisions cloud-managed updates to AD. Identify each application's account, attribute, and authentication requirements before transferring user SOA.

**Groups:** For groups, we recommend you start with shifting security groups to the cloud. Once in the cloud, provision them back to AD from Microsoft Entra ID if needed. For Distribution Lists (DLs) and Mail-Enabled Security Groups (MESGs), our recommendation is to shift them once all your Exchange workloads is in the cloud, and you no longer need an On-premises Exchange server.

## Application-centric approach to modernize on-premises authentication

This section outlines a principal cloud migration strategy for AD-heavy environments called the application-centric approach. This approach enables on-premises applications to use Microsoft Entra ID for identity. It also covers prerequisites and options for applications that continue to depend on Kerberos, LDAP, or passwords in AD. For applications that require an AD password, provision cloud-managed users to AD and [configure password writeback with SSPR](cloud-sync/how-to-configure-password-writeback.md).

The application-centric approach tackles cloud migration from the perspective of your applications. In this approach, you try to modernize your app authentication by applying the following framework:

- **Inventory Applications:** List all on-premises apps that use AD for authentication (Kerberos/NTLM or LDAP).

- **Integration Goal:** Reconfigure each app to use Microsoft Entra ID for authentication, reducing reliance on on-premises AD.

- **Bridging Solutions:** Use Microsoft Entra Application Proxy, Microsoft Entra Domain Services, or other cloud services to connect legacy apps to Microsoft Entra ID without major rewrites.

<a name='recommended-sequence-for-application-centric-migration'></a>

### Plan for federated and legacy applications

Applications already using SAML or OpenID Connect through Active Directory Federation Services (AD FS) or a third-party identity provider might be easier to migrate directly to Microsoft Entra ID. Legacy applications, such as hardcoded NTLM-only apps, might need a different approach.

<a name='application-inventory-and-authentication-analysis'></a>

## Plan and implement application-centric migration

It’s critical to **discover and categorize all on-premises applications** before planning the migration. The goal is to determine for each app: *How does it currently authenticate users*, and *what is the best path to integrate or modernize that authentication with Microsoft Entra ID?*

:::image type="content" source="media/guidance-it-architects-source-of-authority/application-inventory.png" alt-text="Illustration of application inventory priorities, telemetry-based discovery, and collaboration with application owners." lightbox="media/guidance-it-architects-source-of-authority/application-inventory.png":::

A thorough application analysis forms the foundation for a successful migration to cloud-based identity management in AD-heavy environments. Assess each application's authentication requirements and choose a supported integration path before deployment. Steps 1–6 cover shared planning and identity preparation. Apply Steps 7–8 to LDAP applications and Step 9 to Kerberos applications; a deployment can need both paths. Use Step 10 to validate every applicable path.

<a name='step-1-cataloging-active-directoryintegrated-applications'></a>

### Step 1. Catalog Active Directory-integrated applications

Start your migration by identifying all applications that use AD for authentication or authorization. Understand their dependencies to plan a move to cloud identity management, noting which AD groups and user accounts connect with each application. This helps prioritize which users and groups transition first, particularly those linked to business-critical apps.

<a name='discover-active-directoryintegrated-applications'></a>

#### Discover Active Directory-integrated applications

Use tools like [Microsoft Entra Global Secure Access Application Discovery](../../global-secure-access/how-to-application-discovery.md) and AD Domain Controller logs to determine what apps employees are accessing, and how those apps interact with AD. Prioritize high-usage applications using dashboards that sort by user count and filter by individual user activity.

<a name='map-applications-to-ad-security-groups'></a>

#### Map applications to AD security groups

For every app found, identify the AD security groups that control its access. Collaborate with owners, or review configurations, to list these groups. Use scripts or AD queries when necessary to locate relevant groups, especially if group names or descriptions reference the app. For more information on identifying security groups, see: [Clean up unused Active Directory Domain Services groups in a single domain](how-to-active-directory-group-cleanup.md).

#### Identify users for each application

Determine users by extracting group memberships for each application's AD groups and analyzing actual usage data. Combine membership lists and usage logs to create a definitive list of users for each app. Use this information to guide cloud migration planning, ensuring access is maintained throughout the process.

### Step 2. Determine authentication method

For each application in your inventory, identify the authentication mechanism it uses. This step is essential for choosing the most appropriate migration, or integration, strategy. The main categories to consider include:

- **Integrated Windows Authentication (Kerberos/NTLM)** – Common in IIS/.NET applications using Windows Authentication, file servers, SharePoint, and similar platforms. These typically allow users to sign in with domain credentials, often without a separate prompt.

- **LDAP Authentication/Queries** – Applications can have [LDAP server settings pointing to AD](../../architecture/auth-ldap.md) and perform binds or lookups, custom-developed or third-party products prompting users for AD credentials.

- **Federation/Modern Authentication** – Some applications are already federated via [AD FS](/windows-server/identity/ad-fs/ad-fs-overview), or support modern protocols such as SAML or OAuth. These can generally be reconfigured to use Microsoft Entra ID with minimal effort.

- **Other Legacy Methods** – Includes cases where apps use RADIUS against AD or local accounts. Though not the primary focus, these should be documented for completeness. For more information, see: [RADIUS authentication with Microsoft Entra ID](../../architecture/auth-radius.md).

### Step 3. Assess modernization feasibility

Evaluate each application's ability to adopt modern authentication protocols (SAML/OIDC) natively. If a vendor update is available, or if the app was developed in-house and can be re-coded, transitioning to Microsoft Entra ID as the identity provider is typically the best long-term solution. This approach removes AD dependency and unlocks the full benefits of cloud identity management. However, for older applications that can't be easily updated, plan for a "*bridge*" solution to integrate them with Microsoft Entra ID, even if indirect integration is required.

Some older applications might have hard-coded assumptions about AD such as expecting to find a user in a specific OU, or writing attributes to AD. Those apps are **out of scope** for this kind of identity migration. These applications aren't easily supported by Microsoft Entra ID or Microsoft Entra Domain Services unless you keep write permissions there, which is possible, but then you have divergent data. Make sure to identify if any app does LDAP writes or depends on obscure AD features such as dynamic auxiliary classes. Those might have to remain on AD until they’re retired. The focus should be on apps that *read/authenticate* via AD as those can be moved to cloud auth as described.


### Step 4. Categorize applications and plan integration approach

After you determine authentication methods and modernization feasibility, group applications into distinct categories to guide your integration plan:

- **Minimize number of Apps that you need to manage:** For apps that are in plans to be sunset with a target date, these can be considered out of scope and any management of users/groups tied to these apps can be shifted to the cloud. For apps that are redundant, consolidate the app and determine if it can be modernized or not.

- **Apps already using or capable of modern auth:** These can be migrated directly to Microsoft Entra ID as the identity provider, such as updating AD FS applications to point to Microsoft Entra ID or moving files to Azure file shares. While not the central focus, addressing these reduces overall legacy dependency. Any management of users/groups tied to these apps is in scope to be transferred to the cloud.

- **Kerberos apps (not easily modernized):** Evaluate Microsoft Entra Kerberos for cloud-only identities (preview) before planning UPAD. Supported resources can accept Kerberos service tickets without an AD user account. For access paths that still require an AD user account, evaluate Application Proxy with Kerberos constrained delegation (KCD) or cloud Kerberos trust. Assess NTLM-only dependencies separately; the cloud-only Kerberos path doesn't replace them.

- **LDAP-binding apps:** If the application must remain connected to on-premises AD, provision cloud-managed users and groups back to AD. Alternatively, use Microsoft Entra Domain Services so the application can bind to a cloud-managed domain.

- **Other Special Cases:** For applications that can't be altered or proxied, such as older client-server apps limited to AD joined machines, consider hosting them on VDI solutions like Azure Virtual Desktop, Windows 365 Cloud PC, or others. This maintains a managed environment for these apps while enabling cloud migration elsewhere. This should be a last resort due to added complexity and cost.

- **Disconnected apps:** For apps that have business requirements of working without internet connections or work in a disconnected environment, you need to stay on-premises. Users using these apps aren't eligible to transfer SOA.

<a name='step-5-mapping-and-planning'></a>

### Step 5. Map applications and plan migration

By concluding the analysis phase, you should have a clear mapping of which applications fall into the "*Kerberos category*," "*LDAP category*," or other buckets, along with the specific integration mechanism each will require. This planning step is vital as each application has unique characteristics that must be carefully considered before selecting a migration strategy. Microsoft Entra ID fortunately offers solutions for most AD-based authentication patterns, and even legacy applications that can't be modified can benefit from secure hybrid access and modern governance.

### Step 6. Migrate groups to the cloud

In an app-centric approach, it's best to migrate security groups and app access controls to the cloud first. This enables centralized access management, and ensures group memberships remain intact before moving users. Microsoft recommends transferring group's SOA ahead of users to maintain membership integrity and allow testing. You can also adjust the sequence for each app, such as piloting an application with its groups, and test users end-to-end. When shifting to the cloud, we have outlined specific guidance on how you can map them to cloud groups as outlined in [Guidance for using Group Source of Authority (SOA) in Microsoft Entra ID](../../identity/hybrid/concept-group-source-of-authority-guidance.md) or watch the following video:

> [!VIDEO https://www.youtube.com/embed/VpRDtulXcUw]


> [!TIP]
> Migrate security groups to the cloud first. This allows you to test app access controls before moving users.

If an application still depends on AD users or group memberships, Microsoft Entra Cloud Sync can provision cloud-managed users and groups back to AD. For an overview of this coexistence model, see [Provision Microsoft Entra ID users and groups to Active Directory](cloud-sync/overview-provision-entra-id-to-active-directory.md). To govern access to Kerberos or LDAP applications through cloud-managed groups, see [Govern on-premises application access with cloud-managed groups](cloud-sync/govern-on-premises-groups.md).

#### Prepare users and provision required AD accounts

Before transferring users, finish planning the applicable LDAP or Kerberos authentication path and review the [user SOA preparation requirements](prepare-user-source-of-authority-environment.md). For existing AD-managed users, follow [Configure user SOA](how-to-user-source-of-authority-configure.md) to transfer management to Microsoft Entra ID.

If applications still require AD accounts, complete the [provisioning prerequisites](cloud-sync/how-to-prerequisites-provision-entra-to-active-directory.md), [configure provisioning to AD](cloud-sync/how-to-configure-entra-to-active-directory.md), and [test and enable provisioning](cloud-sync/how-to-test-and-enable-provisioning-entra-to-active-directory.md). Confirm that users match their existing AD accounts or receive new accounts as expected. Cloud-native users don't need an SOA transfer. Validate the selected authentication path with pilot accounts before expanding the migration.

<a name='step-7-handling-ldap-based-applications-directory-bound-apps'></a>

### Step 7. Plan for LDAP-based applications

**LDAP-bound applications** or services directly query Active Directory Domain Services (AD DS) via LDAP, most often for authentication using a simple bind with username and password, or for directory reads. Common examples include older enterprise applications, network appliances, or custom-developed apps that rely on LDAP binds to validate credentials. These applications typically require an LDAP server, and can't easily transition to modern authentication protocols. For more information, see: [LDAP authentication with Microsoft Entra ID](../../architecture/auth-ldap.md).

#### Keep applications connected to on-premises AD

Applications can remain connected to on-premises AD while user and group lifecycle management moves to Microsoft Entra ID. Plan to provision the cloud-managed users and groups that the application requires back to AD. Determine whether the application binds with the user's password or only queries the directory. For password-based binds, review the [UPAD password writeback guidance](cloud-sync/how-to-configure-password-writeback.md) and complete Step 8.

> [!IMPORTANT]
> LDAP directory queries alone don't require user password writeback. Choose the authentication path before you enable password writeback.

#### Another option: Microsoft Entra Domain Services

Another option for supporting LDAP-bound apps in the cloud is Microsoft Entra Domain Services. Hosted on Azure, Microsoft Entra Domain Services provides LDAP, Kerberos, and NTLM endpoints, syncing user accounts, and credentials from your Microsoft Entra ID tenant. This allows legacy applications to use cloud-hosted AD for authentication without switching
to modern protocols. The managed domain mainly supports read and authentication for LDAP clients. For more information, see: [What is Microsoft Entra Domain Services?](../../identity/domain-services/overview.md)

### Step 8. Enable password writeback for password-based LDAP apps (optional)

Complete this step when an application must continue to authenticate users against on-premises AD with a password. LDAP directory queries alone don't require user password writeback.

Review the [password writeback guidance for user provisioning to Active Directory (UPAD)](cloud-sync/how-to-configure-password-writeback.md) before deployment. Microsoft Entra ID remains the source of authority, while Cloud Sync provisions the users' accounts to AD and password writeback updates their AD passwords.

For applications that require password-based binds, complete these tasks in order:

1. Confirm that the application uses protected LDAP connections, such as LDAP over TLS (LDAPS).
1. Complete the [UPAD password writeback prerequisites](cloud-sync/how-to-configure-password-writeback.md#prerequisites) and confirm that the required AD accounts are provisioned.
1. Follow the [common password writeback enablement procedure](../authentication/tutorial-enable-cloud-sync-sspr-writeback.md#enable-password-writeback-in-sspr).
1. [Validate password writeback](cloud-sync/how-to-configure-password-writeback.md#validate-password-writeback) with a supported password reset or change and application sign-in. Verify group-based authorization as well as authentication.

Password writeback doesn't itself enforce Microsoft Entra MFA or Conditional Access on direct LDAP binds. Plan access controls for the actual application access path. Use passwordless authentication instead where the application supports it.

<a name='step-8-handling-kerberos-based-applications-windows-integrated-auth'></a>

### Step 9. Plan for Kerberos-based applications

**Kerberos-based apps** include internal web applications using Windows Authentication, file servers (SMB), and other services that accept Kerberos tickets. Choose an access path based on whether the resource supports cloud-only identities or still requires an AD user account.

#### Cloud-only identities with Microsoft Entra Kerberos (preview)

For supported on-premises Kerberos-based resources, cloud-only users can use Microsoft Entra Kerberos without a corresponding AD user account. **UPAD isn't needed for this access path.** Follow [Configure on-premises resource access for cloud-only identities with Microsoft Entra Kerberos (preview)](../authentication/configure-cloud-only-identities-on-premises-access-kerberos.md).

Confirm that your tenant, Windows client, and target resource meet the preview prerequisites, and validate the configuration in a test environment before production use. The resource must support Kerberos authentication and authorization with the security identifiers (SIDs) in the ticket. This option doesn't support applications that require a password or a separate AD user account. If the same user needs another application with those dependencies, assess UPAD and password writeback for that application separately.

Although users don't need AD accounts, this configuration still uses an AD DS domain, an AD DS joined resource server, and Microsoft Entra Cloud Sync for group and Kerberos key synchronization. Configure resource permissions and network connectivity as described in the linked guide; authentication alone doesn't grant access.

#### Access paths that require an AD user account

For applications that retain an AD user account dependency, evaluate the following options:

- **Microsoft Entra Application Proxy or Private Access with Kerberos Constrained Delegation (KCD):** This cloud service enables the publication of an on-premises web application through Microsoft Entra ID. Users authenticate to Microsoft Entra ID, such as using OAuth/OpenID Connect, and the Application Proxy connector operating on-premises obtains a Kerberos ticket to the backend application on the user’s behalf using KCD. Microsoft Entra ID serves as the authentication gateway, translating authentication to Kerberos for the application. This solution supports web-based applications (HTTP/HTTPS) and can provide single sign-on (SSO) for cloud-managed users *provided those users have an account in AD*. For more information, see: [Microsoft Entra Application Proxy](../../identity/app-proxy/overview-what-is-app-proxy.md) and [Microsoft Entra Private Access](../../global-secure-access/concept-private-access.md)

- **Passwordless with Cloud Kerberos Trust:** This method lets Microsoft Entra ID
issue Kerberos tickets for on-premises AD resources when users sign in with Microsoft Entra ID credentials using passwordless authentication such as Windows Hello for Business and FIDO2. It requires configuring the AD domain to trust Microsoft Entra ID’s cloud Kerberos service and ensuring users’ AD objects have the necessary keys. The process is fully passwordless, making it ideal for cloud users to access on-premises resources. For more information, see: [Cloud Kerberos Trust](/windows/security/identity-protection/hello-for-business/deploy/hybrid-cloud-kerberos-trust).

<a name='key-considerations-before-migrating-kerberos-workloads'></a>

#### Key considerations before migrating Kerberos workloads

The following are key considerations for Kerberos applications before shifting  user and group workloads associated with these apps:

- **User lifecycle management:** Microsoft Entra Kerberos for cloud-only identities doesn't require an AD user account or UPAD for supported resources. For other access paths, retain the AD account and identity mapping required by the selected solution. Transferring user SOA alone doesn't remove these dependencies.

- **Authentication and attributes:** Provision cloud-managed users back to AD when Kerberos applications require an AD account or attributes. Use passwordless authentication where supported. For applications that require an AD password, [configure password writeback with SSPR](cloud-sync/how-to-configure-password-writeback.md).

- **Device requirements:** The cloud-only Microsoft Entra Kerberos preview requires a supported Microsoft Entra joined Windows client. For cloud Kerberos trust or connector-based access, follow the device and sign-in requirements of that solution rather than assuming the paths are interchangeable.

    > [!NOTE]
    > Device migration is outside the current scope for transferring SOA.

- **Conditional Access for on-premises apps:** Verify the policies supported by the application's access path through Application Proxy or Microsoft Entra Private Access. Configure and test those policies at the relevant enforcement point. Provisioning, password writeback, or cloud Kerberos trust alone doesn't establish Conditional Access enforcement for every direct on-premises request.


<a name='step-9-verify-and-optimize'></a>

### Step 10. Verify and optimize


Test each integrated application thoroughly. Ensure that existing AD-sourced users can access the application via the new method. Verify that group memberships from Microsoft Entra ID are honored via group provisioning to AD. Monitor performance and sign in logs. Optimize any settings for production use.

Ensure that all users whose source of authority was transferred are able to still access the application. Ensure that group memberships that were present in AD is also present in Microsoft Entra ID. Verify using [Group logs](how-to-source-of-authority-auditing-monitoring.md) and [User logs](user-source-of-authority-audit-monitor.md) that source of authority was successfully transferred.

For applications that retain an AD dependency, validate user and group provisioning by following the [tutorial for governing access to an on-premises app](cloud-sync/tutorial-users-groups-provisioning-walkthrough.md). If you need to prevent on-premises changes to provisioned objects, configure [AD user and group enforcement](cloud-sync/how-to-active-directory-object-enforcement.md).



<a name='soa-transfer-checklist-for-it-architects'></a>

## SOA transfer checklist for IT architects

<a name='understand-strategic-benefits'></a>

### Understand strategic benefits

- Reduce security risks by minimizing on-premises AD dependency.

- Enable modern identity features (Conditional Access, passwordless,
  Zero Trust).

- Streamline identity management and governance in Microsoft Entra ID.

<a name='assess-readiness'></a>

### Assess readiness

- Inventory all users, groups, and applications.

- Identify users/groups no longer tied to AD-dependent apps.

- Map authentication dependencies for each application (Kerberos, LDAP, SAML/OIDC).

<a name='plan-group-migration'></a>

### Plan group migration

- [Shift security groups to the cloud](concept-source-of-authority-overview.md); provision back to AD from Microsoft Entra ID if needed.

- Shift DLs and MESGs only after Exchange workloads are fully cloud-based.

<a name='modernize-application-authentication'></a>

### Modernize application authentication

- For supported Kerberos-based resources, evaluate [Microsoft Entra Kerberos for cloud-only identities (preview)](../authentication/configure-cloud-only-identities-on-premises-access-kerberos.md); UPAD isn't needed for this path.

- For Kerberos apps that require AD user accounts, evaluate [cloud Kerberos trust](/windows/security/identity-protection/hello-for-business/deploy/hybrid-cloud-kerberos-trust) or Application Proxy with KCD.

- For LDAP apps:  
  [LDAP Overview](/entra/architecture/auth-ldap)

- For apps that must remain connected to AD:
  [Provision Microsoft Entra ID users and groups to Active Directory](cloud-sync/overview-provision-entra-id-to-active-directory.md)

- For modern/federated apps:  
  Reconfigure to authenticate directly against Microsoft Entra ID (SAML/OIDC).

### Enable passwordless authentication

- Deploy [Hello For Business](/windows/security/identity-protection/hello-for-business)

- Integrate with [cloud kerberos trust](/windows/security/identity-protection/hello-for-business/deploy/hybrid-cloud-kerberos-trust) for seamless ticket-based authentication.

### Enable password writeback where required

- For password-based LDAP apps connected to on-premises AD, review the [UPAD password writeback prerequisites](cloud-sync/how-to-configure-password-writeback.md#prerequisites).
- Follow the [common password writeback procedure](../authentication/tutorial-enable-cloud-sync-sspr-writeback.md#enable-password-writeback-in-sspr) for cloud-managed users provisioned to AD.
- Verify a supported password reset or change followed by application sign-in; provisioning alone doesn't validate password writeback.

<a name='implement-entra-id-governance'></a>

### Implement Microsoft Entra ID Governance

- [Lifecycle Workflows in Microsoft Entra ID](/entra/id-governance/what-are-lifecycle-workflows)
- [Entitlement Management Overview](/entra/id-governance/entitlement-management-overview)
- [Access Reviews Overview](/entra/id-governance/access-reviews-overview)
- [Privileged Identity Management for Resource Roles](/entra/id-governance/privileged-identity-management/pim-configure)

<a name='address-key-limitations'></a>

### Address key limitations

- Complete the [password writeback prerequisites](cloud-sync/how-to-configure-password-writeback.md#prerequisites) and validate application sign-in before expanding the migration.

- Legacy apps with hardcoded AD dependencies might require custom proxies or remain on-premises.

<a name='monitor--iterate'></a>

### Monitor and iterate

- Track migration progress: users/groups converted, apps modernized.

- Continuously review security posture and compliance.

> [!TIP]
> Always start with an app-centric analysis to avoid breaking access for users tied to legacy AD apps. Use phased migration to avoid a “*big bang*” cutover.

## Related content

- [Provision Microsoft Entra ID users and groups to Active Directory](cloud-sync/overview-provision-entra-id-to-active-directory.md)
- [Tutorial: Govern access to an on-premises app from Microsoft Entra ID (preview)](cloud-sync/tutorial-users-groups-provisioning-walkthrough.md)
- [Configure AD user and group enforcement (preview)](cloud-sync/how-to-active-directory-object-enforcement.md)