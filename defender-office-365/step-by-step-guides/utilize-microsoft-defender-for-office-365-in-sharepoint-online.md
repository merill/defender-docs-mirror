---
title: Use Microsoft Defender for Office 365 in SharePoint and OneDrive - Microsoft Defender for Office 365 | Microsoft Learn
description: The steps to ensure that you can use, and get the value from, Microsoft Defender for Office 365 in SharePoint and OneDrive.
canonicalUrl: https://learn.microsoft.com/en-us/defender-office-365/step-by-step-guides/utilize-microsoft-defender-for-office-365-in-sharepoint-online
platformId: 46fccbd7-0937-bb96-b2d3-093b17e8bd0b
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: MSFTBen
ms.author: benharri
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
ms.date: 2026-06-12T00:00:00Z
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1014
document_id: f94a097b-529f-0831-f832-034f2b5e802c
document_version_independent_id: f94a097b-529f-0831-f832-034f2b5e802c
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-office-365/step-by-step-guides/utilize-microsoft-defender-for-office-365-in-sharepoint-online.md
site_name: Docs
depot_name: Learn.defender-office-365
schema: Conceptual
toc_rel: ../toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: step-by-step-guides/utilize-microsoft-defender-for-office-365-in-sharepoint-online
moniker_range_name: ''
source_path: defender-office-365/step-by-step-guides/utilize-microsoft-defender-for-office-365-in-sharepoint-online.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-office-365/step-by-step-guides/utilize-microsoft-defender-for-office-365-in-sharepoint-online.md
---

# Use Microsoft Defender for Office 365 in SharePoint and OneDrive - Microsoft Defender for Office 365

SharePoint in Microsoft 365 is a widely used user collaboration and file storage tool. The following steps help reduce the attack surface area in SharePoint and that help keep this collaboration tool in your organization secure. However, it's important to note there's a balance to strike between security and productivity, and not all these steps might be relevant for your organizational risk profile. Take a look, test, and maintain that balance.

## Prerequisites

- Microsoft Defender for Office 365 Plan 1
- Sufficient permissions (SharePoint administrator/security administrator)
- Microsoft SharePoint (part of Microsoft 365)
- [SharePoint Online Management Shell](/en-us/powershell/sharepoint/sharepoint-online/connect-sharepoint-online) installed and configured
- Five to 10 minutes to perform these steps

## Turn on Microsoft Defender for Office 365 in SharePoint

If you're licensed for Microsoft Defender for Office 365 **(free 90-day evaluation available at aka.ms/trymdo)**, you can ensure seamless protection from zero day malware and time of click protection within Microsoft Teams.

To learn more, read [Step 1: Use the Microsoft Defender portal to turn on Safe Attachments for SharePoint, OneDrive, and Microsoft Teams](../safe-attachments-for-spo-odfb-teams-configure#step-1-use-the-microsoft-defender-portal-to-turn-on-safe-attachments-for-sharepoint-onedrive-and-microsoft-teams).

1. Sign in to the [security center's safe attachments configuration page](https://security.microsoft.com/safeattachmentv2).
2. Select **Global settings**.
3. Ensure that **Turn on Defender for Office 365 for SharePoint, OneDrive, and Microsoft Teams** is set to **on**.
4. Select **Save**.

## Stop infected file downloads from SharePoint

By default, users can't open, move, copy, or share malicious files that are detected by Safe Attachments for SharePoint, OneDrive, and Microsoft Teams. However, the *Download* option is still available and should be *disabled*.

To learn more, read [Step 2: (*Recommended*) Use SharePoint Online PowerShell to prevent users from downloading malicious files](../safe-attachments-for-spo-odfb-teams-configure#step-2-recommended-use-sharepoint-online-powershell-to-prevent-users-from-downloading-malicious-files).

1. Open and connect to [SharePoint Online PowerShell](/en-us/powershell/sharepoint/sharepoint-online/connect-sharepoint-online).
2. Run the following command: **Set-SPOTenant -DisallowInfectedFileDownload $true**.