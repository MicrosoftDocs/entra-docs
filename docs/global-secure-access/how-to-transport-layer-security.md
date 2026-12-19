---
title: Configure Transport Layer Security Inspection Policies
description: Learn how to configure a Transport Layer Security inspection policy and assign it to users in your organization.
ms.topic: how-to 
ms.reviewer: teresayao
ms.date: 12/18/2026
ai-usage: ai-assisted
#customer intent: As a Global Secure Access administrator, I want to configure a context-aware Transport Layer Security inspection policy and assign the policy to users in my organization.   
---

# Configure Transport Layer Security inspection policies
Transport Layer Security (TLS) inspection in Microsoft Entra Internet Access lets you decrypt and inspect encrypted traffic at service edge locations. This feature lets Global Secure Access apply advanced security controls like threat detection, content filtering, and granular access policies. These access policies help protect against threats that might be hidden in encrypted communications.
This article explains how to create a context-aware Transport Layer Security inspection policy and assign it to users in your organization.

## Prerequisites   
To complete the steps in this process, you must have the following prerequisites in place:      
- An active, enabled certificate authority. Configure either a [Microsoft-managed certificate](how-to-transport-layer-security-settings-managed-certificate.md) or [your own certificate](how-to-transport-layer-security-settings.md).
- Test devices or virtual machines running Windows that are either Microsoft Entra joined or hybrid joined to your organization's Microsoft Entra ID.  
- A trial license for Microsoft Entra Internet Access.  
- [Global Secure Access prerequisites](how-to-configure-web-content-filtering.md) 

## Create a context-aware TLS inspection policy
To create a context-aware Transport Layer Security inspection policy and assign it to users in your organization, complete the following steps:
### Step 1: Global Secure Access admin: create a TLS inspection policy
To create a TLS inspection policy:
1. In the Microsoft Entra admin center, go to **Secure** > **TLS inspection policies** > **Create policy**.
:::image type="content" source="media/how-to-transport-layer-security/create-tls-inspection-policy.png" alt-text="Screenshot of the Create a TLS inspection policy screen open to the Basics tab.":::
The **Default action** specifies what to do if no rules match. The default setting is **Inspect**.
1.  Select **Next** > **Add rule**. On the **Rules** page, you can define a custom rule by specifying an **FQDN** or selecting a **Web category**.
:::image type="content" source="media/how-to-transport-layer-security/add-rule.png" alt-text="Screenshot of the Create a TLS inspection policy screen open to the Rules tab.":::

1. To complete the policy configuration, go to **Save** > **Next** > **Submit**. Note a system rule has been auto created to exclude destinations that do not work with TLS inspection. An editable recommended bypass rule is automatically created to exclude Education, Finance, Government, and Health & Medicine categories. 
1. To review rules, including the auto-created rules, select a policy and then go to **Edit** > **Rules**.
:::image type="content" source="media/how-to-transport-layer-security/edit-policy-rules.png" alt-text="Screenshot of the Edit a TLS inspection policy screen open to the Rules tab.":::

### Step 2: Global Secure Access admin: link the TLS inspection policy to a security profile
Link the TLS inspection policy to a security profile. 

Before you enable TLS inspection on user traffic, make sure your organization has established and communicated TLS policy to end users. This step helps maintain transparency and supports compliance with privacy and consent requirements.

You can link the TLS policy to a security profile in two ways:
#### Option 1: Link the TLS policy to the baseline profile for all users   
With this method, the baseline profile policy is evaluated last and applies to all user traffic.   
1. In the Microsoft Entra admin center, navigate to **Secure** > **Security profiles**.   
1. Switch to the **Baseline profile** tab.
1. Select **Edit profile**.
1. In the **Link policies** view, select **+ Link a policy** > **Existing TLS inspection policy**.
1. In the Link a TLS inspection policy view, choose a TLS policy and assign it a priority.   
1. Select **Add**.   
:::image type="content" source="media/how-to-transport-layer-security/security-profile-baseline.png" alt-text="Screenshot of the Edit Baseline profile screen showing a list of policy names and their priorities.":::   

#### Option 2: Link the TLS policy to a security profile for specific users or groups
Alternatively, add a TLS policy to a security profile and link it to a [Conditional Access policy](how-to-configure-web-content-filtering.md#create-and-link-conditional-access-policy) for a specific user or group.
:::image type="content" source="media/how-to-transport-layer-security/conditional-access-group-assignment.png" alt-text="Screenshot of the new Conditional Access policy form with all fields completed with sample information.":::   

### Step 4: Test the configuration

Ensure your devices trust the root certificate used to break and inspect TLS traffic. You can use Intune to [deploy the trusted certificate](/intune/intune-service/protect/certificates-trusted-root#to-create-a-trusted-certificate-profile) to your managed Windows devices.

To test the configuration:

1. Make sure the end user device has the root certificate installed in the Trusted Root Certification Authorities folder.
:::image type="content" source="media/how-to-transport-layer-security/trusted-store.png" alt-text="Screenshot of the Trusted Root Certification Authorities folder.":::   

1. Set up the Global Secure Access client:
    - Disable secure DNS and built-in DNS.  
    - Acquire and block QUIC traffic with cloud firewall because TLS inspection doesn't inspect QUIC. HTTP applications that support fallback can use HTTP/2 or HTTP/1.1 over TCP; applications without fallback might lose connectivity. Known client issues can also cause QUIC failures on some platforms even when traffic is allowed, but don't rely on these failures to enforce inspection. See [Control QUIC traffic on UDP port 443](how-to-configure-cloud-firewall-clients.md#control-quic-traffic-on-udp-port-443).
    - Make sure Internet Access Traffic Forwarding is enabled.   
1. Open a browser on a client device and test various websites. Inspect the certificate information and confirm the Global Secure Access certificate.
:::image type="content" source="media/how-to-transport-layer-security/certificate-viewer.png" alt-text="Screenshot of the Certificate Viewer with the Global Secure Access certificate highlighted.":::    

## Disable TLS inspection
To disable TLS inspection:
1. Remove the policy link from the security profile:   
    1. Browse to **Global Secure Access** > **Secure** > **Security profiles**.   
    1. Switch to the **Baseline profile** tab.   
    1. Select **Edit profile**.   
    1. Select the **Link policies** view.
    1. Select the **Delete** icon for the policy you're disabling.
    1. Select **Delete** to confirm.
1. Remove the TLS inspection policy:
    1. Browse to **Global Secure Access** > **Secure** > **TLS inspection policies**.
    1. Select **Actions**.
    1. Select **Delete**.   
1. Remove the TLS inspection policy certificate:
    1. Switch to the **TLS inspection settings** tab.
    1. Select **Actions**.
    1. Select **Delete**.      

## Related content
- [Configure TLS inspection with a Microsoft-managed certificate](how-to-transport-layer-security-settings-managed-certificate.md)
- [Configure TLS inspection with your own certificate](how-to-transport-layer-security-settings.md)
* [Create a TLS certificates using ADCS](scripts/powershell-active-directory-certificate-service.md)
* [Create a TLS certificate using OpenSSL](scripts/powershell-open-secure-sockets-layer.md) 
* [What is Transport Layer Security inspection?](concept-transport-layer-security.md)
* [Frequently asked questions for Transport Layer Security inspection](faq-transport-layer-security.yml)
* [Troubleshoot Transport Layer Security inspection issues](troubleshoot-transport-layer-security.md)
