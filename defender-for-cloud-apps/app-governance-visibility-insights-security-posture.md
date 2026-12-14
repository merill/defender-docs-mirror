---
title: Determine your OAuth app security posture with app governance - Microsoft Defender for Cloud Apps | Microsoft Learn
description: Determine your app security posture with app governance in Microsoft Defender XDR with Microsoft Defender for Cloud Apps.
canonicalUrl: https://learn.microsoft.com/en-us/defender-cloud-apps/app-governance-visibility-insights-security-posture
platformId: af8e90cb-594c-d8c7-a222-0f524e1323fd
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
feedback_system: Standard
feedback_product_url: https://docs.microsoft.com/cloud-app-security/support-and-ts
breadcrumb_path: /defender-cloud-apps/breadcrumb/toc.json
author: anandd512
ms.author: andeshpande
ms.collection: M365-security-compliance
ms.service: defender-for-cloud-apps
ms.suite: ems
ms.date: 2026-09-28T00:00:00Z
ms.topic: concept-article
ms.reviewer: shragar
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1016
document_id: f50a505b-4331-25c5-2bfc-70a70e7a5ae1
document_version_independent_id: f50a505b-4331-25c5-2bfc-70a70e7a5ae1
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud-apps/app-governance-visibility-insights-security-posture.md
site_name: Docs
depot_name: Learn.defender-cloud-apps
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: app-governance-visibility-insights-security-posture
moniker_range_name: ''
source_path: defender-for-cloud-apps/app-governance-visibility-insights-security-posture.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud-apps/app-governance-visibility-insights-security-posture.md
---

# Determine your OAuth app security posture with app governance - Microsoft Defender for Cloud Apps

The cards on the **App governance &gt; Overview** page show security posture data.

The **Overview** page shows the following details:

| Apps / incidents | Details shown | Use this data to... |
| --- | --- | --- |
| **Microsoft Entra ID connected OAuth apps** | - How many apps are in your tenant  - How many apps are unused in the last 90 days  - How many apps might be overprivileged  - How many apps are highly privileged  - How many apps have a high risk score | Determine the level of risk to your organization from unused, overprivileged, highly privileged, and high-risk apps. |
| **For incidents** | - How many active incidents your tenant has - How many are based on app governance detections (**Threat incidents**)  - How many are based on app policies you have in place (**Policy incidents**) - The 10 latest incidents | Determine how quickly incidents are being generated and the relative number of detected and policy-based incidents. |

For example:

![Screenshot showing relative number of detected and policy-based incidents.](media/incidents-summary1.png)

![Screenshot showing top alerts.](media/app-governance-visibility-insights-compliance-posture/top-alerts.png)

## Data usage cards

Data usage cards show the following types of information:

- **Total data accessed by apps** in the tenant through Microsoft Graph and EWS APIs over the current month and previous three calendar months. (Currently includes emails, files, and chat and channel messages read and written by apps that access Microsoft 365 using Microsoft Graph and EWS APIs)
- **Data usage over the current month and previous three calendar months**, broken down by resource type. (Currently includes emails, files, and chat and channel messages read and written by apps that access Microsoft 365 using Microsoft Graph and EWS APIs)

For example:

![Screenshot showing total data accessed by apps.](media/app-governance-visibility-insights-compliance-posture/data-usage-chart.png)

## Apps that access data on Microsoft 365

For apps that access data on Microsoft 365, cards show the number of apps that have accessed data on SharePoint, OneDrive, Exchange Online, or Teams using Microsoft Graph and EWS APIs in the last 30 days.

For example:

![Screenshot showing apps that have accessed data on SharePoint, OneDrive, Exchange Online, or Teams in the last 30 days.](media/app-governance-visibility-insights-compliance-posture/apps-accessed-m365-services-chart.png)

## Sensitivity labels accessed

For sensitivity labeling data, cards show the number apps that have accessed content with sensitivity labels on SharePoint, OneDrive, Exchange Online or Teams using Microsoft Graph and EWS APIs in the last 30 days.

For example:

The number of apps that have accessed content with sensitivity labels.

![Screenshot showing the number of apps that have accessed content with sensitivity labels.](media/sensitive-data-accessed-chart1.png)