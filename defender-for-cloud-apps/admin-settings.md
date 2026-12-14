---
title: Configure admin notifications - Microsoft Defender for Cloud Apps | Microsoft Learn
description: Configure admin notification settings in Defender for Cloud Apps to control whether administrators receive email alerts for policy violations.
canonicalUrl: https://learn.microsoft.com/en-us/defender-cloud-apps/admin-settings
platformId: f4e6f39d-978e-82db-d7f8-40c6d7b66d14
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
feedback_system: Standard
feedback_product_url: https://docs.microsoft.com/cloud-app-security/support-and-ts
breadcrumb_path: /defender-cloud-apps/breadcrumb/toc.json
author: Mravela
ms.author: mravela
ms.collection: M365-security-compliance
ms.service: defender-for-cloud-apps
ms.suite: ems
ms.reviewer: ngoldbart
ms.date: 2026-06-16T00:00:00Z
ms.topic: how-to
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1014
document_id: f99e2fc0-f675-999e-118d-ea9f9141cc5c
document_version_independent_id: f99e2fc0-f675-999e-118d-ea9f9141cc5c
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud-apps/admin-settings.md
site_name: Docs
depot_name: Learn.defender-cloud-apps
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: admin-settings
moniker_range_name: ''
source_path: defender-for-cloud-apps/admin-settings.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud-apps/admin-settings.md
---

# Configure admin notifications - Microsoft Defender for Cloud Apps

Microsoft Defender for Cloud Apps allows you to customize admin email notification settings. As an administrator, you can configure which policy violation alerts trigger email notifications and set the minimum severity level for those notifications. Email notifications are sent to the email alias associated with your administrator account. Notifications aren't sent for Microsoft Entra IPC events.

## Customize admin email notification settings

Use the following steps to customize your admin email notification settings in the Microsoft Defender Portal:

1. In the Microsoft Defender Portal, select **Settings**. Then choose **Cloud Apps**.
2. Under **My account**, select **My email notifications**.
3. In the **My email notifications** page, set the email notification preferences for emails you receive from the system. You can set the severity that determines which alerts and violations you want to receive emails. The severity is set per policy. When violations are triggered, you receive email notification depending on the setting here and the Severity setting in the policy that was violated. Emails are sent to the alias associated with the administrator user account you used to sign in to Defender for Cloud Apps.

    Note

    - Notifications are not sent for Microsoft Entra IPC events.

    ![Screenshot of the email notification settings page showing severity and notification preference options.](media/notification-settings.png)
4. When you're done, select **Save**.