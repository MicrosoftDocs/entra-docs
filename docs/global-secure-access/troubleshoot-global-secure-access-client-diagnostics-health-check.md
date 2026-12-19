---
title: "Troubleshoot the Windows Global Secure Access client: Health check"
description: Troubleshoot the Global Secure Access client using the Health check tab in the Advanced diagnostics utility.
ms.topic: troubleshooting
ms.date: 11/06/2026
ms.reviewer: lirazbarak
ms.custom: sfi-image-nochange
ai-usage: ai-assisted
# Customer intent: I want to troubleshoot the Global Secure Access client using the Health check tab in the Advanced diagnostics utility.
---
# Troubleshoot the Global Secure Access client for Windows: Health check tab
This article provides troubleshooting guidance for the Global Secure Access Windows client using the **Health check** tab in the Advanced diagnostics utility.

## Introduction
The Advanced diagnostics Health check runs tests to verify that the Global Secure Access client works correctly and that its components are running.

## Run the health check
To run a health check for the Global Secure Access client:
1. Right-click the Global Secure Access client system tray icon and select **Advanced Diagnostics**.
1. The User Account Control dialog box opens. Select **Yes** to allow the client application to make changes to your device.
1. In the **Global Secure Access Client - Advanced diagnostics** dialog box, select the **Health check** tab. Switching tabs runs the health check.

### Resolution process
Most of the Health check tests depend on one another. If tests fail:
1. Resolve the first failed test in the list.
1. Select **Refresh** to view the updated test status.
1. Repeat until you resolve all failed tests.
:::image type="content" source="media/troubleshoot-global-secure-access-client-diagnostics-health-check/troubleshoot-health-check-refresh.png" alt-text="Screenshot of the Global Secure Access Health check tab with the Refresh button highlighted.":::

### Check the Event Viewer
As part of the troubleshooting process, it can be useful to check the Event Viewer for the Global Secure Access client. The log contains valuable events regarding errors and their cause.
1. Navigate to **Control Panel** > **System and Security** > **Windows Tools**.
1. Launch **Event Viewer**.
1. Navigate to **Applications and Services Logs** > **Microsoft** > **Windows** > **Global Secure Access Client**.
    1. To view client logs, select **Operational**.
    1. To view driver logs, select **Kernel**.

## Health check tests
The following checks verify the health of the Global Secure Access client.

### Device is Microsoft Entra joined
The Windows client authenticates the user and the device to Global Secure Access services. The device authentication, based on a device token, requires that the device is either Microsoft Entra joined or Microsoft Entra hybrid joined. Microsoft Entra registered devices aren't currently supported.
To check the status of your device, enter the following command in the Command Prompt: `dsregcmd.exe /status`.
:::image type="content" source="media/troubleshoot-global-secure-access-client-diagnostics-health-check/troubleshoot-health-entra-joined.png" alt-text="Screenshot of the Command Prompt with the Device State, AzureAdJoined : Yes, highlighted.":::

### Entra user signed in to Windows
This check verifies that the user currently signed in to Windows is a Microsoft Entra user. The Global Secure Access client requires the Windows sign-in user to be a Microsoft Entra user, not a local-only account.

If this test fails:
1. Verify the user signed in to the device with a Microsoft Entra account or a Microsoft Entra hybrid identity.
1. Check that the Windows sign-in session uses Microsoft Entra credentials (not a local account).
1. Run `dsregcmd.exe /status` and verify the **SSO State** section shows `AzureAdPrt : YES`.

### Can connect to the internet
This check indicates whether the device is connected to the internet. The Global Secure Access client requires an internet connection. This test is based on the [Network Connectivity Status Indicator (NCSI)](/windows-server/networking/ncsi/ncsi-overview) feature. 

### Tunneling service running
The Global Secure Access Tunneling service must be running.
1. To verify that this service is running, enter the following command in the Command Prompt:   
`sc query GlobalSecureAccessTunnelingService`
1. If the Global Secure Access Tunneling service isn't running, start it from the `services.msc`.
1. If the service fails to start, look for errors in the Event Viewer.

### Engine service running
The Global Secure Access Engine service must be running.
1. To verify that this service is running, enter the following command in the Command Prompt:   
`sc query GlobalSecureAccessEngineService`
1. If the Global Secure Access Engine Service isn't running, start it from the `services.msc`.
1. If the service fails to start, look for errors in the Event Viewer.

