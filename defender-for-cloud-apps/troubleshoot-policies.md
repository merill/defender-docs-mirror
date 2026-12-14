---
title: Troubleshooting policies - Microsoft Defender for Cloud Apps | Microsoft Learn
description: This article describes the process for troubleshooting policy creation in Defender for Cloud Apps.
canonicalUrl: https://learn.microsoft.com/en-us/defender-cloud-apps/troubleshoot-policies
platformId: 0ae393e0-91ae-ebe5-c717-0b30cabe6868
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
ms.date: 2023-01-29T00:00:00Z
ms.topic: troubleshooting-general
document_id: 96404e03-dac0-0a66-e937-eed9ab1ef270
document_version_independent_id: 96404e03-dac0-0a66-e937-eed9ab1ef270
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud-apps/troubleshoot-policies.md
site_name: Docs
depot_name: Learn.defender-cloud-apps
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: troubleshoot-policies
moniker_range_name: ''
source_path: defender-for-cloud-apps/troubleshoot-policies.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud-apps/troubleshoot-policies.md
---

# Troubleshooting policies - Microsoft Defender for Cloud Apps

This article describes the process for troubleshooting policy creation in Defender for Cloud Apps.

## Troubleshooting

The following chart has the description and resolution for errors you might see for policies.

| Error | Description | Resolution |
| --- | --- | --- |
| **The policy &lt;*name*&gt; was automatically disabled due to a configuration error** | If you get this error in Microsoft Defender for Cloud Apps, it means that you need to fix the configuration of the indicated policy. When you create a Microsoft Defender for Cloud Apps policy, you often make use of other objects created within Defender for Cloud Apps or the Security and Compliance Center such as IP tags or custom sensitive types. If the IP tag or custom sensitive type you used in the policy is deleted, the policy will automatically be disabled, and you'll receive this error. This message might also indicate a more general configuration error such as a filter that is too complex. | To restore the policy, edit the policy and fix every configuration error mentioned. This error usually means you need to remove any deleted objects from the policy filters and save the policy. |