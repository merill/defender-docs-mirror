---
title: Create IP address range - Data Enrichment API - Microsoft Defender for Cloud Apps | Microsoft Learn
description: This article describes the create IP address range request in the Defender for Cloud Apps Data Enrichment API.
canonicalUrl: https://learn.microsoft.com/en-us/defender-cloud-apps/api-data-enrichment-create
platformId: 6fdbf3d6-9ad2-9b26-aab5-c974dff05e57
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
document_id: dce0487a-4aee-f3dc-ec86-5d4ac27fcf91
document_version_independent_id: dce0487a-4aee-f3dc-ec86-5d4ac27fcf91
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud-apps/api-data-enrichment-create.md
site_name: Docs
depot_name: Learn.defender-cloud-apps
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: api-data-enrichment-create
moniker_range_name: ''
source_path: defender-for-cloud-apps/api-data-enrichment-create.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud-apps/api-data-enrichment-create.md
---

# Create IP address range - Data Enrichment API - Microsoft Defender for Cloud Apps

Run the POST request to add a new IP address range.

## HTTP request

```rest
POST /api/v1/subnet/create_rule/
```

## Request BODY parameters

| Parameter | Description |
| --- | --- |
| name | The unique name of the range |
| category | The ID of the range category. Providing a category helps you easily recognize activities from interesting IP addresses. Possible values include:**1**: Corporate**2**: Administrative**3**: Risky**4**: VPN**5**: Cloud provider**6**: Other |
| subnets | An array of masks as strings (IPv4 / IPv6) |
| organization (Optional) | The registered ISP |
| tags (Optional) | An array of new or existing objects including the tag name, ID, description, name template, and tenant ID |

## Example

### Request

Here's an example of the request.

```rest
curl -XPOST -H "Authorization:Token <your_token_key>" -H "Content-Type: application/json" "https://<tenant_id>.<tenant_region>.portal.cloudappsecurity.com/api/v1/subnet/create_rule/" -d '{
  "name":"range name",
  "category":5,
  "organization":"Microsoft",
  "subnets":[
    "192.168.1.0/24",
    "192.168.2.0/16"
  ],
  "tags":[
    "existing tag"
  ]
}'
```

### Response

Returns the ID of the new range as a string.

If you run into any problems, we're here to help. To get assistance or support for your product issue, please [open a support ticket](/en-us/defender-xdr/contact-defender-support).