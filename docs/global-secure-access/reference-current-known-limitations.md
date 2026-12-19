---
title: Known Limitations for Global Secure Access
ms.reviewer: teresayao
description: Discover the known limitations of Global Secure Access, including platform-specific issues and mitigations, to ensure seamless deployment and management.
ms.topic: reference
ms.date: 12/08/2026
ms.custom: agent-id-ignite, msecd-doc-authoring-1032
ai-usage: ai-assisted
#customer intent: As an administrator, I want to review Global Secure Access limitations so that I can plan deployments and mitigate known issues.
---

# Known limitations for Global Secure Access

Global Secure Access is the unifying term used for both Microsoft Entra Internet Access and Microsoft Entra Private Access. 

This article details the known issues and limitations you might encounter when using Global Secure Access.

## Global Secure Access client limitations
The Global Secure Access client is available on multiple platforms. Select each tab for details about the known limitations for each platform.

### [Windows client](#tab/windows-client)
Known limitations for the Global Secure Access client for Windows include:

#### Secure Domain Name System (DNS)
The Global Secure Access client doesn't currently support secure DNS in its different versions, such as DNS over HTTPS (DoH), DNS over TLS (DoT), or DNS Security Extensions (DNSSEC). To configure the client so it can acquire network traffic, you must disable secure DNS. To disable DNS in the browser, see [Secure DNS disabled in browsers](troubleshoot-global-secure-access-client-diagnostics-health-check.md#secure-dns-disabled-in-browsers-microsoft-edge-chrome-firefox). 

#### DNS over TCP
DNS uses port 53 UDP for name resolution. Some browsers have their own DNS client that also supports port 53 TCP. The Global Secure Access client doesn't currently support DNS port 53 TCP. As a mitigation, disable the browser's DNS client by setting the following registry values:
- Microsoft Edge   
``[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Edge]   
"BuiltInDnsClientEnabled"=dword:00000000``
- Chrome   
``[HKEY_CURRENT_USER\Software\Policies\Google\Chrome]   
"BuiltInDnsClientEnabled"=dword:00000000``   
Also, add browsing `chrome://flags` and disable `Async DNS resolver`.

#### Name Resolution Policy Table rules in Group Policy not supported
The Global Secure Access client for Windows doesn't support Name Resolution Policy Table (NRPT) rules in Group Policy. To support private DNS, the client configures local NRPT rules on the device. These rules redirect relevant DNS queries to the private DNS. If NRPT rules are configured in Group Policy, they override local NRPT rules configured by the client and private DNS doesn't work.   

In addition, NRPT rules that were configured and deleted in older versions of Windows created an empty list of NRPT rules in the `registry.pol` file. If this Group Policy Object (GPO) is applied on the device, the empty list overrides the local NRPT rules and private DNS doesn't work.

As a mitigation:
1. If the registry key `HKLM\Software\Policies\Microsoft\Windows NT\DNSClient\DnsPolicyConfig` exists on the end-user device, configure a GPO to apply NRPT rules.
1. To find which GPOs are configured with NRPT rules:
    1. Run `gpresult /h GPReport.html` on the end-user device and look for an NRPT configuration.
    2. Run the following script that detects the paths of all `registry.pol` files in `sysvol` that contain NRPT rules.
> [!NOTE]
> Remember to change the `sysvolPath` variable to meet the configuration of your network.

