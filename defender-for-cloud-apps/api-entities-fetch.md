---
title: Fetch - Entities API - Microsoft Defender for Cloud Apps | Microsoft Learn
description: This article describes the fetch request in the Defender for Cloud Apps Entities API.
canonicalUrl: https://learn.microsoft.com/en-us/defender-cloud-apps/api-entities-fetch
platformId: b55185d7-735d-73d4-f2ed-2436a0722684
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
document_id: 37f130b6-a455-a6d9-093b-ded5f5ff22c1
document_version_independent_id: 37f130b6-a455-a6d9-093b-ded5f5ff22c1
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud-apps/api-entities-fetch.md
site_name: Docs
depot_name: Learn.defender-cloud-apps
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: api-entities-fetch
moniker_range_name: ''
source_path: defender-for-cloud-apps/api-entities-fetch.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud-apps/api-entities-fetch.md
---

# Fetch - Entities API - Microsoft Defender for Cloud Apps

Note

This request is not available for Microsoft 365 Cloud App Security.

Run the GET request to fetch the entity matching the specified primary key.

## HTTP request

```rest
GET /api/v1/entities/<pk>/
```

## Request URL parameters

| Parameter | Description |
| --- | --- |
| pk | A dictionary with the entity ID, SaaS, and instance details encoded as a base64 string. For example: `{"id":"00aa00aa-bb11-cc22-dd33-44ee44ee44ee","saas":11161,"inst":0}` encoded as a base64 string. |

## Example

### Request

Here's an example of the request.

```rest
curl -XPOST -H "Authorization:Token <your_token_key>" "https://<tenant_id>.<tenant_region>.portal.cloudappsecurity.com/api/v1/entities/<pk>/"
```

### Response

Returns the specified entity in JSON format.

```json
{
  // entity record
}
```

If you run into any problems, we're here to help. To get assistance or support for your product issue, please [open a support ticket](/en-us/defender-xdr/contact-defender-support).