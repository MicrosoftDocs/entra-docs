---
title: Resilient access with Global Secure Access
description: Understand Global Secure Access resilience and plan emergency access to authentication, cloud services, and private applications during disruptions.
ms.topic: concept-article
ms.date: 12/02/2026
ms.custom: msecd-doc-authoring-1026
ai-usage: ai-generated
# Customer intent: As a network administrator, I want to understand resilience and recovery dependencies so that users can access business-critical applications during a Global Secure Access disruption.
---

# Resilient access with Global Secure Access overview

Resilient access combines the native failover capabilities of Global Secure Access with recovery options for business-critical applications. As a network administrator, you can use these concepts to plan for disruptions that affect authentication, network connectivity, or policy delivery.

Global Secure Access is designed to withstand failures of a datacenter, infrastructure within a datacenter, and software hosted on that infrastructure. Your network topology and security configuration also affect resilience. A recovery plan accounts for these dependencies and provides access options when automatic failover isn't sufficient.

## Native resilience and deployment choices

Global Secure Access runs across Microsoft datacenters called points of presence (PoPs). Each PoP runs multiple service instances with automatic failover between them. The Global Secure Access client dynamically detects the nearest available PoP and uses it as the primary tunnel destination. If it can't connect to the primary PoP, it tries the secondary PoP. If neither is available, the client defaults to sending traffic directly through the device's available network interface.

Deployment choices can interfere with these capabilities. For example:

- Custom DNS or hosts-file entries can redirect client tunnel endpoints to specific IP addresses.
- Egress routers, firewalls, or endpoint firewall software can block tunnel endpoint FQDNs or IP addresses.
- Routing and security controls can deny direct access to business-critical applications and require all access to use Global Secure Access.

Don't suppress automatic resilience capabilities. Preserve direct connectivity to mission-critical internet and cloud applications, including Microsoft Entra ID and Microsoft 365. If your security requirements prevent direct access during normal operations, prepare an approved emergency configuration that can restore access.

Remote networks have separate resilience configuration requirements. For redundant tunnels and failover guidance, see [Improve remote network resilience](remote-network-resilience.md).

## Resilience architecture

The architecture includes native failover and alternate access paths for users on private and public networks. The diagram shows these complementary options.

:::image type="complex" source="media/concept-resilient-access/resilient-access-architecture.png" alt-text="Diagram of native Global Secure Access failover and emergency access paths for office and remote users." lightbox="media/concept-resilient-access/resilient-access-architecture.png":::
The diagram has three areas. The private network contains office users and private applications. Global Secure Access provides primary and backup service paths. The internet contains remote users and cloud applications. Callout 1 shows automatic failover for office and remote users. Callout 2 shows direct access from office users to private applications. Callout 3 shows direct access from office users to internet applications. Callout 4 shows direct access from remote users to internet applications. Callout 5 shows an emergency access VPN from remote users to the private network. The alternate paths remain available during emergency access.
:::image-end:::

The callouts represent these planning considerations:

- **Native failover (1):** Client and edge infrastructure resilience capabilities are built in and configured by default.
- **Private-network access (2):** Devices on your private network need direct connectivity to mission-critical private applications.
- **Office-to-cloud access (3):** Devices on your private network need a direct path to mission-critical internet and cloud applications.
- **Remote-to-cloud access (4):** Users on public networks need direct access to mission-critical internet and cloud applications, such as Microsoft 365, without the client running.
- **Remote-to-private access (5):** Business-critical access from public networks to private applications needs an alternative connectivity plan if it can't tolerate unexpected downtime.

## Microsoft 365 forwarding tradeoffs

Microsoft 365 forwarding is a deployment choice with recovery implications. Unless your deployment has a specific requirement for it, leave Microsoft 365 traffic acquisition disabled and use direct network connectivity.

The [Microsoft 365 network connectivity principles](/microsoft-365/enterprise/microsoft-365-network-connectivity-principles) inform this decision. For an existing deployment, account for policies and controls that depend on forwarding before changing the configuration.