```PowerShell
# =========================================================================
# THIS CODE-SAMPLE IS PROVIDED "AS IS" WITHOUT WARRANTY OF ANY KIND, EITHER 
# EXPRESSED OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE IMPLIED WARRANTIES 
# OF MERCHANTABILITY AND/OR FITNESS FOR A PARTICULAR PURPOSE.
#
# This sample is not supported under any Microsoft standard support program 
# or service. The code sample is provided AS IS without warranty of any kind. 
# Microsoft further disclaims all implied warranties including, without 
# limitation, any implied warranties of merchantability or of fitness for a 
# particular purpose. The entire risk arising out of the use or performance
# of the sample and documentation remains with you. In no event shall 
# Microsoft, its authors, or anyone else involved in the creation, 
# production, or delivery of the script be liable for any damages whatsoever 
# (including, without limitation, damages for loss of business profits, 
# business interruption, loss of business information, or other pecuniary 
# loss) arising out of  the use of or inability to use the sample or 
# documentation, even if Microsoft has been advised of the possibility of 
# such damages.
#========================================================================= 

# Define the sysvol share path.
# Change the sysvol path per your organization, for example: 
# $sysvolPath = "\\dc1.contoso.com\sysvol\contoso.com\Policies"
$sysvolPath = "\\<DC FQDN>\sysvol\<domain FQDN>\Policies"  ## Edit

# Define the search string.
$searchString = "dnspolicyconfig"

# Define the name of the file to search.
$fileName = "registry.pol"

# Get all the registry.pol files under the sysvol share.
$files = Get-ChildItem -Path $sysvolPath -Recurse -Filter $fileName -File

# Array to store paths of files that contain the search string.
$matchingFiles = @()

# Loop through each file and check if it contains the search string.
foreach ($file in $files) {
    try {
        # Read the content of the file.
        $content = Get-Content -Path $file.FullName -Encoding Unicode
        
        # Check if the content contains the search string.
        if ($content -like "*$searchString*") {
            $matchingFiles += $file.FullName
        }
    } catch {
        Write-Host "Failed to read file $($file.FullName): $_"
    }
}

# Output the matching file paths.
if ($matchingFiles.Count -eq 0) {
    Write-Host "No files containing '$searchString' were found."
} else {
    Write-Host "Files containing '$searchString':"
    $matchingFiles | ForEach-Object { Write-Host $_ }
}

```

3. Edit each of the GPOs found in the previous section:
    1. If the NRPT section is empty, create a new fictive rule, update the policy, delete the fictive rule, and update the policy again. These steps remove the `DnsPolicyConfig` from the `registry.pol` file (which was created in a legacy version of Windows).
    2. If the NRPT section isn't empty and contains rules, confirm that you still need these rules. If you *don't* need the rules, delete them. If you *do* need the rules and apply the GPO on a device with Global Secure Access client, the private DNS option doesn't work.
:::image type="content" source="media/reference-current-known-limitations/limitations-create-rule.png" alt-text="Screenshot of the Name Resolution Policy Rules dialog with the Create and Apply buttons highlighted." lightbox="media/reference-current-known-limitations/limitations-create-rule-expanded.png":::

#### Connection fallback
If there's a connection error to the cloud service, the client falls back to either direct Internet connection or blocking the connection, based on the ***hardening*** value of the matching rule in the forwarding profile.

