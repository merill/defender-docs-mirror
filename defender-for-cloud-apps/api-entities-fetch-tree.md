---
title: Fetch entity tree - Entities API - Microsoft Defender for Cloud Apps | Microsoft Learn
description: This article describes the fetch entity tree request in the Defender for Cloud Apps Entities API.
canonicalUrl: https://learn.microsoft.com/en-us/defender-cloud-apps/api-entities-fetch-tree
platformId: 90815f27-9c34-4396-7205-42430c5e3eb5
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
document_id: 31597716-ae05-8784-a7ab-54170c3ec2e0
document_version_independent_id: 31597716-ae05-8784-a7ab-54170c3ec2e0
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud-apps/api-entities-fetch-tree.md
site_name: Docs
depot_name: Learn.defender-cloud-apps
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: api-entities-fetch-tree
moniker_range_name: ''
source_path: defender-for-cloud-apps/api-entities-fetch-tree.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud-apps/api-entities-fetch-tree.md
---

# Fetch entity tree - Entities API - Microsoft Defender for Cloud Apps

Note

This request is not available for Microsoft 365 Cloud App Security.

Run the GET request to fetch all entities related to the entity matching the specified primary key. If the entity is a user, fetches all accounts associated with the user. If the entity is an account, fetches the entity's parent and siblings.

## HTTP request

```rest
GET /api/v1/entities/<pk>/retrieve_tree/
```

## Request URL parameters

| Parameter | Description |
| --- | --- |
| pk | The ID of the entity |

## Example

### Request

Here is an example of the request.

```rest
curl -XGET -H "Authorization:Token <your_token_key>" "https://<tenant_id>.<tenant_region>.portal.cloudappsecurity.com/api/v1/entities/<pk>/retrieve_tree/"
```

### Response

Returns the specified entity tree in JSON format.

```json
{
  // entity tree record
}
```

If you run into any problems, we're here to help. To get assistance or support for your product issue, please [open a support ticket](/en-us/defender-xdr/contact-defender-support).