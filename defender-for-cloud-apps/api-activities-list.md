---
title: List - Activities API - Microsoft Defender for Cloud Apps | Microsoft Learn
description: This article describes the list request in the Defender for Cloud Apps Activities API.
canonicalUrl: https://learn.microsoft.com/en-us/defender-cloud-apps/api-activities-list
platformId: b1cccc3c-04be-4df8-8454-ab2d5e7fa641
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
document_id: 42099d78-ff87-9922-5c76-a3c1047d905e
document_version_independent_id: 42099d78-ff87-9922-5c76-a3c1047d905e
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud-apps/api-activities-list.md
site_name: Docs
depot_name: Learn.defender-cloud-apps
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: api-activities-list
moniker_range_name: ''
source_path: defender-for-cloud-apps/api-activities-list.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud-apps/api-activities-list.md
---

# List - Activities API - Microsoft Defender for Cloud Apps

Run the GET or POST request to fetch a list of activities matching the specified filters.

## HTTP request

```rest
GET /api/v1/activities/
```

```rest
POST /api/v1/activities/
```

## Request BODY parameters

| Parameter | Description |
| --- | --- |
| filters | Filter objects with all the search filters for the request, for more details see [activity filters](api-activities#filters) |
| sortDirection | The sorting direction. Possible values are: `asc` and `desc` |
| sortField | Fields used to sort activities. Possible values are: - **date**: The date when then the activity happened<br>- **created**: The [timestamp](api-introduction#timestamps) when the activity was saved |
| skip | Skips the specified number of records |
| limit | Maximum number of records returned by the request |

## Example

### Request

Here's an example of the request.

```rest
curl -XPOST -H "Authorization:Token <your_token_key>" -H "Content-Type: application/json" "https://<tenant_id>.<tenant_region>.portal.cloudappsecurity.com/api/v1/activities/" -d '{
  "filters": {
    // some filters
  },
  "skip": 5,
  "limit": 10
  ...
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

If you run into any problems, we're here to help. To get assistance or support for your product issue, please [open a support ticket](/en-us/defender-xdr/contact-defender-support).