#### Geolocation
For network traffic that is tunneled to the cloud service, the application server (website) detects the connection's source IP as the edge's IP address (and not as the user-device's IP address). This scenario might affect services that rely on geolocation.
> [!TIP]
> For Microsoft Entra and Microsoft Graph to detect the device's true original public egress (source) IP, consider enabling [Source IP restoration](how-to-source-ip-restoration.md).

#### Virtualization support
You can't install the Global Secure Access client on a device that hosts virtual machines. However, you can install the Global Secure Access client on a virtual machine, as long as the client isn't installed on the host machine. For the same reason, a Windows Subsystem for Linux (WSL) doesn't acquire traffic from a client installed on the host machine.

Hyper-V support: 
1. External virtual switch: The Global Secure Access Windows client doesn't currently support host machines that have a Hyper-V external virtual switch. However, the client can be installed on the virtual machines to tunnel traffic to Global Secure Access.   
1. Internal virtual switch: The Global Secure Access Windows client can be installed on host and guest machines. The client tunnels only the network traffic of the machine it's installed on. In other words, a client installed on a host machine doesn’t tunnel the network traffic of the guest machines.      

The Global Secure Access Windows client supports Azure Virtual Machines and Azure Virtual Desktop (AVD).
> [!NOTE]
> The Global Secure Access Windows client doesn't support AVD multi-session.

#### Proxy
If a proxy is configured at the application level (such as a browser) or at the OS level, configure a proxy auto configuration (PAC) file to exclude all FQDNs and IPs that you expect the client to tunnel.

To prevent HTTP requests for specific FQDNs/IPs from tunneling to the proxy, add the FQDNs/IPs to the PAC file as exceptions. (These FQDNs/IPs are in the forwarding profile of Global Secure Access for tunneling). For example:

```http
function FindProxyForURL(url, host) {   
        if (isPlainHostName(host) ||   
            dnsDomainIs(host, ".microsoft.com") || // tunneled 
            dnsDomainIs(host, ".msn.com")) // tunneled 
           return "DIRECT";                    // If true, sets "DIRECT" connection 
        else                                   // If not true... 
           return "PROXY 10.1.0.10:8080";  // forward the connection to the proxy
}
```
> [!IMPORTANT]
> If the Global Secure Access client is behind an outbound proxy, configure the PAC file exclusions as described previously to bypass the proxy for Global Secure Access traffic.

#### Use the client in networks that route internet traffic through an explicit proxy
The Global Secure Access client services connect to the Global Secure Access cloud service on their own, independently of the PAC file and the user's proxy settings. They use these connections to enroll the device certificate, retrieve the forwarding profile, and establish the tunnel to the edge.

In networks where outbound internet traffic goes through an explicit proxy, choose one of the following options so that the client services can reach the cloud service:

- **Allow direct connections (recommended)**: Allow client devices to connect directly to the Global Secure Access cloud service on TCP port `443`.
- **Route the client services through the proxy**: Set proxy environment variables for the client services, as described in the rest of this section.

Each Windows service reads environment variables from the `Environment` value (type `REG_MULTI_SZ`) under its service registry key. To route the client services through the proxy, run the following commands in an elevated PowerShell session. Replace `http://10.1.0.10:8080` with the address of your proxy:

```powershell
$proxy = 'http://10.1.0.10:8080'
$vars = @("HTTPS_PROXY=$proxy", "HTTP_PROXY=$proxy", "GRPC_PROXY=$proxy")
$services = 'GlobalSecureAccessEngineService',
            'GlobalSecureAccessTunnelingService',
            'GlobalSecureAccessForwardingProfileService'
foreach ($svc in $services) {
    New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\$svc" `
        -Name Environment -PropertyType MultiString -Value $vars -Force | Out-Null
}
Restart-Service $services -Force
```

In the client's operational event log, event ID 213 (certificate enrolled) and event ID 142 (gRPC connection succeeded) confirm that the client services reach the cloud service through the proxy.

When the device connects to a network that allows direct connections, delete the `Environment` value from each service key and restart the services to return to the default behavior:

```powershell
$services = 'GlobalSecureAccessEngineService',
            'GlobalSecureAccessTunnelingService',
            'GlobalSecureAccessForwardingProfileService'
