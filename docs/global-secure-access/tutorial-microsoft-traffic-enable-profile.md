---
title: 'Tutorial: Enable the Microsoft 365 traffic profile'
description: Learn how to enable the Microsoft traffic profile in Global Secure Access, assign users, install the client, and verify traffic forwarding.
ms.topic: tutorial
ms.date: 06/22/2026
ms.subservice: entra-internet-access
ms.reviewer: jebley
ai-usage: ai-assisted
ms.custom: sfi-image-nochange
---

# Tutorial: Enable the Microsoft 365 traffic profile

The Microsoft 365 traffic forwarding profile routes supported Microsoft 365 and Microsoft Entra ID traffic through Global Secure Access. Enabling this profile helps you apply controls such as source IP restoration, compliant network checks, and universal tenant restrictions to Microsoft traffic.

In this tutorial, you learn how to:

> [!div class="checklist"]
> - Enable the Microsoft 365 traffic forwarding profile.
> - Assign users and groups to the profile.
> - Install the Global Secure Access client on a Windows device.
> - Verify that the traffic forwarding profile is configured.

## Key concepts

Traffic forwarding profiles tell the Global Secure Access client which traffic to capture and route through Microsoft's security service edge (SSE).

| Profile | Traffic type | Purpose |
| --- | --- | --- |
| Microsoft 365 traffic | Microsoft 365 and Microsoft Entra ID services | Optimized routing for supported Microsoft services, universal tenant restrictions, and compliant network checks. |
| Private Access | Internal corporate resources | Zero Trust access to private resources without requiring a legacy VPN. |
| Internet Access | All other internet traffic | Web filtering, threat protection, and Transport Layer Security (TLS) inspection. |

When you enable the Microsoft 365 traffic forwarding profile, the Global Secure Access client acquires supported Microsoft traffic and forwards it to Microsoft's SSE proxy. Microsoft traffic is never routed through the Internet Access profile. 

## Step 1: Enable the Microsoft 365 traffic profile

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com/) as a Global Secure Access Administrator and Application Administrator.
1. Browse to **Global Secure Access** > **Connect** > **Traffic forwarding**.
1. If the banner **Traffic Forwarding Profiles v2 is here** is visible, select **Switch to v2** then click **Okay** to confirm.

    :::image type="content" source="media/tutorial-microsoft-traffic/traffic-forwarding-profile-v2.png" alt-text="Screenshot of the Traffic Forwarding Profiles v2 banner with Switch to v2 highlighted." lightbox="media/tutorial-microsoft-traffic/traffic-forwarding-profile-v2.png":::

1. Select **Microsoft 365 traffic forwarding profile**.
1. Set **Status** to **Enable** and click **Save**.

    :::image type="content" source="media/tutorial-microsoft-traffic/microsoft-365-forwarding-profile-v2.png" alt-text="Screenshot of the Traffic forwarding page with the enabled Microsoft 365 traffic forwarding profile highlighted." lightbox="media/tutorial-microsoft-traffic/microsoft-365-forwarding-profile-v2.png":::

## Step 2: Assign users and groups

The Microsoft 365 traffic forwarding profile must be assigned to users before it takes effect. You need the Application Administrator role to assign the traffic profile to selected users and groups. You can assign the profile to all users or scope it to specific users and groups for a phased rollout or proof-of-concept testing.

1. Continuing on the **Edit Microsoft 365 traffic forwarding profile** page, select **Assignments**.
1. Next to **User and device assignments**, select **View**.
1. Select **Selected users and devices** then click **Okay**.
1. Select **0 users, 0 groups, 0 devices assigned**.
1. Search for and select the users or groups you want to include, then click **Select**.
1. Click **Save**.

Microsoft 365 traffic is now forwarded from client devices to Microsoft's SSE proxy for users who have the Global Secure Access client installed and are assigned to the Microsoft 365 traffic forwarding profile.

## Step 3: Install the Global Secure Access client

1. Download the Global Secure Access client for Windows 11.

    - For standard Windows 11 devices, use the [Global Secure Access Windows client](https://aka.ms/GlobalSecureAccess-Windows).
    - For Arm-based Windows 11 devices, use the [Global Secure Access Windows client for Arm](https://aka.ms/GlobalSecureAccess-WindowsOnArm).

1. Select the downloaded file and complete the wizard to install the Global Secure Access client.
1. After installation is complete, verify that the Global Secure Access client icon appears in the Windows system tray.

    :::image type="content" source="media/tutorial-microsoft-traffic/global-secure-access-tray-icon.png" alt-text="Screenshot that shows the Global Secure Access client icon in the Windows system tray." lightbox="media/tutorial-microsoft-traffic/global-secure-access-tray-icon.png":::

## Step 4: Verify results

1. Right-click the Global Secure Access icon in the Windows system tray and select **Advanced Diagnostics**.
1. Select **Forwarding profile**.
1. Verify that the Microsoft Entra rules and Microsoft 365 rules are present.
1. Optionally, review the **Health check** tab results.

:::image type="content" source="media/tutorial-microsoft-traffic/global-secure-access-client-forwarding-profile-rules.png" alt-text="Screenshot that shows Microsoft 365 rules and Entra rules in the Global Secure Access client forwarding profile." lightbox="media/tutorial-microsoft-traffic/global-secure-access-client-forwarding-profile-rules.png":::

The Global Secure Access client automatically checks for traffic forwarding profile updates every five minutes. You can see the date and time of the last check next to the **Forwarding profile last checked** field on the **Forwarding profile** tab. If you don't see the results you expect, wait five minutes and then select **Refresh**.

## Review Microsoft 365 traffic policies

The Microsoft traffic profile includes the following policy groups:

- Exchange Online
- Skype for Business Online and Microsoft Teams
- SharePoint Online and OneDrive for Business
- Microsoft 365 Common and Office Online

To view the traffic acquisition rules:
1. Navigate to **Global Secure Access** > **Connect** > **Traffic forwarding** > select **Microsoft 365 traffic forwarding profile**.
1. Select **Acquisition rules**.

The policy groups are listed with a checkbox that indicates whether the policy group is enabled. Expand a policy group to view the IP addresses and FQDNs included in the group.

:::image type="content" source="media/tutorial-microsoft-traffic/microsoft-traffic-policies.png" alt-text="Screenshot that shows the Microsoft traffic profile policy groups." lightbox="media/tutorial-microsoft-traffic/microsoft-traffic-policies.png":::

The following example shows the Exchange Online policy group expanded with its rules.

:::image type="content" source="media/tutorial-microsoft-traffic/exchange-online-rules.png" alt-text="Screenshot that shows Exchange Online rules in the Microsoft traffic profile." lightbox="media/tutorial-microsoft-traffic/exchange-online-rules.png":::

## What you learned

In this exercise, you accomplished the following tasks:

- **Enabled the Microsoft 365 traffic forwarding profile:** You activated the Global Secure Access client's ability to acquire supported Microsoft 365 traffic.
- **Scoped the deployment:** You assigned the profile to pilot users or groups.
- **Installed the client:** You prepared a Windows device to acquire Microsoft traffic.
- **Verified the profile:** You confirmed that Microsoft 365 traffic forwarding rules are present on the client.

## Next step

> [!div class="nextstepaction"]
> [Enable source IP restoration](tutorial-microsoft-traffic-source-ip-restoration.md)