When forwarding isn't required, a direct route for normal Microsoft 365 access avoids the need to change forwarding settings during recovery. Routing and firewalls still need to permit direct Microsoft 365 connectivity.

When forwarding is required, the [Microsoft traffic profile settings](how-to-manage-microsoft-profile.md#microsoft-traffic-policies) determine its scope. A recovery plan includes a tested direct route and a way to stop acquiring affected traffic.

This choice applies only to Microsoft 365 forwarding. It doesn't disable the Microsoft Entra channel. Emergency administrative access and local client recovery remain necessary regardless of your Microsoft 365 forwarding choice.

## Recovery plan dependencies

A recovery plan covers more than service failover. Force-tunneling, complex routing, internal firewalls, and endpoint firewall configurations can prevent direct access even after the client is disabled.

The plan needs the following information and resources:

- An inventory of the deployment's traffic forwarding profiles and remote networks.
- A list of business-critical applications and services. Include Microsoft Entra ID for authentication, Microsoft 365, internet-accessible software as a service (SaaS) applications, and private applications.
- A network routing diagram showing paths between user devices and internet egress points.
- Emergency contacts for administrators responsible for Global Secure Access, Conditional Access, endpoint configuration, and network routing.
- Designated secure recovery devices with a network path that doesn't depend on Global Secure Access.
- A controlled test scope, such as a pilot group or test site.

Routine traffic profile changes require at least the [Global Secure Access Administrator role](~/identity/role-based-access-control/permissions-reference.md#global-secure-access-administrator). Conditional Access policy changes require at least the [Conditional Access Administrator role](~/identity/role-based-access-control/permissions-reference.md#conditional-access-administrator).

### Traffic channels and controls

Traffic channels have different controls. The Microsoft Entra profile is enabled by default and isn't administrator-configurable. The other forwarding profiles require an explicit administrator action to enable, so your deployment might not use all of them.

| Channel | Traffic and administrator controls |
|---|---|
| **Microsoft Entra** | Carries Microsoft Entra traffic. Its traffic forwarding profile is hidden, enabled by default, and can't be enabled or disabled by an administrator. |
| **Microsoft traffic (Microsoft 365)** | Carries Microsoft 365 traffic configured for forwarding. Administrators control the entire Microsoft profile, service-area policy groups such as Exchange Online, SharePoint Online, and Microsoft Teams, or individual traffic forwarding rules. See [Microsoft traffic policies](how-to-manage-microsoft-profile.md#microsoft-traffic-policies). |
| **Internet Access** | Carries internet traffic according to configured acquisition rules. Excludes Microsoft 365 and Microsoft Entra traffic by default. See [Internet Access forwarding profile](how-to-manage-internet-access-profile.md). |
| **Private Access** | Carries private network traffic according to configured Private Access applications. See [Private Access forwarding profile](how-to-create-traffic-forwarding-profile.md). |

### Failure scenarios

The dependency map covers four scenarios:

- **Microsoft Entra channel unavailable:** Users can lose authentication access, including access to the Microsoft Entra admin center. Changing or bypassing the Microsoft 365 or Internet Access profile doesn't disable the Microsoft Entra channel. Recovery depends on independent [emergency administrative access](#emergency-administrative-access) and an authorized way to [disable affected clients locally](#local-client-recovery).
- **Direct internet and Microsoft 365 access blocked:** Disabling the client doesn't restore connectivity when routing or firewalls prevent direct access. Recovery devices and user devices need [independent routes and permitted endpoints](#independent-access-to-authentication-and-internet-applications).
- **Cloud policy delivery unavailable:** Devices that can't reach Microsoft Intune can't check in for a policy to disable Global Secure Access. Loss of Microsoft Entra authentication can also block cloud management services. Recovery can't depend solely on a new Intune policy or traffic profile update reaching affected devices.
- **Private Access connectivity unavailable:** Users lose access to private applications published through Global Secure Access. On-premises users need direct network routes. Business-critical access from public networks needs an alternative, such as backup VPN connectivity.

## Emergency administrative access

The foundation for administrative recovery is [Manage emergency access accounts in Microsoft Entra ID](~/identity/role-based-access-control/security-emergency-access.md). Apply that guidance in full, including its account, authentication, monitoring, and validation requirements.

> [!IMPORTANT]
> Prepare both the emergency account and the recovery device before a disruption. An emergency account doesn't bypass traffic forwarding. Its use must not depend on signing in through the affected path to disable a client, change a profile, or retrieve a device-management policy.

An emergency administrative access plan includes:

- At least two cloud-only emergency access accounts in the `*.onmicrosoft.com` domain, with phishing-resistant authentication and permanent active Global Administrator assignments rather than eligible assignments.
- Exclusions from Conditional Access policies that block or restrict sign-in, according to the [emergency access Conditional Access guidance](~/identity/role-based-access-control/security-emergency-access.md#conditional-access-considerations). A compliant-network requirement must not block emergency access when Global Secure Access is unavailable.
- Securely stored credentials accessible to authorized responders, monitoring and alerts for account use, and use limited to testing and emergencies.
- Secure recovery workstations with tested, independent paths to Microsoft Entra ID and the Microsoft Entra admin center. Both client traffic acquisition and network routing matter. A device without the client can still be behind a remote network that forwards traffic through Global Secure Access.
- Validation of a new emergency-account sign-in to the [Microsoft Entra admin center](https://entra.microsoft.com) from each recovery device. Include access to the traffic forwarding and Conditional Access settings needed for recovery.

## Local client recovery

Local recovery addresses devices that can't authenticate, retrieve forwarding policy, or check in with Microsoft Intune. The recovery action needs to be authorized and tested for each client platform and configuration. The Windows behavior described here doesn't establish recovery behavior for other platforms.

For Windows devices, the **Disable** action in [Windows client actions](how-to-install-windows-client.md#client-actions) is a recovery option. Confirm that an authorized responder can use it with your deployed client restrictions.

If **Disable** is hidden or requires local administrator credentials, the plan needs a tested local recovery procedure. Responders need access to instructions, tools, and required credentials without Microsoft Entra sign-in or Intune policy delivery. Keep credentials protected and limit their use to authorized responders.

Testing needs to cover a device that can't retrieve new cloud policy. After local client recovery, direct connectivity and a new Microsoft Entra sign-in demonstrate whether the alternate path works. If direct access remains blocked, routing and firewall requirements still need to be resolved.

Disabling the entire client affects all traffic it acquires, not just Microsoft 365. After the Windows **Disable** action, the client remains disabled until it's explicitly enabled, the Global Secure Access Client Manager Windows service restarts, or the device restarts. Account for this behavior, its security impact, and the restoration procedure in your runbook.

## Independent access to authentication and internet applications

Independent internet routes support both authentication and productivity. Users still need Microsoft Entra ID for new sign-ins when Microsoft 365 traffic uses a direct route.

An access-path inventory covers Microsoft Entra ID, Microsoft 365, and other essential internet destinations. Include client-based forwarding, remote network forwarding, and deployments that use both. Identify independent egress for each recovery device and user location.

If your network deliberately blocks direct access, prepare emergency routing and firewall rules. Include Microsoft Entra ID, the required [Microsoft 365 endpoints](/microsoft-365/enterprise/urls-and-ip-address-ranges), and other critical resources. Recovery devices also need access to the Microsoft Entra admin center. This preparation lets you retain your normal security posture while providing an emergency option.

The plan can include these recovery mechanisms:

| Scope | Recovery mechanism | Validation considerations |
|---|---|---|
| **Microsoft 365 forwarding** | Bypass affected traffic for the entire Microsoft profile, a service-area policy group, or individual rules by using [Microsoft traffic profile settings](how-to-manage-microsoft-profile.md#microsoft-traffic-policies). | Responders can reach the admin center, and affected devices can receive the change. Bypassed Microsoft profile traffic isn't acquired by the Internet Access profile; it uses the existing network route. This option doesn't disable the Microsoft Entra channel. |
| **Remote network** | An independent direct internet default route and a tested failover procedure on your network equipment. Follow [Remote network resilience](remote-network-resilience.md#set-up-cpe-according-to-your-desired-security-posture), including health-probe guidance. | Required authentication and productivity traffic can leave the site without a Global Secure Access tunnel. Another Global Secure Access tunnel doesn't replace independent egress during a service-wide disruption. |

Test independent routes with the client disabled through the authorized local recovery procedure. Instructions for activating each mechanism and restoring its previous state need to remain accessible without Global Secure Access. Don't depend solely on new device-management policy delivered over an affected path.

Bypassed traffic isn't processed by Global Secure Access. Record the security impact of each option and confirm that the alternate path meets your approved recovery security requirements.

## Alternate access to private applications

Private application connectivity through Global Secure Access typically supports users outside company-managed private networks. If business-critical access can't tolerate unexpected interruptions, consider a backup solution, such as VPN connectivity, deployed and available for a limited set of remote users.

For devices physically connected to your private network, [Intelligent Local Access](enable-intelligent-local-access.md) provides a mechanism to bypass Global Secure Access routing. Don't rely on it as an independent recovery path during a Global Secure Access outage, because local-access bypass can still require successful token validation by the Global Secure Access service.

## Conditional Access dependencies

A working internet route doesn't guarantee application access. A policy that requires a Global Secure Access compliant network blocks users who bypass Global Secure Access.

> [!CAUTION]
> Don't disable Global Secure Access signaling while leaving policies that require a compliant network enforced. This combination can block users. See the [compliant network guidance](how-to-compliant-network.md#enable-global-secure-access-signaling-for-conditional-access) before changing that setting.

The recovery plan needs an inventory of policies that require Global Secure Access for affected users and applications. Include [compliant network enforcement](how-to-compliant-network.md) and location-based policies that affect alternate egress.

For each approved temporary policy change, record policy identifiers, original settings, recovery scope, and conditions for restoring enforcement. Keep unrelated protections in place. Responders need emergency access devices with direct internet connectivity to make the changes.

Validate routing and policy changes together. A new sign-in and use of required Microsoft 365 services over the alternate route provide stronger validation than an existing session alone.

The [break-glass PowerShell sample](scripts/powershell-break-glass.md) can change compliant-network policies to report-only and disable configurable traffic forwarding profiles. It can't disable the hidden Microsoft Entra profile or locally disable an affected client. Review its scope, permissions, prerequisites, and policy changes, and test it on a recovery device before a disruption. It doesn't replace independent egress or local recovery.

## Recovery validation and restoration

Recovery validation covers the complete path rather than individual account or routing settings. Include representative production users and devices, each deployment type, and each user location in scope.

Include recovery testing in emergency access validation at least every 90 days. Repeat affected tests after routing, client, or access policy changes. Controlled exercises cover all four scenarios in the dependency map. These scenarios are unavailable Microsoft Entra forwarding, blocked direct access, unavailable cloud policy delivery, and unavailable private application connectivity.

The validation scope includes:

- A new Microsoft Entra admin center sign-in from a designated recovery device with an emergency account, including access to required recovery settings.
- Authorized local client recovery without a new Intune policy, activation of independent routes, and planned Conditional Access changes for the test scope.
- New Microsoft Entra sign-ins, required Microsoft 365 tasks, and critical internet application access from representative user devices.
- Verification of independent egress at sites that normally use remote network forwarding, and resumed Intune check-in where applicable.
- Access to critical private applications through direct routes or the prepared alternative.
- Restoration of original routing, client, traffic profile, and Conditional Access settings, followed by verification of application access and normal Global Secure Access processing.

Record results, recovery time, and gaps. Update the runbook and retest failed steps before treating the plan as ready.

During an incident, use the tested runbook to restore access. After service recovery, use its restoration guidance to return to normal protection.

## Related content

- [Manage emergency access accounts in Microsoft Entra ID](~/identity/role-based-access-control/security-emergency-access.md).
- [Enable and manage the Microsoft traffic forwarding profile](how-to-manage-microsoft-profile.md).
- [Improve remote network resilience](remote-network-resilience.md).
