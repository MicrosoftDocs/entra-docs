---
title: Security Service Edge (SSE) coexistence with Microsoft and Palo Alto Networks
description: "Deploy Microsoft Entra Private Access and Internet Access alongside Palo Alto Prisma Access. Configure private, user internet, and local AI agent traffic."
ms.topic: how-to
ms.date: 12/17/2026
ms.subservice: entra-private-access
ms.reviewer: shkhalid
ai-usage: ai-assisted
---

# Learn about Security Service Edge (SSE) coexistence with Microsoft and Palo Alto Networks




## Overview

Microsoft and Palo Alto Networks SSE solutions can be used together in a unified environment. When used together, you harness a robust set of capabilities from both platforms to elevate your SASE journey. The synergy between these platforms enhances security and provides seamless connectivity.

This document contains steps to deploy these solutions side by side across several different access scenarios.

1.  [**Microsoft Entra Private Access with Palo Alto Prisma Access for secure Internet Access**](#microsoft-entra-private-access-with-palo-alto-prisma-access-for-secure-internet-access)

    In this scenario Global Secure Access will handle private application traffic. Prisma Access will only capture Internet traffic.

1.  [**Microsoft Entra Private Access with Palo Alto Prisma Access for Private Application and Internet Access**](#microsoft-entra-private-access-with-palo-alto-prisma-access-for-private-application-and-internet-access)

    In this scenario both clients will handle traffic for separate private applications. Private applications in Microsoft Entra Private Access will be handled by Global Secure Access while private applications in Prisma Access service connections, or ZTNA connectors, will be accessed through GlobalProtect client. Internet traffic will be handled by Prisma Access.

1.  [**Microsoft traffic with Palo Alto Prisma Access for Private Application and Internet Access**](#microsoft-traffic-with-palo-alto-prisma-access-for-private-application-and-internet-access)

    In this scenario Global Secure Access will handle all Microsoft 365 traffic. Prisma Access will handle Private applications via service connection or ZTNA connectors. Internet traffic will be handled by Prisma Access.

1.  [**Microsoft Entra Internet Access and Microsoft traffic with Palo Alto Prisma Access for Private Application Access**](#microsoft-entra-internet-access-and-microsoft-traffic-with-palo-alto-prisma-access-for-private-application-access)

    In this scenario Global Secure Access will handle Internet and Microsoft 365 traffic. Prisma Access will only capture private application traffic via service connection or ZTNA connectors.

1.  [**Microsoft Entra Internet Access for agentic traffic with Palo Alto Prisma Access for users**](#microsoft-entra-internet-access-for-agentic-traffic-with-palo-alto-prisma-access-for-users)

    In this scenario, Microsoft Entra Internet Access acquires traffic from local AI agents, while Palo Alto Prisma Access handles user internet traffic.

> [!NOTE]
> The first four configurations were tested for Palo Alto Prisma Access and managed with Strata Cloud Manager. Private application access was tested through Service Connections and ZTNA connectors. Connectivity to Prisma Access service was provided by GlobalProtect and tested with SSL and IPsec VPN configurations.

**Prerequisites**

Complete the prerequisites for the scenarios you plan to deploy. For the agentic traffic scenario, you need Microsoft Entra Internet Access and Palo Alto Prisma Access for internet access. Microsoft Entra Private Access, its private network connector, and Prisma Access service connections or ZTNA connectors for private applications aren't required.

To configure Microsoft and Palo Alto Prisma Access for scenarios that include private access, start by setting up Microsoft Entra Internet Access and Microsoft Entra Private Access. Next, configure Prisma Access for private application access by service connection or ZTNA connector. Finally, make sure to establish the required FQDN and IP bypasses to ensure smooth integration between the two platforms.

- Set up Microsoft Entra Internet Access and Microsoft Entra Private Access. These products make up the Global Secure Access solution.
- Set up Palo Alto Prisma Access for Private Access and Internet Access
- Configure the Global Secure Access FQDN and IP bypasses

**Microsoft Global Secure Access**

To set up Global Secure Access and test all scenarios in this documentation you will need to perform the following.

- Enable and disable different Global Secure Access traffic forwarding profiles for your Microsoft Entra tenant. For more information about enabling and disabling profiles, see [Global Secure Access traffic forwarding profiles](/entra/global-secure-access/concept-traffic-forwarding).

- Install and configure the Microsoft Entra private network connector. For information on how to install and configure the connector, see [How to configure connectors](/entra/global-secure-access/how-to-configure-connectors).

> [!NOTE]
> Private Network Connectors are required for Microsoft Entra Private Access applications.

- Configure Quick Access to your private resources and set up Private Domain Name System (DNS) and DNS suffixes. For information on how to configure Quick Access, see [How to configure Quick Access](/entra/global-secure-access/how-to-configure-quick-access).
- Install and configure the Global Secure Access client on end-user devices. For more information about clients, see [Global Secure Access clients](/entra/global-secure-access/concept-clients). For information on how to install the Windows client, see [Global Secure Access client for Windows](/entra/global-secure-access/how-to-install-windows-client). For macOS, see [Global Secure Access Client for macOS](/entra/global-secure-access/how-to-install-macos-client).

**Palo Alto Prisma Access**

To integrate Palo Alto Prisma Access with Microsoft Global Secure Access, make sure you complete the following prerequisites. These steps ensure smooth integration, better traffic management, and improved security.

- Set up a service connection or ZTNA Connector for Prisma Access to allow access to private applications. To learn about setting up a service connection see the [Palo Alto documentation for configuring a service connection](https://docs.paloaltonetworks.com/prisma-access/administration/prisma-access-service-connections/configure-a-service-connection). For the ZTNA Connector see the [Palo Alto documentation for configuring a ZTNA Connector](https://docs.paloaltonetworks.com/prisma-access/administration/ztna-connector-in-prisma-access/configure-a-ztna-connector).
- Set up GlobalProtect for mobile users to allow remote access to private applications. For more information see the documentation for [GlobalProtect setup](https://docs.paloaltonetworks.com/prisma-access/administration/prisma-access-mobile-users/mobile-users-globalprotect/set-up-globalprotect-mobile-users).
- Configure the GlobalProtect tunnel settings and app settings to work with Microsoft Entra Private DNS and bypass Microsoft Entra service Fully Qualified Domain Name (FQDN) and Internet Protocol (IP) addresses.

Tunnel Settings:
1. In the **Strata Cloud Manager portal**, go to **Workflows** \> **Prisma Access Setup** \> **GlobalProtect** \> **GlobalProtect App** \> **Tunnel Settings**.
1. In the **Split Tunneling** section, exclude traffic by adding the domain and routes: `*.globalsecureaccess.microsoft.com`, `150.171.19.0/24`, `150.171.20.0/24`, `13.107.232.0/24`, `13.107.233.0/24`, `150.171.15.0/24`, `150.171.18.0/24`, `151.206.0.0/16`, `6.6.0.0/16`.

App Settings:
1. In the **Strata Cloud Manager portal**, go to **Workflows** \> **Prisma Access Setup** \> **GlobalProtect** \> **GlobalProtect App** \> **App Settings**
1. Scroll to **App Configuration** \> **Show Advanced Options** \> **DNS** and **uncheck** the box for **Resolve All FQDNs Using DNS Servers Assigned by the Tunnel (Windows Only)**
    > [!NOTE]
    > The setting **"Resolve All FQDNs Using DNS Servers Assigned by the Tunnel (Windows Only)"** should be **disabled** when using Microsoft Entra Private DNS (Configurations 1 and 2). During testing,           this setting was **enabled** (checked) for Configurations 3 and 4.
1. Navigate to **Workflows** \> **Prisma Access Setup** \> **GlobalProtect** \> **GlobalProtect App**. Select **Push Config** and select **Push** on the top right side of your screen.
1. Verify that the configuration pushed to the GlobalProtect client. Navigate to **Manage** \> **Operations** \> **Push Status**.
1. Install the Palo Alto Networks GlobalProtect client. For more information on installing the Palo Alto Networks GlobalProtect client, for Windows see [GlobalProtect App for Windows](https://docs.paloaltonetworks.com/globalprotect/6-2/globalprotect-app-user-guide/globalprotect-app-for-windows). For macOS see, [GlobalProtect App for macOS](https://docs.paloaltonetworks.com/globalprotect/6-2/globalprotect-app-user-guide/globalprotect-app-for-mac). To set up the GlobalProtect client there are a lot of options like tying in Microsoft Entra ID to create your accounts. For more information about the options, see [Microsoft Entra single sign-on (SSO) integration with Palo Alto Networks - GlobalProtect](/entra/identity/saas-apps/palo-alto-networks-globalprotect-tutorial). For the most basic setup, add a local user to the GlobalProtect from Palo Alto Networks’ Strata Cloud Manager.
1. Browse to **Manage** \> **Configuration** \> **NGFW and Prisma Access**.
1. Select **Configuration Scope** \> **GlobalProtect** and then select **Identity Services** \> **Local Users & Groups** \> **Local Users**. Add a user and password for testing.
1. After the client is installed, users enter the portal address and their credentials.
1. After users sign in, the connection icon turns blue, and clicking on shows it in a connected state.
    > [!NOTE]
    > In Configuration 4, if you face issues connecting with GlobalProtect using local users, try setting up Microsoft Entra SSO.

## Microsoft Entra Private Access with Palo Alto Prisma Access for secure Internet Access

In this scenario Global Secure Access will handle private application traffic. Prisma Access will only capture Internet traffic.

**Microsoft Entra Private Access configuration**

For this scenario you will need to do the following.

- [Enable Microsoft Entra Private Access forwarding profile](https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/global-secure-access/how-to-manage-private-access-profile.md#enable-the-private-access-traffic-forwarding-profile).
- Install a [Private Network Connector](/entra/global-secure-access/how-to-configure-connectors) for Microsoft Entra Private Access.
- Configure [Quick Access and set up Private DNS](/entra/global-secure-access/how-to-configure-quick-access).
- Install and configure the [Global Secure Access client for Windows](/entra/global-secure-access/how-to-install-windows-client) or [macOS](/entra/global-secure-access/how-to-install-macos-client).

**Palo Alto Prisma Access configuration**

For this scenario you will need to perform the following in the Palo Alto Strata Cloud Manager portal.

- Set up and configure [GlobalProtect for mobile users](https://docs.paloaltonetworks.com/prisma-access/administration/prisma-access-mobile-users/mobile-users-globalprotect/set-up-globalprotect-mobile-users).
- Configure the GlobalProtect tunnel settings and app settings to work with Global Secure Access. Follow the instructions listed in the Tunnel Settings and App Settings above.
- Install the Palo Alto Networks GlobalProtect client for Windows, [GlobalProtect App for Windows](https://docs.paloaltonetworks.com/globalprotect/6-2/globalprotect-app-user-guide/globalprotect-app-for-windows) or macOS, [GlobalProtect App for macOS](https://docs.paloaltonetworks.com/globalprotect/6-2/globalprotect-app-user-guide/globalprotect-app-for-mac).

After both clients are installed and running side by side and configurations from admin portals are complete, go to the system tray to check that Global Secure Access and GlobalProtect clients are enabled.

Verify configuration for Global Secure Access client.

1. Right click on the **Global Secure Access client \> Advanced Diagnostics \> Forwarding Profile** and verify that Private Access and Private DNS rules are applied to this client.
2. Navigate to **Advanced Diagnostics \> Health Check** and ensure no checks are failing.

> [!NOTE]
> For information about troubleshooting health check failures, see [Troubleshoot the Global Secure Access client: Health check - Global Secure Access \| Microsoft Learn](/entra/global-secure-access/troubleshoot-global-secure-access-client-diagnostics-health-check).

**Test traffic flow**

1. In the system tray, right-click **Global Secure Access Client** and then select **Advanced Diagnostics**. Select the **Traffic** tab and select **Start collecting**.
2. Access these websites from the browsers: `salesforce.com`, `Instagram.com`, `yelp.com`.
3. In the system tray, right-click **Global Secure Access Client** and select **Advanced Diagnostics** \> **Traffic tab**.
4. Scroll to observe that the Global Secure Access client **isn't** capturing traffic from these websites
5. Sign in to Microsoft Entra admin center and browse to **Global Secure Access** \> **Monitor** \> **Traffic logs**. Validate traffic related to these sites is missing from the Global Secure Access traffic logs.
6. Sign in to Palo Alto Networks’ Strata Cloud Manager and browse to **Incidents & Alerts** \> **Log Viewer**.
7. Validate traffic related to these sites **is** present in the Prisma Access logs.
8. Access your private application set up in Microsoft Entra Private Access. For example, access a File Share via Server Message Block (SMB).
9. Sign in to Microsoft Entra admin center and browse to **Global Secure Access** \> **Monitor** \> **Traffic logs**.
10. Validate traffic related to the File Share **is** captured in the Global Secure Access traffic logs.
11. Sign in to Palo Alto Networks’ Strata Cloud Manager and browse to **Incidents & Alerts** \> **Log Viewer**. Validate traffic related to the private application isn’t present in the logs.
12. In the system tray, right-click **Global Secure Access Client** and then select **Advanced Diagnostics**. In the **Traffic** dialog box, select **Stop collecting**.
13. Scroll to confirm the Global Secure Access client handled only private application traffic.

## Microsoft Entra Private Access with Palo Alto Prisma Access for Private Application and Internet Access

In this scenario both clients will handle traffic for separate private applications. Private applications in Microsoft Entra Private Access will be handled by Global Secure Access while private applications in Prisma Access service connections, or ZTNA connectors, will be accessed through GlobalProtect client. Internet traffic will be handled by Prisma Access.

**Microsoft Entra Private Access configuration**

For this scenario you will need to:

- [Enable Microsoft Entra Private Access forwarding profile](https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/global-secure-access/how-to-manage-private-access-profile.md#enable-the-private-access-traffic-forwarding-profile).
- Install a [Private Network Connector](/entra/global-secure-access/how-to-configure-connectors) for Microsoft Entra Private Access.
- Configure [Quick Access and set up Private DNS](/entra/global-secure-access/how-to-configure-quick-access).
- Install and configure the [Global Secure Access client for Windows](/entra/global-secure-access/how-to-install-windows-client) or [macOS](/entra/global-secure-access/how-to-install-macos-client).

**Palo Alto Networks configuration**

For this scenario you will need to perform the following in the Palo Alto Strata Cloud Manager portal.

- Set up and configure [GlobalProtect for mobile users](https://docs.paloaltonetworks.com/prisma-access/administration/prisma-access-mobile-users/mobile-users-globalprotect/set-up-globalprotect-mobile-users).
- Configure the GlobalProtect tunnel settings and app settings to work with Global Secure Access. Follow the instructions listed in the Tunnel Settings and App Settings above.
- Install the Palo Alto Networks GlobalProtect client for Windows, [GlobalProtect App for Windows](https://docs.paloaltonetworks.com/globalprotect/6-2/globalprotect-app-user-guide/globalprotect-app-for-windows) or macOS, [GlobalProtect App for macOS](https://docs.paloaltonetworks.com/globalprotect/6-2/globalprotect-app-user-guide/globalprotect-app-for-mac).

After both clients are installed and running side by side and configurations from admin portals are complete, go to the system tray to check that Global Secure Access and GlobalProtect clients are enabled.

Verify configuration for Global Secure Access client.

1. Right click on the **Global Secure Access client \> Advanced Diagnostics \> Forwarding Profile** and verify that Private Access and Private DNS rules are applied to this client.
2. Navigate to **Advanced Diagnostics \> Health Check** and ensure no checks are failing.

> [!NOTE]
> For information about troubleshooting health check failures, see [Troubleshoot the Global Secure Access client: Health check - Global Secure Access \| Microsoft Learn](/entra/global-secure-access/troubleshoot-global-secure-access-client-diagnostics-health-check).

**Test traffic flow**

1. In the system tray, right-click **Global Secure Access Client** and then select **Advanced Diagnostics**. Select the **Traffic** tab and select **Start collecting**.
2. Access these websites from the browsers: `salesforce.com`, `Instagram.com`, `yelp.com`.
3. In the system tray, right-click **Global Secure Access Client** and select **Advanced Diagnostics** \> **Traffic tab**.
4. Scroll to observe that the Global Secure Access client **isn't** capturing traffic from these websites.
5. Sign in to Microsoft Entra admin center and browse to **Global Secure Access** \> **Monitor** \> **Traffic logs**. Validate traffic related to these sites is missing from the Global Secure Access traffic logs.
6. Sign in to Palo Alto Networks’ Strata Cloud Manager and browse to **Incidents & Alerts** \> **Log Viewer**.
7. Validate traffic related to these sites **is** present in the Prisma Access logs.
8. Access your private application set up in Microsoft Entra Private Access. For example, access a File Share via Server Message Block (SMB).
9. Access your private application set up in Prisma Access through a service connection or ZTNA connector. For example, open an RDP session to a private server.
10. Sign in to Microsoft Entra admin center and browse to **Global Secure Access** \> **Monitor** \> **Traffic logs**.
11. Validate traffic related to the SMB file share private app is captured and that traffic related to the RDP session **isn’t** captured in the Global Secure Access traffic logs.
12. Sign in to Palo Alto Networks’ Strata Cloud Manager and browse to **Incidents & Alerts** \> **Log Viewer**. Validate traffic related to the private RDP session **is** present and that traffic related to the SMB file share **isn’t** in the logs.
13. In the system tray, right-click **Global Secure Access Client** and then select **Advanced Diagnostics**. In the network traffic dialog box, select **Stop collecting**.
14. Scroll to confirm the Global Secure Access client handled private application traffic for the SMB file share and didn't handle the RDP session traffic.

## Microsoft traffic with Palo Alto Prisma Access for Private Application and Internet Access

In this scenario Global Secure Access will handle all Microsoft 365 traffic. Prisma Access will handle Private applications via service connection or ZTNA connectors and Internet traffic.

**Microsoft traffic configuration**

For this scenario you will need to:

- [Enable Microsoft traffic forwarding profile](https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/global-secure-access/how-to-manage-microsoft-profile.md#enable-the-microsoft-traffic-profile).
- Install and configure the [Global Secure Access client for Windows](/entra/global-secure-access/how-to-install-windows-client) or [macOS](/entra/global-secure-access/how-to-install-macos-client).

**Palo Alto Networks configuration**

For this scenario you will need to perform the following in the Palo Alto Strata Cloud Manager portal.

- Set up and configure [GlobalProtect for mobile users](https://docs.paloaltonetworks.com/prisma-access/administration/prisma-access-mobile-users/mobile-users-globalprotect/set-up-globalprotect-mobile-users).
- Configure the GlobalProtect tunnel settings and app settings to work with Global Secure Access. Follow the instructions listed in the Tunnel Settings and App Settings above.
- Install the Palo Alto Networks GlobalProtect client for Windows, [GlobalProtect App for Windows](https://docs.paloaltonetworks.com/globalprotect/6-2/globalprotect-app-user-guide/globalprotect-app-for-windows) or macOS, [GlobalProtect App for macOS](https://docs.paloaltonetworks.com/globalprotect/6-2/globalprotect-app-user-guide/globalprotect-app-for-mac).

> [!NOTE]
> For this configuration, enable **Resolve All FQDNs Using DNS Servers Assigned by the Tunnel (Windows Only)** in the App Settings.

After both clients are installed and running side by side and configurations from admin portals are complete, go to the system tray to check that Global Secure Access and GlobalProtect clients are enabled.

Verify configuration for Global Secure Access client.

1. Right click on the **Global Secure Access client \> Advanced Diagnostics \> Forwarding Profile** and verify that Microsoft 365 rules are applied to this client.
2. Navigate to **Advanced Diagnostics \> Health Check** and ensure no checks are failing.

> [!NOTE]
> For information about troubleshooting health check failures, see [Troubleshoot the Global Secure Access client: Health check - Global Secure Access \| Microsoft Learn](/entra/global-secure-access/troubleshoot-global-secure-access-client-diagnostics-health-check).

**Test traffic flow**

1. In the system tray, right-click **Global Secure Access Client** and then select **Advanced Diagnostics**. Select the **Traffic** tab and select **Start collecting**.
2. Access these websites from the browsers: `salesforce.com`, `Instagram.com`, `yelp.com`.
3. In the system tray, right-click **Global Secure Access Client** and select **Advanced Diagnostics** \> **Traffic tab**.
4. Scroll to observe that the Global Secure Access client **isn't** capturing traffic from these websites.
5. Sign in to Microsoft Entra admin center and browse to **Global Secure Access** \> **Monitor** \> **Traffic logs**. Validate traffic related to these sites is missing from the Global Secure Access traffic logs.
6. Sign in to Palo Alto Networks’ Strata Cloud Manager and browse to **Incidents & Alerts** \> **Log Viewer**.
7. Validate traffic related to these sites **is** present in the Prisma Access logs.
8. Access your private application set up in Prisma Access through a service connection or ZTNA connector. For example, open an RDP session to a private server.
9. Sign in to Microsoft Entra admin center and browse to **Global Secure Access** \> **Monitor** \> **Traffic logs**.
10. Validate traffic related to the RDP session **isn’t** in the Global Secure Access traffic logs
11. Sign in to Palo Alto Networks’ Strata Cloud Manager and browse to **Incidents & Alerts** \> **Log Viewer**. Validate traffic related to the RDP session is present in the Prisma Access logs.
12. Access Outlook Online (`outlook.com`, `outlook.office.com`, `outlook.office365.com`), SharePoint Online (`<yourtenantdomain>.sharepoint.com`).
13. In the system tray, right-click **Global Secure Access Client** and then select **Advanced Diagnostics**. In the **Traffic** dialog box, select **Stop collecting**.
14. Scroll to confirm the Global Secure Access client handled only Microsoft 365 traffic.
15. You can also validate that the traffic is captured in the Global Secure Access traffic logs. In the Microsoft Entra admin center, navigate to **Global Secure Access** \> **Monitor** \> **Traffic logs**.
16. Validate traffic related to Outlook Online and SharePoint Online is missing from Prisma Access logs in Strata Cloud Manager **Incidents & Alerts** \> **Log Viewer**.

## Microsoft Entra Internet Access and Microsoft traffic with Palo Alto Prisma Access for Private Application Access

In this scenario Global Secure Access will handle Internet and Microsoft traffic. Prisma Access will only capture private application traffic via service connection or ZTNA connectors.

**Microsoft Entra Internet Access and Microsoft traffic configuration**

For this scenario you will need to do the following.

- [Enable Microsoft traffic forwarding profile](https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/global-secure-access/how-to-manage-microsoft-profile.md#enable-the-microsoft-traffic-profile) and [Microsoft Entra Internet Access forwarding profile](https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/global-secure-access/how-to-manage-internet-access-profile.md#prerequisites).
- Install and configure the [Global Secure Access client for Windows](/entra/global-secure-access/how-to-install-windows-client) or [macOS](/entra/global-secure-access/how-to-install-macos-client).
- Add a Microsoft Entra Internet Access traffic forwarding profile custom bypass to exclude Prisma Access service FQDN.

Add a custom bypass for Prisma Access in Global Secure Access:

1. Sign in to Microsoft Entra admin center and browse to **Global Secure Access** \> **Connect** \> **Traffic forwarding** \> **Internet access profile** \> Under **Internet access policies** \> Select “**View**”.
2. Expand **Custom Bypass** \> Select **Add rule**.
3. Leave destination type **FQDN** and in **Destination** enter `*.gpcloudservice.com`.
4. Select **Save.**

**Palo Alto Networks configuration**

For this scenario you will need to perform the following in the Palo Alto Strata Cloud Manager portal.

- Set up and configure [GlobalProtect for mobile users](https://docs.paloaltonetworks.com/prisma-access/administration/prisma-access-mobile-users/mobile-users-globalprotect/set-up-globalprotect-mobile-users).
- Configure the GlobalProtect tunnel settings and app settings to work with Global Secure Access. Follow the instructions listed in the Tunnel Settings and App Settings above.
- Install the Palo Alto Networks GlobalProtect client for Windows, [GlobalProtect App for Windows](https://docs.paloaltonetworks.com/globalprotect/6-2/globalprotect-app-user-guide/globalprotect-app-for-windows) or macOS, [GlobalProtect App for macOS](https://docs.paloaltonetworks.com/globalprotect/6-2/globalprotect-app-user-guide/globalprotect-app-for-mac).

> [!NOTE]
> For this configuration, enable **Resolve All FQDNs Using DNS Servers Assigned by the Tunnel (Windows Only)** in the App Settings.

After both clients are installed and running side by side and configurations from admin portals are complete, go to the system tray to check that Global Secure Access and GlobalProtect clients are enabled.

Verify configuration for Global Secure Access client.

1. Right click on the **Global Secure Access client \> Advanced Diagnostics \> Forwarding Profile** and verify that Microsoft 365 and Internet Access rules are applied to this client.
2. Navigate to **Advanced Diagnostics \> Health Check** and ensure no checks are failing.

> [!NOTE]
> For information about troubleshooting health check failures, see [Troubleshoot the Global Secure Access client: Health check - Global Secure Access \| Microsoft Learn](/entra/global-secure-access/troubleshoot-global-secure-access-client-diagnostics-health-check).

**Test traffic flow**

1. In the system tray, right-click **Global Secure Access Client** and then select **Advanced Diagnostics**. Select the **Traffic** tab and select **Start collecting**.
2. Access these websites from the browser: `bing.com`, `salesforce.com`, `Instagram.com`, Outlook Online (`outlook.com`, `outlook.office.com`, `outlook.office365.com`), SharePoint Online (`<yourtenantdomain>.sharepoint.com`).
3. Sign in to Microsoft Entra admin center and browse to **Global Secure Access** \> **Monitor** \> **Traffic logs**. Validate traffic related to these sites is captured in the Global Secure Access traffic logs.
4. Access your private application set up in Prisma Access through a service connection or ZTNA connector. For example, open an RDP session to a private server.
5. Sign in to Palo Alto Networks’ Strata Cloud Manager and browse to **Incidents & Alerts** \> **Log Viewer**. Validate traffic related to the RDP session is present and that traffic related to Microsoft 365 and Internet Traffic such as `Instagram.com`, Outlook Online, and SharePoint Online is missing from the Prisma Access logs.
6. In the system tray, right-click **Global Secure Access Client** and then select **Advanced Diagnostics**. In the network traffic dialog box, select **Stop collecting**.
7. Scroll to observe that the Global Secure Access client **isn't** capturing traffic from the private application. Also, observe that the Global Secure Access client **is** capturing traffic for Microsoft 365 and other internet traffic.

## Microsoft Entra Internet Access for agentic traffic with Palo Alto Prisma Access for users

Use this scenario to route traffic from supported local AI agents, such as GitHub Copilot CLI or Claude Code, through Microsoft Entra Internet Access while Palo Alto Prisma Access continues to handle user internet traffic. The Global Secure Access and GlobalProtect clients run on the same device. The Internet Access profile's **Source matching conditions** distinguish local agent traffic from user traffic, rather than relying only on the destination.

### Configure Microsoft Entra Internet Access for local agents

Configure the Internet Access profile to acquire traffic from local agents only:

1. Review the [Internet Access profile prerequisites](how-to-manage-internet-access-profile.md#prerequisites), including the required administrator role and licensing.
1. Install and configure the Global Secure Access client on supported Windows or macOS devices. For supported local agent types and client version requirements, see [How to enable agentic acquire policy](how-to-manage-internet-access-profile.md#how-to-enable-agentic-acquire-policy).
1. Follow [How to enable agentic acquire policy](how-to-manage-internet-access-profile.md#how-to-enable-agentic-acquire-policy) to enable the Internet Access profile and set **Source matching conditions** to **Agents** (**Match traffic from local agents only**). Don't select **Any**, which doesn't restrict acquisition by source.
1. Keep the Microsoft traffic forwarding profile disabled for this scenario so that it doesn't separately acquire user Microsoft 365 traffic.

Source matching doesn't replace acquisition rules. The Internet Access profile's acquisition and bypass rules still determine which destinations, ports, and protocols it acquires from local agents.

### Configure Palo Alto Prisma Access for users

Keep Prisma Access configured to handle user internet traffic:

1. Set up and configure [GlobalProtect for mobile users](https://docs.paloaltonetworks.com/prisma-access/administration/prisma-access-mobile-users/mobile-users-globalprotect/set-up-globalprotect-mobile-users) and install the GlobalProtect client on the same devices as the Global Secure Access client.
1. In Strata Cloud Manager, browse to **Workflows** > **Prisma Access Setup** > **GlobalProtect** > **GlobalProtect App** > **Tunnel Settings**. Under **Split Tunneling**, apply the Global Secure Access domain and route exclusions listed under **Tunnel Settings** in this article's prerequisites. Keep other user internet traffic routed through Prisma Access.
1. Select **Push Config**, and then select **Push**. Verify that the configuration reaches the client under **Manage** > **Operations** > **Push Status**.
1. Confirm that the GlobalProtect client is connected to Prisma Access.

### Verify agent and user traffic flow

After the updated forwarding profile reaches the device, verify that each solution handles the intended traffic:

1. In the Global Secure Access client, open **Advanced Diagnostics** and confirm that the Internet Access forwarding profile is applied and **Health Check** reports no failures.
1. On the **Traffic** tab, select **Start collecting**.
1. Use a supported local AI agent to generate internet traffic to a destination covered by the Internet Access profile's acquisition rules and not excluded by a bypass rule. Confirm that the traffic appears in Global Secure Access client diagnostics and in **Global Secure Access** > **Monitor** > **Traffic logs** in the Microsoft Entra admin center.
1. Open the same destination in a web browser. Confirm that this user traffic isn't acquired by the Global Secure Access client and appears in **Incidents & Alerts** > **Log Viewer** in Strata Cloud Manager.
1. In the Global Secure Access client **Traffic** tab, select **Stop collecting**.

## Next steps

-[What is Global Secure Access?](overview-what-is-global-secure-access.md)