foreach ($svc in $services) {
    Remove-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\$svc" -Name Environment -ErrorAction SilentlyContinue
}
Restart-Service $services -Force
```

> [!NOTE]
> - These settings apply to the connections that the client services make. The client continues to acquire user traffic based on the forwarding profile. Keep the PAC file exclusions described in the previous section so that this traffic, including the Microsoft Entra sign-in traffic used by universal tenant restrictions, goes directly to the client.
> - Configure the proxy to allow `CONNECT` to the Global Secure Access cloud service on TCP port `443` and to pass this traffic through without TLS inspection.
> - The settings apply on all networks. For devices that move between networks, use the commands in this section to switch between proxy and direct connections.

#### Packet injection
The client only tunnels traffic sent using sockets. It doesn't tunnel traffic injected to the network stack using a driver (for example, some of the traffic generated by Network Mapper (Nmap)). Injected packets go directly to the network.

#### Multi-session
The Global Secure Access client doesn't support concurrent sessions on the same machine. This limitation applies to Remote Desktop Protocol (RDP) servers and Virtual Desktop Infrastructure (VDI) solutions like Azure Virtual Desktop (AVD) that are configured for multi-session.

<a id="quic-not-supported-for-internet-access"></a>

#### QUIC connectivity for Internet Access
Cloud firewall is generally available for the Windows client and supports QUIC traffic acquisition and blocking. However, known client issues can affect QUIC connectivity, so connections might succeed or fail depending on the application, even when a firewall rule allows UDP port `443`. Browsers and other HTTP applications that support fallback can use HTTP/2 or HTTP/1.1 over TCP when QUIC fails. Applications without a fallback mechanism might lose connectivity.
> [!TIP]
> QUIC is currently supported in Private Access and Microsoft 365 workloads.

Keep QUIC enabled in browsers. To prevent QUIC connections from bypassing Internet Access inspection, use **Custom Acquire** to acquire UDP traffic on destination port `443` for the intended destinations, and use cloud firewall to block that traffic. Apply the firewall policy through the security profile for the intended users. Applications that support fallback can then use HTTPS over TCP. **Default Acquire** on TCP port `443` doesn't acquire UDP port `443`. For configuration and verification steps, see [Control QUIC traffic on UDP port 443](how-to-configure-cloud-firewall-clients.md#control-quic-traffic-on-udp-port-443).

#### WSL 2 connectivity
When the Global Secure Access client for Windows is enabled on the host machine, outgoing connections from the Windows Subsystem for Linux (WSL) 2 environment might be blocked. To fix this issue, create a `.wslconfig` file that sets dnsTunneling to **false**. This way, all traffic from the WSL bypasses Global Secure Access and goes directly to the network. For more information, see [Advanced settings configuration in WSL](/windows/wsl/wsl-config#wslconfig).

### [macOS client](#tab/macos-client)
Known limitations for the Global Secure Access client for macOS include:

#### Secure Domain Name System (DNS)
The Global Secure Access client doesn't currently support secure DNS in its different versions, such as DNS over HTTPS (DoH), DNS over TLS (DoT), or DNS Security Extensions (DNSSEC). The client for macOS bypasses Secure DNS to enforce fully qualified domain name (FQDN)-based tunneling through the traffic forwarding policy. You don't need to disable Secure DNS in the browser or macOS.

#### Connection fallback
If there's a connection error to the cloud service, the client falls back to either direct Internet connection or blocking the connection, based on the ***hardening*** value of the matching rule in the forwarding profile.

#### Geolocation of source IP address
For network traffic that is tunneled to the cloud service, the application server (website) detects the connection's source IP as the edge's IP address (and not as the user-device's IP address). This scenario might affect services that rely on geolocation.
> [!TIP]
> For Office 365 and Microsoft Entra to detect the device's true source IP, consider enabling [Source IP restoration](how-to-source-ip-restoration.md).

#### Virtualization support with UTM
- If the network is in **bridged** mode and Global Secure Access client is installed on the host machine:
    - If the Global Secure Access client is installed on the virtual machine, network traffic of the virtual machine is subject to its local policy. The host machine's policy doesn't affect the forwarding profile on the virtual machine.
    - If the Global Secure Access client *isn't* installed on the virtual machine, network traffic of the virtual machine is bypassed.
- The Global Secure Access client doesn't support network **shared** mode because it might block the network traffic of the virtual machine.
- If the network is in **shared** mode, you can install the Global Secure Access client on a virtual machine running macOS, as long as the client isn't also installed on the host machine.

<a id="quic-not-supported-for-internet-access-1"></a>

#### QUIC connectivity for Internet Access
Cloud firewall for the macOS client remains in preview and supports QUIC traffic acquisition and blocking. However, known client issues can affect QUIC connectivity, so connections might succeed or fail depending on the application, even when a firewall rule allows UDP port `443`. Browsers and other HTTP applications that support fallback can use HTTP/2 or HTTP/1.1 over TCP when QUIC fails. Applications without a fallback mechanism might lose connectivity.
> [!TIP]
> QUIC is currently supported in Private Access and Microsoft 365 workloads.

Keep QUIC enabled in browsers. To prevent QUIC connections from bypassing Internet Access inspection, use **Custom Acquire** to acquire UDP traffic on destination port `443` for the intended destinations, and use cloud firewall to block that traffic. Apply the firewall policy through the security profile for the intended users. Applications that support fallback can then use HTTPS over TCP. **Default Acquire** on TCP port `443` doesn't acquire UDP port `443`. For configuration and verification steps, see [Control QUIC traffic on UDP port 443](how-to-configure-cloud-firewall-clients.md#control-quic-traffic-on-udp-port-443).

### [Android client](#tab/android-client)
Known limitations for the Global Secure Access client for Android include:
- Mobile devices running *Android (Go edition)* aren't currently supported.
- Microsoft Defender for Endpoint on Android *on shared devices* isn't currently supported.
- Private Domain Name System (DNS) must be disabled on the device. You can usually find this setting in System > Network and Internet.
- Using non-Microsoft endpoint protection products alongside Microsoft Defender for Endpoint might cause performance issues and unpredictable system errors.  
- Global Secure Access coexistence with Microsoft Tunnel isn't currently supported. For more information, see [Prerequisites for the Microsoft Tunnel in Intune](/mem/intune/protect/microsoft-tunnel-prerequisites).
- Global Secure Access client doesn't currently support secure DNS in its different versions, such as DNS over HTTPS (DoH), DNS over TLS (DoT), or DNS Security Extensions (DNSSEC). To configure the client so it can acquire network traffic, you must disable secure DNS.

### [iOS client](#tab/ios-client)
Known limitations for the Global Secure Access client for iOS include:
- Tunneling Quick User Datagram Protocol (UDP) Internet Connections (QUIC) traffic (except for Exchange Online) isn't supported.
- Global Secure Access coexistence with Microsoft Tunnel isn't currently supported. For more information, see [Prerequisites for the Microsoft Tunnel in Intune](/mem/intune/protect/microsoft-tunnel-prerequisites).
- Streaming high-quality video might cause pauses occasionally
- Global Secure Access client doesn't currently support secure DNS in its different versions, such as DNS over HTTPS (DoH), DNS over TLS (DoT), or DNS Security Extensions (DNSSEC). To configure the client so it can acquire network traffic, you must disable secure DNS.

---

## Remote network limitations   
Known limitations for remote networks include:   
- The maximum number of remote networks per tenant is 200, and the maximum number of device links per remote network is 25. To increase these limits further for your tenant, contact Microsoft Support.   
- Universal Conditional Access lets you apply identity controls like requiring multifactor authentication, requiring a compliant device, or defining an acceptable sign-in risk to network traffic—not just cloud apps. These identity controls apply to devices with the Global Secure Access client installed. Remote network connectivity is a clientless approach where customers create an IPsec tunnel from their on-premises equipment to the Global Secure Access edge service. Network traffic from all devices at that remote network (or branch office) is sent to Global Secure Access through the IPsec tunnel. In other words, Conditional Access policies for Microsoft or Internet traffic are only enforced when a user has the Global Secure Access client.
- Use the Global Secure Access client for Microsoft Entra Private Access. Remote network connectivity supports the Microsoft traffic and Internet Access traffic forwarding profiles.
- The [Custom Bypass](how-to-manage-internet-access-profile.md#internet-access-traffic-forwarding-profile-policies) feature in the Internet traffic forwarding profile doesn't work with remote network connectivity. You must manually bypass specific URLs from your Customer Premises Equipment (CPE).

## Access controls limitations
Known limitations for access controls include:   
- Applying Conditional Access policies to Private Access traffic isn't currently supported. To model this behavior, apply a Conditional Access policy at the application level for Quick Access and Global Secure Access apps. For more information, see [Apply Conditional Access to Private Access apps](how-to-target-resource-private-access-apps.md).
- Microsoft traffic is accessible through remote network connectivity without the Global Secure Access Client; however, the Conditional Access policy isn't enforced. In other words, Conditional Access policies for the Global Secure Access Microsoft traffic are only enforced when a user has the Global Secure Access Client.
- Compliant network check is currently not supported for Private Access applications.
- When source IP restoration is enabled, you can only see the original public egress (source) IP. The IP address of the Global Secure Access service isn't visible. If you want to see the Global Secure Access service IP address, disable source IP restoration.
- Currently only [Microsoft resources](/microsoft-365/enterprise/urls-and-ip-address-ranges) evaluate IP location-based Conditional Access policies, as the original source IP address isn't known to non-Microsoft resources protected by continuous access evaluation (CAE).
- If you use CAE’s [strict location enforcement](../identity/conditional-access/concept-continuous-access-evaluation-strict-enforcement.md), users are blocked despite being in a trusted IP range. To resolve this condition, follow one of these recommendations:
    - If you have IP location-based Conditional Access policies targeting non-Microsoft resources, don't enable strict location enforcement.  
    - Ensure that Source IP Restoration supports the traffic. If not, don't send the relevant traffic through Global Secure Access.
- Currently, connecting through the Global Secure Access client is required to acquire Private Access traffic.
- If you enable Universal Tenant Restrictions and access the Microsoft Entra admin center for a tenant on the allow list, you might see an "Access denied" error. To correct this error, add the following feature flag to the Microsoft Entra admin center:
    - `?feature.msaljs=true&exp.msaljsexp=true`
    - For example, you work for Contoso. Fabrikam, a partner tenant, is on the allow list. You might see the error message for the Fabrikam tenant's Microsoft Entra admin center.
        - If you received the "access denied" error message for the URL `https://entra.microsoft.com/`, then add the feature flag as follows:   `https://entra.microsoft.com/?feature.msaljs%253Dtrue%2526exp.msaljsexp%253Dtrue#home`
