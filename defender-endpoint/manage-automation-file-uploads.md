---
title: Manage automation file uploads - Microsoft Defender for Endpoint | Microsoft Learn
description: Enable content analysis and specify file and email attachment extensions to automatically upload for cloud inspection during automated investigation in Microsoft Defender for Endpoint.
canonicalUrl: https://learn.microsoft.com/en-us/defender-endpoint/manage-automation-file-uploads
platformId: 7d142342-3c81-45c1-0832-72633c415055
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: noa-cafri-microsoft
ms.author: noacafri
breadcrumb_path: /defender-endpoint/breadcrumb/toc.json
feedback_system: Standard
permissioned-type: public
feedback_product_url: https://techcommunity.microsoft.com/t5/security-compliance-and-identity/ct-p/MicrosoftSecurityandCompliance
ms.service: defender-endpoint
ms.localizationpriority: medium
ms.collection:
- m365-security
- tier2
ms.topic: how-to
ms.date: 2026-07-02T00:00:00Z
ms.custom: sfi-ga-nochange, msecd-doc-authoring-1016
ai-usage: ai-assisted
document_id: 8e26b469-f704-3347-6a29-89216a0d2f0b
document_version_independent_id: 8e26b469-f704-3347-6a29-89216a0d2f0b
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-endpoint/manage-automation-file-uploads.md
site_name: Docs
depot_name: Learn.defender-endpoint
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: manage-automation-file-uploads
moniker_range_name: ''
source_path: defender-endpoint/manage-automation-file-uploads.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-endpoint/manage-automation-file-uploads.md
---

# Manage automation file uploads - Microsoft Defender for Endpoint

Enable the content analysis capability so that certain files and email attachments can automatically be uploaded to the cloud for additional inspection in Automated investigation.

Microsoft uses cloud-based file inspection mechanisms to inspect and analyze files.

Identify the files and email attachments by specifying the file extension names and email attachment extension names.

For example, if you add *exe* and *bat* as file or attachment extension names, then all files or attachments with those extensions will automatically be sent to the cloud for additional inspection during Automated investigation.

Note

Microsoft securely stores the files submitted for a six-month period. Files are promptly deleted after six months.

## Add file extension names and attachment extension names

Use the following steps to add file extension names and attachment extension names for automated investigation.

Important

Microsoft recommends that you use roles with the fewest permissions. This helps improve security for your organization. Global Administrator is a highly privileged role that should be limited to emergency scenarios when you can't use an existing role.

1. Sign in to the [Microsoft Defender portal](https://go.microsoft.com/fwlink/p/?linkid=2077139) using an account with the Security administrator or Global administrator role assigned.
2. In the navigation pane, select **Settings** &gt; **Endpoints** &gt; **Rules** &gt; **Automation uploads**.
3. Toggle **Content analysis** between **On** and **Off**.
4. Configure the following extension names and separate extension names with a comma:

    - **File extension names** - Suspicious files except email attachments will be submitted for additional inspection

Note

By default, several extension names are automatically filled. One of them is ***double quotes (")***, which includes files that don't have any file extensions at all.