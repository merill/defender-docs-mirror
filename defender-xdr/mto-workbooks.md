---
title: Use Microsoft Sentinel workbooks in multitenant management - Microsoft Defender XDR | Microsoft Learn
description: Find and open Microsoft Sentinel workbooks across multiple tenants from a combined list in Microsoft Defender multitenant management.
canonicalUrl: https://learn.microsoft.com/en-us/defender-xdr/mto-workbooks
platformId: b4adb025-8f12-c723-8279-fc73b765914d
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: SimOulSab
ms.author: soulisabag
breadcrumb_path: /defender-xdr/breadcrumb/toc.json
permissioned-type: public
feedback_system: Standard
feedback_product_url: https://techcommunity.microsoft.com/t5/microsoft-365-defender/bd-p/MicrosoftThreatProtection
ms.service: defender-xdr
ms.reviewer: tbeerthuis
ms.collection:
- m365-security
- highpri
- tier1
- usx-security
ms.topic: how-to
ms.date: 2026-12-22T00:00:00Z
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1033
document_id: fbda474c-9f81-92e8-90e4-560ef38cb189
document_version_independent_id: fbda474c-9f81-92e8-90e4-560ef38cb189
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-xdr/mto-workbooks.md
site_name: Docs
depot_name: MSDN.defender-xdr
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: mto-workbooks
moniker_range_name: ''
source_path: defender-xdr/mto-workbooks.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-xdr/mto-workbooks.md
---

# Use Microsoft Sentinel workbooks in multitenant management - Microsoft Defender XDR

Microsoft Sentinel lets you manage and view workbooks across multiple tenants from one page. This article shows how to find a workbook in the combined list and open it in the Microsoft Defender portal for the corresponding tenant. Before you begin, review the prerequisites for tenant access and workbook availability.

## Prerequisites

Before using Workbooks in multitenant management, ensure you have the following prerequisites:

- Access to Microsoft Sentinel on the Defender portal. ​
- Access to more than one tenant using B2B/GDAP.
- For the workbook aggregated view, at least one workbook must be available on one or more target tenants.

## Access a workbook​

Follow these steps to open the Workbooks page in the multitenant portal.

1. In the left-hand navigation pane, select **Microsoft Sentinel** &gt; **Workbooks**. This page shows a combined list of all workbooks across your tenants.

    ![Screenshot of Workbooks homepage.](media/mto-workbooks/access-workbook.png)
2. Use the search bar to find specific workbooks. Filter or browse through multiple pages of workbooks as needed.
3. Select the desired workbook from the list.
4. Select **View saved workbook** to open it in the Defender portal for the corresponding tenant.

    ![Screenshot of View saved workbook option.](media/mto-workbooks/view-workbook.png)

## Workbook limitations in multitenant management

Note the following limits for Workbooks in multitenant management:

- You can't edit or create workbooks from the Workbooks page. ​
- Workbook templates don't appear in the combined view.