### Policy Retriever service running
The Global Secure Access Policy Retriever service must be running.
1. To verify that this service is running, enter the following command in the Command Prompt:   
`sc query GlobalSecureAccessPolicyRetrieverService`
1. If the Global Secure Access Policy Retriever service isn't running, start it from the `services.msc`.
1. If the service fails to start, look for errors in the Event Viewer.

### Driver running
The Global Secure Access driver must be running.
To verify that this service is running, enter the following command in the Command Prompt:   
`sc query GlobalSecureAccessDriver`

If the driver isn't running:
1. Open the Event Viewer and search the Global Secure Access client log for **event 304**.
1. If the driver isn't running, reboot the machine.
1. Run the `sc query GlobalSecureAccessDriver` command again.
1. If the issue remains unresolved, reinstall the Global Secure Access client.

### Client tray application running
The GlobalSecureAccessClient.exe process runs the client UX in the system tray.
If you can't see the Global Secure Access icon in the system tray, you can run it from the following path:   
`C:\Program Files\Global Secure Access Client\GlobalSecureAccessClient.exe`

### Forwarding profile registry exists
This test verifies that the following registry key exists:   
`Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Global Secure Access Client\ForwardingProfile`

If the registry key doesn't exist, try to force forwarding policy retrieval:
1. Delete the `Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Global Secure Access Client\ForwardingProfileTimestamp` registry key, if it exists.
1. Restart the service, `Global Secure Access Policy Retriever Service`.
1. Check if the two registry keys are created.
1. If not, look for errors in the Event Viewer.

### Forwarding profile matches expected schema
This test verifies that the forwarding profile in the registry has a valid format that the client can read.

If this test fails, make sure you're using the most updated forwarding profile of your tenant by following these steps:

1. Delete the following registry keys:   
    - `Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Global Secure Access Client\ForwardingProfile`
    - `Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Global Secure Access Client\ForwardingProfileTimestamp`
1. Restart the service, `Global Secure Access Policy Retriever Service`.
1. Restart the Global Secure Access client.
1. Run the health check again.
1. If the previous steps don't solve the problem, upgrade the Global Secure Access client to the latest version.
1. If the problem still exists, contact Microsoft Support.

### Break-glass mode disabled
Break-glass mode prevents the Global Secure Access client from tunneling network traffic to the Global Secure Access cloud service. In break-glass mode, all traffic profiles in the Global Secure Access portal are unchecked and the Global Secure Access client isn't expected to tunnel any traffic. 

