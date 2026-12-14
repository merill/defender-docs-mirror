---
title: Fetch - Files API - Microsoft Defender for Cloud Apps | Microsoft Learn
description: This article describes the fetch request in the Defender for Cloud Apps Files API.
canonicalUrl: https://learn.microsoft.com/en-us/defender-cloud-apps/api-files-fetch
platformId: 90eee7ad-6c41-cada-eb5a-218f32e5318a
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
document_id: 74f9c625-9819-7876-727f-2c10212420ca
document_version_independent_id: 74f9c625-9819-7876-727f-2c10212420ca
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud-apps/api-files-fetch.md
site_name: Docs
depot_name: Learn.defender-cloud-apps
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: api-files-fetch
moniker_range_name: ''
source_path: defender-for-cloud-apps/api-files-fetch.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud-apps/api-files-fetch.md
---

# Fetch - Files API - Microsoft Defender for Cloud Apps

Note

- This API is not available for Microsoft 365 Cloud App Security.

Run the GET request to fetch the file matching the specified primary key.

## HTTP request

```rest
GET /api/v1/files/<pk>/
```

## Request URL parameters

| Parameter | Description |
| --- | --- |
| pk | The ID of the file |

## Example

### Request

Here is an example of the request.

```rest
curl -XPOST -H "Authorization:Token <your_token_key>" "https://<tenant_id>.<tenant_region>.portal.cloudappsecurity.com/api/v1/files/<pk>/"
```

### Response

Returns the specified file.

If you run into any problems, we're here to help. To get assistance or support for your product issue, please [open a support ticket](/en-us/defender-xdr/contact-defender-support).