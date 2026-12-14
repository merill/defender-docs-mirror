---
title: Prioritize and manage Automated Investigations and Response (AIR) - Microsoft Defender for Office 365 | Microsoft Learn
description: Analyze investigations and approve Automated Investigation and Response (AIR) actions from the Action Center. Learn how AIR assesses threat scope and recommends remediation actions in Microsoft Defender for Office 365.
canonicalUrl: https://learn.microsoft.com/en-us/defender-office-365/step-by-step-guides/how-to-prioritize-and-manage-automated-investigations-and-response-air
platformId: 9839126f-a475-5628-eba0-123834549a72
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: OzWilderMS
ms.author: ozwilder
breadcrumb_path: /defender-office-365/breadcrumb/toc.json
permissioned-type: public
feedback_system: Standard
feedback_product_url: https://techcommunity.microsoft.com/t5/security-compliance-and-identity/ct-p/MicrosoftSecurityandCompliance
ms.service: defender-office-365
ms.localizationpriority: medium
ms.collection:
- m365-guidance-templates
- m365-security
- tier3
ms.topic: how-to
ms.date: 2026-07-02T00:00:00Z
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1016
document_id: 635b9004-5187-38e4-4356-4cd4be9eeca7
document_version_independent_id: 635b9004-5187-38e4-4356-4cd4be9eeca7
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-office-365/step-by-step-guides/how-to-prioritize-and-manage-automated-investigations-and-response-air.md
site_name: Docs
depot_name: Learn.defender-office-365
schema: Conceptual
toc_rel: ../toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: step-by-step-guides/how-to-prioritize-and-manage-automated-investigations-and-response-air
moniker_range_name: ''
source_path: defender-office-365/step-by-step-guides/how-to-prioritize-and-manage-automated-investigations-and-response-air.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-office-365/step-by-step-guides/how-to-prioritize-and-manage-automated-investigations-and-response-air.md
---

# Prioritize and manage Automated Investigations and Response (AIR) - Microsoft Defender for Office 365

Automated Investigation and Response (AIR) saves your security operations team time and effort. This article explains how to review, approve, and manage AIR actions from the Action Center in the Microsoft Defender portal.

- When alerts are triggered, automated investigation will determine the scope of impact of a threat in your organization and provide recommended remediation actions.
- Security teams can save time by leveraging AIR automation to reduce the need for manual hunting.
- These investigations can identify emails that haven't been cleaned-up by Zero-hour Auto Purge (ZAP) or other remediation.
- AIR investigations also identify mailbox configurations that may be risky or indicate a compromised mailbox.

Investigation actions (and investigations) are accessible from several points in the Microsoft Security portal: via *Incidents*, via *Alerts*, or via *Action Center*. Whether an admin uses Incidents, Alerts, or Action Center depends on the workflow the admin is pursuing.

## Why use the Action Center workflow

As automated investigations on *Email & collaboration* content results in verdicts, such as *Malicious* or *Suspicious*, certain remediation actions are created. The remediation actions suggested aren't carried out automatically. SecOps must navigate to each investigation to *approve* those suggested actions. In the *Action Center* all the pending actions are aggregated for quick approval.

## Prerequisites

- Microsoft Defender for Office 365 Plan 2 or higher (Included with E5)
- Sufficient permissions (Security reader, security operations, or security administrator, plus [Search and purge](../mdo-portal-permissions) role)

## Steps to analyze and approve AIR actions directly from the Action Center

Perform the following steps to review and approve pending AIR actions in the Action Center:

1. Navigate to [Microsoft Defender portal](https://security.microsoft.com/action-center) and sign in.
2. When the Action center loads, filter and prioritize by clicking columns to sort the actions, or press **Filters** to apply a filter such as *entity type* (for a particular URL) or action type (such as soft delete email).
3. A flyout will open once an action is clicked. The flyout appears on the right-hand side of the screen for review.
4. For more information about why an action is requested, select **Open investigation page** in the flyout to learn more about the investigation or alerts linked to the selected action. (Admins can also approve actions seen on the investigation page by selecting the *Pending Actions* tab.)
5. If you don't need more investigation details, select **Approve** to take the recommended action directly from the Action Center.
6. Reject the action, if you determine it's unnecessary.

## Check AIR history

Use the following steps to review the history of AIR actions in the Action Center:

1. Navigate to the [Microsoft Defender portal](https://security.microsoft.com) and sign in.
2. In the left-hand navigation pane, expand **Action & submissions** then click **Action Center**.
3. When the Action Center loads press the **History** tab.
4. View the history of AIR, including decisions made, source of action, and admin who made the decision, if appropriate.