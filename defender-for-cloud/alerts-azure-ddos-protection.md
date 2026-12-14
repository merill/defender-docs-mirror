---
title: Alerts for Azure DDoS Protection - Microsoft Defender for Cloud | Microsoft Learn
description: This article lists the security alerts for Azure DDoS Protection visible in Microsoft Defender for Cloud.
canonicalUrl: https://learn.microsoft.com/en-us/azure/defender-for-cloud/alerts-azure-ddos-protection
platformId: 03203420-3a03-9ad8-5ebc-32070cf6c093
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
breadcrumb_path: /azure/breadcrumb/defender-for-cloud/toc.json
feedback_help_link_url: https://techcommunity.microsoft.com/t5/microsoft-defender-for-cloud/bd-p/MicrosoftDefenderCloud
feedback_help_link_type: ask-the-community
permissioned-type: public
feedback_product_url: ''
adobe-target: true
author: noa-cafri-microsoft
ms.author: noacafri
ms.service: defender-for-cloud
ms.topic: reference
ms.custom: linux-related-content
ms.date: 2024-06-03T00:00:00Z
ai-usage: ai-assisted
document_id: e7816008-d020-7b75-787a-b47393d275de
document_version_independent_id: fade3463-16fe-bb7b-90eb-a781b606bc5d
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud/alerts-azure-ddos-protection.md
site_name: Docs
depot_name: Learn.defender-for-cloud
schema: Conceptual
toc_rel: toc.json
feedback_system: None
asset_id: defender-for-cloud/alerts-azure-ddos-protection
moniker_range_name: ''
source_path: defender-for-cloud/alerts-azure-ddos-protection.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud/alerts-azure-ddos-protection.md
---

# Alerts for Azure DDoS Protection - Microsoft Defender for Cloud

This article lists the security alerts you might get for Azure DDoS Protection from Microsoft Defender for Cloud and any Microsoft Defender plans you enabled. The alerts shown in your environment depend on the resources and services you're protecting, and your customized configuration.

Note

Some of the recently added alerts powered by Microsoft Defender Threat Intelligence and Microsoft Defender for Endpoint might be undocumented.

[Learn how to respond to these alerts](manage-respond-alerts).

[Learn how to export alerts](continuous-export).

Note

Alerts from different sources might take different amounts of time to appear. For example, alerts that require analysis of network traffic might take longer to appear than alerts related to suspicious processes running on virtual machines.

## Azure DDoS Protection alerts

[Further details and notes](other-threat-protections#azure-ddos)

### **DDoS Attack detected for Public IP**

(NETWORK\_DDOS\_DETECTED)

**Description**: DDoS Attack detected for Public IP (IP address) and being mitigated.

**[MITRE tactics](alerts-reference#mitre-attck-tactics)**: Probing

**Severity**: High

### **DDoS Attack mitigated for Public IP**

(NETWORK\_DDOS\_MITIGATED)

**Description**: DDoS Attack mitigated for Public IP (IP address).

**[MITRE tactics](alerts-reference#mitre-attck-tactics)**: Probing

**Severity**: Low

Note

For alerts that are in preview: The [Azure Preview Supplemental Terms](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) include additional legal terms that apply to Azure features that are in beta, preview, or otherwise not yet released into general availability.