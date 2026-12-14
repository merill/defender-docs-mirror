---
title: Manage and monitor your ASR rules deployment - Microsoft Defender for Endpoint | Microsoft Learn
description: Learn how to manage and monitor your attack surface reduction (ASR) rules deployment, including reviewing reports and troubleshooting false positives.
canonicalUrl: https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-deployment-operationalize
platformId: 55681e93-7d6a-a969-c35d-0c326973aa61
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: ericlaw1979
ms.author: ericlaw
breadcrumb_path: /defender-endpoint/breadcrumb/toc.json
feedback_system: Standard
permissioned-type: public
feedback_product_url: https://techcommunity.microsoft.com/t5/security-compliance-and-identity/ct-p/MicrosoftSecurityandCompliance
ms.reviewer: sugamar, yongrhee
ms.service: defender-endpoint
ms.subservice: asr
ms.localizationpriority: medium
ms.custom: asr, msecd-doc-authoring-1014
ms.topic: how-to
ms.collection:
- m365-security
- m365solution-asr-rules
- highpri
- tier1
- mde-asr
ms.date: 2026-06-16T00:00:00Z
ai-usage: ai-assisted
document_id: 468f0a03-efd9-0789-b733-ba4e6295cc43
document_version_independent_id: 468f0a03-efd9-0789-b733-ba4e6295cc43
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-endpoint/attack-surface-reduction-rules-deployment-operationalize.md
site_name: Docs
depot_name: Learn.defender-endpoint
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: attack-surface-reduction-rules-deployment-operationalize
moniker_range_name: ''
source_path: defender-endpoint/attack-surface-reduction-rules-deployment-operationalize.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-endpoint/attack-surface-reduction-rules-deployment-operationalize.md
---

# Manage and monitor your ASR rules deployment - Microsoft Defender for Endpoint

This article is part of the [Attack surface reduction rules deployment guide](attack-surface-reduction-rules-deployment).

After you deploy attack surface reduction (ASR) rules, monitor reports regularly and troubleshoot rule behavior to maintain protection and reduce false positives. This article describes how to review ASR rule reports and respond to ASR rules-related activity.

## Keep up with ASR rule reports and data

Any threat protection solution produces some false positives (legitimate files identified as threats) and false negatives (threats that aren't detected). For more information, see [Address false positives/negatives in Microsoft Defender for Endpoint](defender-endpoint-false-positives-negatives).

Consistent, regular review of ASR rule reports and data is important to maintain your deployment and keep up with emerging threats. Schedule reviews of ASR rule events at a frequency that keeps pace with reported events. Depending on the size of your organization, reviews might be hourly, daily, or continuously.

For more information, see [Monitor attack surface reduction (ASR) rule activity](attack-surface-reduction-rules-monitor).

## Troubleshoot ASR rules

To troubleshoot ASR rules, see [Troubleshoot attack surface reduction rules](troubleshoot-asr).