- Only the Global Secure Access client for Windows (version 1.8.239.0 or later) supports Universal CAE. On other platforms, the Global Secure Access client uses regular access tokens.
- Microsoft Entra ID issues short-lived tokens for Global Secure Access. A Universal CAE access token lasts 60 to 90 minutes and supports near real-time revocation.
- It takes approximately two to five minutes for the Microsoft Entra ID signal to reach the Global Secure Access client and prompt the user to reauthenticate.
- After a CAE event is detected, the Global Secure Access client prompts the user separately for each of the enabled tunnels (Internet Access, Private Access, and Microsoft Traffic). Each tunnel re-authentication event has a 2-minute grace period to allow the user to complete the re-authentication flows with Microsoft Entra.
## Traffic forwarding profile limitations
Known limitations for traffic forwarding profiles include:
- Currently, Private Access traffic can only be acquired with the Global Secure Access client. Private Access traffic can't be acquired from remote networks.
- Tunneling traffic to Private Access destinations by IP address works only for IP ranges outside the end-user device's local subnet. 
- You must disable DNS over HTTPS (Secure DNS) to tunnel network traffic based on the rules of the fully qualified domain names (FQDNs) in the traffic forwarding profile.

## Private Access limitations
Known limitations for Private Access include:   
- Avoid overlapping app segments between Global Secure Access apps.
- Tunneling traffic to Private Access destinations by IP address is supported only for IP ranges outside of the end-user device local subnet.
- At this time, Private Access traffic can only be acquired with the Global Secure Access client. Remote networks can't be assigned to the Private access traffic forwarding profile.   

