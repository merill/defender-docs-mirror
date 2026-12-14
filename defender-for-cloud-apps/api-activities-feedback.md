---
title: Feedback - Activities API - Microsoft Defender for Cloud Apps | Microsoft Learn
description: This article describes the feedback request in the Defender for Cloud Apps Activities API.
canonicalUrl: https://learn.microsoft.com/en-us/defender-cloud-apps/api-activities-feedback
platformId: 8d1954eb-670a-8421-fec3-e586096be9b0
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
document_id: 7633c431-ae1b-c20d-198a-40d8b761d445
document_version_independent_id: 7633c431-ae1b-c20d-198a-40d8b761d445
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud-apps/api-activities-feedback.md
site_name: Docs
depot_name: Learn.defender-cloud-apps
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: api-activities-feedback
moniker_range_name: ''
source_path: defender-for-cloud-apps/api-activities-feedback.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud-apps/api-activities-feedback.md
---

# Feedback - Activities API - Microsoft Defender for Cloud Apps

Run the POST request to send feedback about the activity matching the specified primary key.

## HTTP request

```rest
POST /api/v1/activities/<pk>/feedback
```

## Request URL parameters

| Parameter | Description |
| --- | --- |
| pk | The ID of the activity |

## Request BODY parameters

| Parameter | Description |
| --- | --- |
| feedback | The feedback for the activity |

## Example

### Request

Here's an example of the request.

```rest
curl -XPOST -H "Authorization:Token <your_token_key>"  -H "Content-Type: application/json" "https://<tenant_id>.<tenant_region>.portal.cloudappsecurity.com/api/v1/activities/<pk>/feedback" -d '{
  "feedbackValue": "0",
  "feedbackText": "Irrelevant",
  "allowContact": false,
  "contactEmail": "some.contact.address"
}'
```

### Response

Returns a list of activities in JSON format.

```json
{
  "total": 5 // approximate number of records
  "hasNext": true // whether there is more data to show or not.
  "data": [
    // returned records
  ]
}
```

If you run into any problems, we're here to help. To get assistance or support for your product issue, please [open a support ticket](/en-us/defender-xdr/contact-defender-support)