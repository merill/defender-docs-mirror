---
title: Mark as unread - Alerts API - Microsoft Defender for Cloud Apps | Microsoft Learn
description: This article describes the mark as unread request in the Defender for Cloud Apps Alerts API.
canonicalUrl: https://learn.microsoft.com/en-us/defender-cloud-apps/api-alerts-mark-unread
platformId: 6d0510af-0ac2-1e1d-683e-587c58850580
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
document_id: 1cec8ee8-0146-3d1e-3a3d-63269f8c1d14
document_version_independent_id: 1cec8ee8-0146-3d1e-3a3d-63269f8c1d14
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud-apps/api-alerts-mark-unread.md
site_name: Docs
depot_name: Learn.defender-cloud-apps
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: api-alerts-mark-unread
moniker_range_name: ''
source_path: defender-for-cloud-apps/api-alerts-mark-unread.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud-apps/api-alerts-mark-unread.md
---

# Mark as unread - Alerts API - Microsoft Defender for Cloud Apps

Run the POST request to mark the alert matching the specified primary key as unread.

## HTTP request

```rest
POST /api/v1/alerts/<pk>/unread/
```

## Request URL parameters

| Parameter | Description |
| --- | --- |
| pk | The ID of the alert |

## Example

### Request

Here's an example of the request.

```rest
curl -XPOST -H "Authorization:Token <your_token_key>" -H "Content-Type: application/json" "https://<tenant_id>.<tenant_region>.portal.cloudappsecurity.com/api/v1/alerts/<pk>/unread/"
```

If you run into any problems, we're here to help. To get assistance or support for your product issue, please [open a support ticket](/en-us/defender-xdr/contact-defender-support).