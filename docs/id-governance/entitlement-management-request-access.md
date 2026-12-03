---
title: Request an access package - entitlement management
description: Learn how to use the My Access portal to request access to an access package in Microsoft Entra entitlement management.
editor: mamtakumar
ms.subservice: entitlement-management
ms.topic: how-to
ms.date: 12/02/2026
ms.reviewer: mamkumar
#Customer Intent: As a user, I want to request access to an access package using the My Access portal so that I can get access to the resources I need.
---
# Request access to an access package in entitlement management

With entitlement management, an access package enables a one-time setup of resources and policies that automatically administers access for the life of the access package. 

An access package manager can configure policies to require approval for users to have access to access packages. A user that needs access to an access package can submit a request to get access. This article describes how to submit an access request.

## Sign in to the My Access portal

The first step is to sign in to the My Access portal where you can request access to an access package.

**Prerequisite role:** No role required, but the user must be in scope of the access package. 

1. If you're going to be working with another organization, look for an email or a message from the project or business manager you're working with. The email should include a link to the access package you need access to. The link starts with `myaccess`, includes a directory hint, and ends with an access package ID. For US Government, the domain might be `https://myaccess.microsoft.us` instead. Open the link.
 
    `https://myaccess.microsoft.com/@<directory_hint>#/access-packages/<access_package_id>`
    > [!NOTE]
    > When signing into My Access via your directory hint link, you're required to reauthenticate with your sign-in credentials.

1. If you know the resource in your organization that you need access to, then you can launch My Access at `https://myaccess.microsoft.com` or, for US Government, `https://myaccess.microsoft.us`, so you can search for and request the acecss package with that resource.

1. Sign in to the My Access portal.

    Be sure you use your organizational (work or school) account. If you're unsure, check with your project or business manager.

## Request an access package

Once you find the access package in the My Access portal, you can submit a request for either yourself, a direct employee, or an agent.

**Prerequisite role:** No role required, but the user must be in scope of the access package.

1. Find the access package in the list. If you didn't receive a link for a specific access package, you can search by typing a search string. You can search by name, description, or resources.
 
1. To request access, you can either select the row or select **Request**.

1. On the Request details pane, select whether or not you're requesting the access package for yourself, or a direct employee, or an agent.
    :::image type="content" source="media/entitlement-management-request-behalf/manager-request-package.png" alt-text="Screenshot of manager requesting package.":::
1. Review the details of the access package, then select **Continue**.

1. You might have to answer questions and provide business justification for your request. If there are questions that you need to answer, type in your responses in the fields.

1. If the **Business justification** box is displayed, type a justification for needing access.

1. Set the **Request for specific period?** toggle to request access to the access package for a set duration of time:

    1. If the person or agent receiving access will need it indefinitely, set the **Request for specific period?** toggle to **No**.

    1. If the person or agent receiving access will only need access for a certain time period, set the **Request for specific period?** toggle to **Yes**. Then, specify the start date and end date for access.

        ![My Access portal - Request access](./media/entitlement-management-shared/my-access-request-access.png)

1. When finished, select **Submit request** to submit your request.

1. Select **Request history** to see a list of your requests and the status.

    If the access package requires approval, the request is now in a pending approval state.

### Select a policy

If you request access to an access package that has multiple policies that apply, you might be asked to select a policy. For example, an access package manager might configure an access package with two policies for two groups of employees. The first policy might allow access for 60 days and require approval. The second policy might allow access for two days and not require approval. If you encounter this scenario, you must select the policy you want to use.

![My Access portal - Request access - multiple policies](./media/entitlement-management-request-access/my-access-multiple-policies.png)

### Fill out requestor information

You can request access to an access package that requires business justification and extra requestor information before granting you access to the access package. Fill out all the requestor information required to access the access package.

![My Access portal - Request access](./media/entitlement-management-shared/my-access-request-access.png)

If you're a manager requesting access on behalf of an employee, keep in mind that you're filling out the requestor information section on behalf of the employee, as well:

:::image type="content" source="media/entitlement-management-request-behalf/manager-request-questions.png" alt-text="Screenshot of manager requesting question.":::

For more information on this process, see: [Request access packages on-behalf-of other users  (Preview)](entitlement-management-request-behalf.md)

> [!NOTE]
> You might notice that some of the additional requestor information has pre-populated values. This generally occurs if your account already has attribute information set, either from a previous request or other process. These values can be editable or not depending on the settings of the policy selected.

## Request an extension

If the access package policy allows extensions, you can request an extension only during the 14 days before your access package assignment expires. You can't request an extension earlier than this.

## Resubmit a request

When you request access to an access package, your request might be denied or your request might expire if approvers don't respond in time. If you need access, you can try again and resubmit your request. The following procedure explains how to resubmit an access request:

**Prerequisite role:** None, other than being an authorized user in the tenant

1. Sign in to the **My Access** portal.

1. Select **Request history** from the navigation menu to the left.

1. Find the access package for which you're resubmitting a request.

1. Select the check mark to select the access package.

1. Select the blue **View** link of the selected access package.
    
    ![Select access package and view link](./media/entitlement-management-request-access/resubmit-request-select-request-and-view.png)

    A pane opens with the request history for the access package.
    
    ![Select resubmit button](./media/entitlement-management-request-access/resubmit-request-select-resubmit.png)

1. Select the **Resubmit** button at the bottom of the pane.

## Cancel a request

If you submit an access request and the request is still in the **pending approval** state, you can cancel the request.

**Prerequisite role:** Requestor

1. In the My Access portal, select **Request history** to see a list of your requests and the status.

1. Select the **View** link for the request you want to cancel.

1. If the request is still in the **pending approval** state, you can select **Cancel request** to cancel the request.

    ![My Access portal - Cancel request](./media/entitlement-management-request-access/my-access-cancel-request.png)

1. Select **Request history** to confirm the request was canceled.

## View approver information for pending requests

If the access package is configured to display approver details, you can view who your approver is for any pending requests.

**Prerequisite role:** Requestor

1. In the My Access portal, select **Request history** to see a list of your requests and the status.

1. Select the **View** link for the request that is pending approval. 

1. In the request details pane, select **Details** under pending approval. The approver information will be displayed if the access package policy allows it.   

## Next steps

- [Approve or deny access requests](entitlement-management-request-approve.md)
- [Request process and email notifications](entitlement-management-process.md)