## Internet Access limitations
Known limitations for Internet Access include:   
- An admin can create up to 256 security profiles per tenant, up to 1,000 policies per tenant, and up to 1,000 rules per tenant.
- An admin can configure 8,000 total destinations (which can be any combination of IP, FQDN, URL, or web category) in each tenant. For example, within a single tenant can create up to two policies targeting 4,000 domains each *or* up to 1,000 policies with eight domains each.
- TLS inspection supports up to 100 TLS inspection policies, 1,000 rules, and 8,000 destinations.
- Cloud firewall supports up to 1,000 rules per tenant and a combined total of 500 sources and destinations per rule.
- The platform assumes standard ports for HTTP/S traffic (ports 80 and 443).
- The Global Secure Access client doesn't support IPv6. The client tunnels only IPv4 traffic and transfers IPv6 traffic directly to the network. To make sure that all traffic routes to Global Secure Access, set the network adapter properties to [IPv4 preferred](troubleshoot-global-secure-access-client-diagnostics-health-check.md#ipv4-preferred).   
- UDP isn't supported on this platform yet.
- Traffic available for acquisition in the Microsoft traffic profile isn't available for acquisition in the Internet Access traffic profile.
- Source traffic type filtering (preview) is supported only for client-based Global Secure Access connections. Remote networks don't support source traffic type rules.
- HTTP method request filtering (preview) enforcement requires TLS inspection for HTTPS traffic. Without TLS inspection, HTTP method headers aren't visible, and only Server Name Indication (SNI)-based web content filtering rules apply.
- When the Global Secure Access client can't determine task or processor information, source traffic type is classified as **Unknown**.
- Source traffic type classification accuracy depends on the Global Secure Access client's ability to inspect process metadata on the endpoint device.

