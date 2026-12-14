---
title: Fetch - Activities API - Microsoft Defender for Cloud Apps | Microsoft Learn
description: This article describes the fetch request in the Defender for Cloud Apps Activities API.
canonicalUrl: https://learn.microsoft.com/en-us/defender-cloud-apps/api-activities-fetch
platformId: 03de7c44-301d-ceaa-717a-42af1b23004e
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
ms.topic: reference
document_id: 502777bf-63dd-5042-2f8d-5e872ecbd472
document_version_independent_id: 502777bf-63dd-5042-2f8d-5e872ecbd472
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud-apps/api-activities-fetch.md
site_name: Docs
depot_name: Learn.defender-cloud-apps
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: api-activities-fetch
moniker_range_name: ''
source_path: defender-for-cloud-apps/api-activities-fetch.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud-apps/api-activities-fetch.md
---

# Fetch - Activities API - Microsoft Defender for Cloud Apps

Run the GET request to fetch the activity matching the specified primary key.

## HTTP request

```rest
GET /api/v1/activities/<pk>/
```

## Request URL parameters

| Parameter | Description |
| --- | --- |
| pk | The ID of the activity |

## Example

### Request

Here's an example of the request.

```rest
curl -XGET -H "Authorization:Token <your_token_key>" "https://<tenant_id>.<tenant_region>.portal.cloudappsecurity.com/api/v1/activities/<pk>/"
```

### Response

Returns the specified activity in JSON format.

```json
{
  // activity record
}
```

If you run into any problems, we're here to help. To get assistance or support for your product issue, [open a support ticket](/en-us/defender-xdr/contact-defender-support).