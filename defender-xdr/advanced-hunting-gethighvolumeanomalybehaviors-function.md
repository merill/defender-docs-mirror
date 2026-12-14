---
title: GetHighVolumeAnomalyBehaviors() function in advanced hunting for Microsoft Defender XDR - Microsoft Defender XDR | Microsoft Learn
description: Learn how to use the GetHighVolumeAnomalyBehaviors() function to find UEBA behaviors that contain HighVolumeAnomaly insights.
canonicalUrl: https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-gethighvolumeanomalybehaviors-function
platformId: f42a4d14-a012-2840-e9c1-484debea7d8c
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
- tier3
ms.custom:
- cx-ti
- cx-ah
ms.topic: reference
ms.date: 2026-07-15T00:00:00Z
document_id: 5cce0e26-2df8-668d-a047-f67228921f1f
document_version_independent_id: 5cce0e26-2df8-668d-a047-f67228921f1f
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-xdr/advanced-hunting-gethighvolumeanomalybehaviors-function.md
site_name: Docs
depot_name: MSDN.defender-xdr
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: advanced-hunting-gethighvolumeanomalybehaviors-function
moniker_range_name: ''
source_path: defender-xdr/advanced-hunting-gethighvolumeanomalybehaviors-function.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-xdr/advanced-hunting-gethighvolumeanomalybehaviors-function.md
---

# GetHighVolumeAnomalyBehaviors() function in advanced hunting for Microsoft Defender XDR - Microsoft Defender XDR

Use the `GetHighVolumeAnomalyBehaviors()` function in [advanced hunting](advanced-hunting-overview) to return behaviors that contain at least one `HighVolumeAnomaly` insight in the `Insights` column.

A `HighVolumeAnomaly` insight indicates that an unusually high volume of activity was detected compared to the established behavioral baseline.

## Syntax

```kusto
invoke GetHighVolumeAnomalyBehaviors()
```

## Parameters

This function has no explicit parameters. Invoke it as part of a query on a tabular input that contains an `Insights` column of type `string`.

## Return value

Returns the rows from the input table that contain at least one `HighVolumeAnomaly` insight. All columns from the input table are preserved.

## Example

### Find recent behaviors with unusually high activity volume

```kusto
BehaviorInfo
| where ServiceSource == "Microsoft Sentinel"
| where TimeGenerated > ago(7d)
| invoke GetHighVolumeAnomalyBehaviors()
| project TimeGenerated, BehaviorId, Title, Insights
| order by TimeGenerated desc
```