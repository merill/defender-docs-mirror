---
title: GetAnomalousBehaviorsAbout() function in advanced hunting for Microsoft Defender XDR - Microsoft Defender XDR | Microsoft Learn
description: Learn how to use the GetAnomalousBehaviorsAbout() function to find UEBA behavior insights that match multiple entity or context criteria.
canonicalUrl: https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-getanomalousbehaviorsabout-function
platformId: 99dc29d0-b6b4-c8d0-bc5e-4a2c06d11fd3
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
document_id: 2b88223e-d264-5001-fcaa-324d547b0797
document_version_independent_id: 2b88223e-d264-5001-fcaa-324d547b0797
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-xdr/advanced-hunting-getanomalousbehaviorsabout-function.md
site_name: Docs
depot_name: MSDN.defender-xdr
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: advanced-hunting-getanomalousbehaviorsabout-function
moniker_range_name: ''
source_path: defender-xdr/advanced-hunting-getanomalousbehaviorsabout-function.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-xdr/advanced-hunting-getanomalousbehaviorsabout-function.md
---

# GetAnomalousBehaviorsAbout() function in advanced hunting for Microsoft Defender XDR - Microsoft Defender XDR

Use the `GetAnomalousBehaviorsAbout()` function in [advanced hunting](advanced-hunting-overview) to return behaviors whose insights match multiple entity or contextual criteria.

The function searches the `About` array of each insight. All supplied filters must be satisfied within the same insight for the behavior to be returned.

The function supports up to three filter objects.

## Syntax

```kusto
invoke GetAnomalousBehaviorsAbout(filters)
```

## Parameters

- **filters**—Required. A `dynamic` JSON array containing one to three filter objects.

Each filter object supports the following properties:

| Property | Required | Description |
| --- | --- | --- |
| `Kind` | Yes | The exact entity or context type to match, such as `Account`, `Country`, `IP`, `Host`, or `ISP`. |
| `Value` | No | The exact value to match for the specified `Kind`. Omit `Value` or specify an empty string to match any value of that `Kind`. |

All filter objects use AND logic. A behavior is returned only when every filter is matched within the same insight's `About` array.

Invoke the function as part of a query on a tabular input that contains an `Insights` column of type `string`.

## Return value

Returns the rows from the input table containing at least one insight whose `About` array satisfies all specified filter criteria. All columns from the input table are preserved.

## Examples

### Find insights involving a specific account and any country

```kusto
BehaviorInfo
| where ServiceSource == "Microsoft Sentinel"
| invoke GetAnomalousBehaviorsAbout(
    dynamic([
        {
            "Kind": "Account",
            "Value": "jsmith@contoso.com"
        },
        {
            "Kind": "Country"
        }
    ])
)
| project TimeGenerated, BehaviorId, Title, Insights
| order by TimeGenerated desc
```

### Find insights involving an exact country, account, and IP address

```kusto
BehaviorInfo
| where ServiceSource == "Microsoft Sentinel"
| invoke GetAnomalousBehaviorsAbout(
    dynamic([
        {
            "Kind": "Country",
            "Value": "Brazil"
        },
        {
            "Kind": "Account",
            "Value": "jsmith@contoso.com"
        },
        {
            "Kind": "IP",
            "Value": "1.2.3.4"
        }
    ])
)
| project TimeGenerated, BehaviorId, Title, Insights
```