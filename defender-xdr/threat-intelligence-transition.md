---
title: Transition to the new Threat intelligence experience in Microsoft Defender - Microsoft Defender XDR | Microsoft Learn
description: Learn what changed in the Threat intelligence experience in Microsoft Defender, including navigation, search, filters, threat intelligence types, and relationships.
canonicalUrl: https://learn.microsoft.com/en-us/defender-xdr/threat-intelligence-transition
platformId: 29131e21-d840-32fe-74b3-928fdf029c05
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: noa-cafri-microsoft
ms.author: noacafri
breadcrumb_path: /defender-xdr/breadcrumb/toc.json
permissioned-type: public
feedback_system: Standard
feedback_product_url: https://techcommunity.microsoft.com/t5/microsoft-365-defender/bd-p/MicrosoftThreatProtection
ms.service: defender-xdr
ms.localizationpriority: medium
ms.collection:
- m365-security
- tier1
ms.custom: cx-ti
ms.topic: concept-article
ms.date: 2026-08-31T00:00:00Z
ai-usage: ai-assisted
document_id: 95a05e03-750e-315a-0c61-3d8789e6f843
document_version_independent_id: 95a05e03-750e-315a-0c61-3d8789e6f843
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-xdr/threat-intelligence-transition.md
site_name: Docs
depot_name: MSDN.defender-xdr
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: threat-intelligence-transition
moniker_range_name: ''
source_path: defender-xdr/threat-intelligence-transition.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-xdr/threat-intelligence-transition.md
---

# Transition to the new Threat intelligence experience in Microsoft Defender - Microsoft Defender XDR

The new Threat intelligence experience in the Microsoft Defender portal brings threat intelligence capabilities into two primary pages: **Overview** and **Intel explorer**.

If you previously used Threat Analytics, Intel management, or other Microsoft threat intelligence experiences in the Defender portal, use this article to understand the changes introduced with the new experience.

Unless otherwise described in this article, existing threat intelligence capabilities remain unchanged.

## Changes to navigation

Use **Threat intelligence** in the Microsoft Defender portal to access:

- **Overview** - Review the threats most relevant to your organization, including latest threats, high-impact threats, highest exposure threats, threat articles, and an executive summary from the Threat Intelligence Briefing Agent.
- **Intel explorer** - Search, filter, and investigate threat intelligence across supported threat intelligence types.

## Changes to search and filtering

Intel explorer provides keyword-based search across supported threat intelligence types.

Use filters such as targeted industry, targeted geography, and source to narrow the results. You can also use table-specific filters to filter supported attributes for the selected threat intelligence type.

## Changes to threat intelligence types

Some Threat Analytics profile types use different names in the new Threat intelligence experience.

| Previous Threat Analytics type | Threat intelligence type |
| --- | --- |
| Technique | Attack patterns |
| Actor | Threat actor |
| Activity | Campaign |
| Tool | Tool |
| Vulnerability | Vulnerability |
| OSINT | Report |
| Core threat | Report |

Indicators and identities continue to appear as **Indicators** and **Identities**.

## Changes to relationships

Relationship information has moved from the separate **Relationships** tab into the entity details experience. Relationships are now available directly within entity details instead of on a separate tab.