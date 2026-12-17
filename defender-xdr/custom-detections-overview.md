---
title: Overview of custom detections in Microsoft Defender XDR - Microsoft Defender XDR | Microsoft Learn
description: Use advanced hunting in Microsoft Defender XDR to create custom detections, generate alerts, and configure automated response or protection actions.
canonicalUrl: https://learn.microsoft.com/en-us/defender-xdr/custom-detections-overview
platformId: 47f92d5e-b9a8-e087-71bc-ec14ad9329e6
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: yohasson
ms.author: yohasson
breadcrumb_path: /defender-xdr/breadcrumb/toc.json
permissioned-type: public
feedback_system: Standard
feedback_product_url: https://techcommunity.microsoft.com/t5/microsoft-365-defender/bd-p/MicrosoftThreatProtection
ms.service: defender-xdr
ms.subservice: adv-hunting
ms.localizationpriority: medium
ms.collection:
- m365-security
- tier2
ms.custom:
- msecd-doc-authoring-1032
- cx-ti
- cx-ah
ms.topic: overview
ms.date: 2026-12-01T00:00:00Z
ai-usage: ai-assisted
document_id: d3bc7958-4828-b13c-3471-db4afa9eef15
document_version_independent_id: d3bc7958-4828-b13c-3471-db4afa9eef15
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-xdr/custom-detections-overview.md
site_name: Docs
depot_name: MSDN.defender-xdr
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: custom-detections-overview
moniker_range_name: ''
source_path: defender-xdr/custom-detections-overview.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-xdr/custom-detections-overview.md
---

# Overview of custom detections in Microsoft Defender XDR - Microsoft Defender XDR

With custom detections, you can proactively monitor for and respond to various events and system states, including suspected breach activity and misconfigured endpoints. Custom detections are customizable detection rules that automatically trigger alerts and response actions.

Custom detections work with [advanced hunting](advanced-hunting-overview), which provides a powerful, flexible query language that covers a broad set of event and system information from your network. You can set them to run at regular intervals, generating alerts and taking response actions whenever there are matches. You can create custom detection rules from the advanced hunting query editor or directly from the custom detection rules list.

Custom detections provide:

- Alerts for rule-based detections built from advanced hunting queries
- Automatic response actions, including [attack disruption](automatic-attack-disruption) and [predictive shielding](shield-predict-threats) for high-confidence detections.

Optimizing your queries in custom detection rules is important in avoiding time-outs and ensuring efficiency. There are several resources available that provide guidance on optimizing your queries in [Advanced hunting query best practices](advanced-hunting-best-practices).

## Manage custom detections as code (Preview)

You can manage custom detection rules as code in a GitHub or Azure DevOps repository using the Microsoft Security BICEP extension. Deploy custom detections through Microsoft Sentinel Repositories for automatic sync, or use BICEP CLI for custom pipelines. For more information, see [Deploy custom detection rules as code](/en-us/azure/sentinel/ci-cd-custom-content#deploy-custom-detection-rules-as-code-preview).