To set the client to acquire traffic and tunnel that traffic to the Global Secure Access service:

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com) as a [Global Secure Access Administrator](/entra/identity/role-based-access-control/permissions-reference#global-secure-access-administrator).
1. Navigate to Global Secure **Access** > **Connect** > **Traffic forwarding**.
1. Enable at least one of the traffic profiles that match your organization's needs.

The Global Secure Access client should receive the updated forwarding profile within one hour after you make changes in the portal.

### Diagnostic URLs in forwarding profile
For each channel activated in the forwarding profile, this test checks that the configuration contains a URL to probe the service's health. To view the health status, select the system tray icon. On the Connections tab, view the **Status**.

If this test fails, it's usually because of an internal problem with Global Secure Access. Contact Microsoft Support.

### Authentication certificate exists
This test verifies that a certificate exists on the device for the Mutual Transport Layer Security (mTLS) connection to the Global Secure Access cloud service.
> [!TIP]
> This test doesn't appear if you don't enable mTLS for your tenant.

If this test fails, enroll in a new certificate by completing the following steps:
1. Launch the Microsoft Management console by entering the following command in the Command Prompt: `certlm.msc`.
1. In the **certlm** window, navigate to **Personal** > **Certificates**.
1. Delete the certificate that ends with **gsa.client**, if it exists.
:::image type="content" source="media/troubleshoot-global-secure-access-client-diagnostics-health-check/troubleshoot-health-check-certificates-registry-key.png" alt-text="Screenshot of the list of certificates with the gsa.client certificate highlighted.":::
1. Delete the following registry key:   
`Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Global Secure Access Client\CertCommonName`
1. Restart the Global Secure Access Engine Service in the services MMC.
1. Refresh the certificates MMC to verify that a new certificate was created.   
*Provisioning a new certificate might take a few minutes.*
1. Check the Global Secure Access client event log for errors.
1. Run the Health check tests again.

### Authentication certificate is valid
This test verifies that the authentication certificate used for the mTLS connection to the Global Secure Access cloud service is valid.
> [!TIP]
> This test doesn't appear if you don't enable mTLS for your tenant.

If this test fails, enroll in a new certificate by completing the following steps:
1. Launch the Microsoft Management console by entering the following command in the Command Prompt: `certlm.msc`.
1. In the **certlm** window, navigate to **Personal** > **Certificates**.
1. Delete the certificate that ends with **gsa.client**.
:::image type="content" source="media/troubleshoot-global-secure-access-client-diagnostics-health-check/troubleshoot-health-check-certificates-registry-key.png" alt-text="Screenshot of the list of certificates with the gsa.client certificate highlighted.":::
1. Delete the following registry key:   
`Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Global Secure Access Client\CertCommonName`
1. Restart the Global Secure Access Engine Service in the services MMC.
1. Refresh the certificates MMC to verify that a new certificate was created.   
*Provisioning a new certificate might take a few minutes.*
1. Check the Global Secure Access client event log for errors.
1. Run the Health check tests again.

### DNS over HTTPS not supported
For the Global Secure Access client to acquire network traffic by a fully qualified domain name (FQDN) destination (instead of an IP destination), the client needs to read the DNS requests the device sends to the DNS server. This requirement means that if the forwarding profile contains FQDN rules, you must disable DNS over HTTPS.

#### Secure DNS disabled in OS
To disable DNS over HTTPS in Windows, see [Secure DNS Client over HTTPS (DoH)](/windows-server/networking/dns/doh-client-support#configure-the-dns-client-to-support-doh.md).
> [!IMPORTANT]
> You must disable DNS over HTTPS to successfully run the Global Secure Access client Health check.

#### Secure DNS disabled in browsers (Microsoft Edge, Chrome, Firefox)
Check that Secure DNS is disabled for each of the following browsers:

##### Secure DNS disabled in Microsoft Edge
To disable DNS over HTTPS in Microsoft Edge:
1. Launch Microsoft Edge.
1. Open the **Settings and more** menu and select **Settings**.
1. Select **Privacy, search, and services**.
1. In the **Security** section, set the **Use secure DNS to specify how to lookup the network address for websites** toggle to off.

##### Secure DNS disabled in Chrome
To disable DNS over HTTPS in Google Chrome:
1. Open Chrome.
1. Select **Customize and control Google Chrome** and then select **Settings**.
1. Select **Privacy and security**.
1. Select **Security**.
1. In the **Advanced** section, set the **Use secure DNS** toggle to **off**.

##### Secure DNS disabled in Firefox
To disable DNS over HTTPS in Mozilla Firefox:
1. Open Firefox.
1. Select the **Open application menu** button and then select **Settings**.
1. Select **Privacy & Security**.
1. In the **DNS over HTTPS** section, select **Off**.

### DNS responsive
This test checks whether the DNS server configured in Windows returns a DNS response.

If this test fails:
1. Pause the Global Secure Access client.
1. Check if the DNS server configured in Windows is reachable. For example, try resolving `microsoft.com` by using the `nslookup` tool.
1. Verify that no firewalls block traffic to the DNS server.
1. Configure an alternate DNS server and test again.
1. Resume the Global Secure Access client.

### Magic IP received
This check verifies that the client can acquire traffic from a fully qualified domain name (FQDN).

If the test fails:
1. Restart the client and test again.
1. Restart Windows. This step might be necessary in rare cases to delete volatile cache.

### Cached token
This test verifies that the client successfully authenticates to Microsoft Entra.

If the cached token test fails:
1. Verify that the services and the driver are running.
1. Verify that the system tray icon is visible.
1. If the sign-in notification appears, select **Sign in**.
1. If the sign-in notification doesn't appear, check if it's in the Notification Center and select **Sign in**.
1. Sign in with a user that is a member of the same Microsoft Entra tenant that the device is joined to.
1. Verify the network connection.
1. Hover over the system tray icon and verify that the client *isn't* disabled by your organization.
1. Restart the client and wait for a few seconds.
1. Look for errors in the Event Viewer.

### IPv4 preferred
Global Secure Access doesn't yet support traffic acquisition for destinations with IPv6 addresses. Configure the client to prefer IPv4 over IPv6 if:
1. The forwarding profile is set to acquire traffic by IPv4 (as opposed to by FQDN).
1. The FQDN resolved to this IP also resolves to an IPv6 address.

To configure the client to prefer IPv4 over IPv6, set the following registry key:   
`HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\Tcpip6\Parameters\
Name: DisabledComponents
Type: REG_DWORD
Value: 0x20 (Hex)`

> [!IMPORTANT]
> Changes to this registry value require a computer restart. 
For more information, see [Guidance for configuring IPv6 in Windows for advanced users](/troubleshoot/windows-server/networking/configure-ipv6-in-windows).


### Edge hostname resolved by DNS
This test checks all active traffic types: **Microsoft 365**, **Private Access**, and **Internet Access**.
If this test fails, the DNS can't resolve the hostnames of the Global Secure Access cloud service, and therefore the service isn't reachable. This failed test could be due to an internet connectivity problem or a DNS server that doesn't resolve public internet hostnames.

To verify that the hostname resolution works correctly:
1. Pause the client.
1. Run the PowerShell command: `Resolve-DnsName -Name <edge's FQDN>`
1. If the hostname resolution fails, try running: `Resolve-DnsName -Name microsoft.com`
1. Verify that the DNS servers are configured for this machine: `ipconfig /all`
1. If the previous steps don't resolve the issue, consider setting another public DNS server.

### Edge is reachable
This test checks all active traffic types: **Microsoft 365**, **Private Access**, and **Internet Access**.
If this test fails, the device doesn't have a network connection to the Global Secure Access cloud service.

If the test fails:
1. Verify that the device has an internet connection.
1. Verify that the firewall or proxy doesn't block the connection to the edge.
1. Make sure IPv4 is active on the device. Currently the edge works only with an IPv4 address.
1. Stop the client and retry `Test-NetConnection -ComputerName <edge's fqdn> -Port 443`.
1. Try the PowerShell command from another device connected to the internet from a public network.

### Proxy disabled
This test checks whether the proxy is configured on the device. If a device uses a proxy for outgoing traffic to the internet, you must exclude the destination IPs and FQDNs that the client acquires with a Proxy Auto-Configuration (PAC) file or with the Web Proxy Auto-Discovery (WPAD) protocol.

#### Change the PAC file
Add the IPs and FQDNs to be tunneled to Global Secure Access edge as exclusions in the PAC file, so that HTTP requests for these destinations don't redirect to the proxy. These IPs and FQDNs are also set to tunnel to Global Secure Access in the forwarding profile.
To show the client's health status properly, add the FQDN used for health probing to the exclusions list: `.edgediagnostic.globalsecureaccess.microsoft.com`.

Example PAC file containing exclusions:

```javascript
function FindProxyForURL(url, host) {  
        if (isPlainHostName(host) ||   
            dnsDomainIs(host, ".edgediagnostic.globalsecureaccess.microsoft.com") || //tunneled
            dnsDomainIs(host, ".contoso.com") || //tunneled 
            dnsDomainIs(host, ".fabrikam.com")) // tunneled 
           return "DIRECT";                    // For tunneled destinations, use "DIRECT" connection (and not the proxy)
        else                                   // for all other destinations 
           return "PROXY 10.1.0.10:8080";  // route the traffic to the proxy.
}
```
 
#### Global Secure Access client and outbound proxies

> [!IMPORTANT]
> If the Global Secure Access client is behind an outbound proxy, configure PAC file exclusions to bypass the proxy for Global Secure Access traffic.

### No Hyper-V external virtual switch detected
Hyper-V support: 
1. External virtual switch: The Global Secure Access Windows client doesn't currently support host machines that have a Hyper-V external virtual switch. However, you can install the client on the virtual machines to tunnel traffic to Global Secure Access.   
1. Internal virtual switch: You can install the Global Secure Access Windows client on host and guest machines. The client tunnels only the network traffic of the machine it's installed on. In other words, a client installed on a host machine doesn't tunnel the network traffic of the guest machines.      

The Global Secure Access Windows client supports Azure Virtual Machines. 

The Global Secure Access Windows client supports Azure Virtual Desktop (AVD).
> [!NOTE]
> AVD multisesion isn't supported.

### Tunneling succeeded
This test checks each active traffic profile in the forwarding profile (**Microsoft 365**, **Private Access**, and **Internet Access**) to verify that connections to the health service of the corresponding channel are tunneled successfully.

If this test fails:
1. Check the Event Viewer for errors.
1. Restart the client and try again.

### Global Secure Access processes healthy (last 24 h)
If this test fails, it means that at least one process of the client crashed in the last 24 hours.

If all other tests pass, the client should be currently functioning. However, it can be helpful to investigate the process dump file to increase future stability and to better understand why the process crashed.

To investigate the process dump file when a process crashes:
1. Configure user mode dumps:
    - Add the following registry key: `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps`
    - Add a `REG_SZ DumpFolder` registry value and set its data to the **existing** DumpFolder where you want to save the dump file.
 1. Reproduce the issue to create a new dump file in the selected DumpFolder.
 1. Open a ticket for Microsoft Support and attach the dump file and the steps to reproduce the issue.
 1. Review the Event Viewer logs and filter for crash events (Filter current logs: Event ID = 1000).
 :::image type="content" source="media/troubleshoot-global-secure-access-client-diagnostics-health-check/troubleshoot-health-check-filtered-logs.png" alt-text="Screenshot of the Event Viewer showing a filtered log list.":::
 1. Save the filtered log as a file and attach the log file to the support ticket.

<a id="quic-not-supported-for-internet-access"></a>

## Troubleshoot QUIC acquisition and blocking

Keep QUIC enabled in Microsoft Edge, Chrome, and Firefox. To prevent QUIC connections from bypassing Internet Access inspection, acquire and block the traffic with **Custom Acquire** and cloud firewall instead of disabling QUIC in browsers.

Cloud firewall supports QUIC traffic acquisition and blocking. However, known client issues can affect QUIC connectivity on some platforms, so connections might succeed or fail depending on the client platform and application, even when a firewall rule allows UDP port `443`. Browsers and other HTTP applications that support fallback can use HTTP/2 or HTTP/1.1 over TCP when QUIC fails. Applications without a fallback mechanism might lose connectivity.

> [!TIP]
> QUIC is currently supported in Private Access and Microsoft 365 workloads.

### Configure acquisition and enforcement

1. In the Internet Access traffic forwarding profile, enable **Custom Acquire** and add a rule for the intended destinations with protocol **UDP** and destination port `443`. **Default Acquire** only acquires TCP ports `80` and `443`.
1. Create an enabled cloud firewall rule for those destinations with protocol **UDP**, destination port `443`, and action **Block**. The rule blocks all matching UDP port `443` traffic, not only QUIC.
1. Link the firewall policy to a security profile, enable the policy link, and apply the profile to the intended users through an enabled Conditional Access policy. Review matching rule and security profile priorities.
1. Keep **Default Acquire** enabled for TCP ports `80` and `443` so that applications that support fallback can connect over HTTPS using TCP.

For prerequisites and detailed steps, see [Configure cloud firewall for Global Secure Access clients](how-to-configure-cloud-firewall-clients.md#control-quic-traffic-on-udp-port-443).

### Verify effective QUIC blocking

Browser QUIC settings don't establish whether cloud firewall blocks traffic. If your client version reports that QUIC is enabled in a browser, verify acquisition and enforcement with the following steps instead of disabling QUIC. These are manual troubleshooting steps, not an automated Health check test for cloud firewall.

> [!NOTE]
> Until the client health check is updated to recognize cloud firewall enforcement, it can still report a QUIC failure because QUIC is enabled in the browser. You can ignore this specific failure only after you verify traffic acquisition and a matching cloud firewall **Block** decision by following these steps. Continue to investigate all other failed health checks.

1. Use **Advanced diagnostics** to confirm that the client acquires the test connection through the Internet Access traffic forwarding profile. Acquisition rules don't override traffic bypass exclusions.
1. From a browser with QUIC enabled, make a new connection to a QUIC-capable destination covered by the acquisition and firewall rules.
1. In **Global Secure Access** > **Monitor** > **Traffic logs**, open **Connections**. Find the UDP port `443` connection by its test time and destination, and confirm a logged **Block** decision. Review the associated security profile, policy, and rule information where available.
1. Confirm that the application falls back to HTTPS over TCP and that the expected inspection or filtering applies.

A UDP timeout alone doesn't prove cloud firewall enforcement. If you can't correlate the test connection with a logged **Block** decision, blocking isn't verified. Check acquisition, bypass exclusions, policy applicability, and rule priorities.

## Related content
- [Install the Global Secure Access client for Windows](how-to-install-windows-client.md)
- [Troubleshoot the Global Secure Access client for macOS: Health check tab](troubleshoot-global-secure-access-client-macos-health-check.md)