## B2B guest access (preview) limitations
<a name="b2b-guest-access-limitations"></a>
- The Global Secure Access client doesn't support multi-session Azure Virtual Desktop.

## Global Secure Access In Government Cloud limitations
Global Secure Access is available in the US Government Community Cloud (GCC), but isn't yet supported in the US Government Community Cloud High (GCC-H), Department of Defense cloud, or other government or sovereign cloud environments.

## Explicit Forward Proxy (preview) limitations
Known limitations for Explicit Forward Proxy (preview) include:
- TLS inspection is mandatory for EFP. TLSi bypass policies are ignored when user is connecting using the EFP network channel.
- EFP PAC file hosting is limited to EFP-generated default recommended PAC file.
- You must use EFP PAC file hosting to apply user-aware policies. If you host your own PAC files, baseline security profile will apply.
- **All internet apps with Global Secure Access** resource in Conditional Access does not include **GSA-ExplicitForwardProxy** resource. If you use the **All internet apps with Global Secure Access** for security profile assignment, you must create a separate policy targeting **GSA-ExplicitForwardProxy** as the resource and specifying the Global Secure Access profile to be used on the **Session** tab of Conditional Access policy.
- If you apply Conditional Access Policy requiring Compliant Network to be satisfied for All Apps, you must exclude the **GSA-ExplicitForwardProxy** resource from that policy. EFP requires Entra ID authentication prior to the connection - Entra ID traffic must always be excluded from proxy automatic configuration (PAC) files. Because Entra ID traffic is not going through EFP, Compliant Network check will fail, unless the **GSA-ExplicitForwardProxy** principal is excluded from the policy.
- On MacOS, coexistence of GSA client and EFP settings are not supported due to client certificate issues.
- Microsoft Office 365 traffic should not be tunneled to EFP. EFP-hosted PAC file excludes Office 365 destinations. Office 365 traffic is defined in the [Microsoft 365 IP and FQDN list](https://aka.ms/m365iplist)
- EFP supports Microsoft Entra Internet Access traffic type. Private Access and Microsoft Traffic are not supported when users configure EFP.
