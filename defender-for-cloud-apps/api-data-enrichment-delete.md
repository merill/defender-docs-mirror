---
title: Delete IP address range - Data Enrichment API - Microsoft Defender for Cloud Apps | Microsoft Learn
description: This article describes the delete IP address range request in the Defender for Cloud Apps Data Enrichment API.
canonicalUrl: https://learn.microsoft.com/en-us/defender-cloud-apps/api-data-enrichment-delete
platformId: 518bcc18-11b0-2334-bd7f-498b98d18766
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
document_id: 4ba6de05-c320-77a5-c268-e279f13413d6
document_version_independent_id: 4ba6de05-c320-77a5-c268-e279f13413d6
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud-apps/api-data-enrichment-delete.md
site_name: Docs
depot_name: Learn.defender-cloud-apps
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: api-data-enrichment-delete
moniker_range_name: ''
source_path: defender-for-cloud-apps/api-data-enrichment-delete.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud-apps/api-data-enrichment-delete.md
---

# Delete IP address range - Data Enrichment API - Microsoft Defender for Cloud Apps

Run the DELETE request to delete an IP address range.

## HTTP request

```rest
DELETE /api/v1/subnet/<ip_range_id>/
```

## Example

### Request

Here's an example of the request.

```rest
curl -X DELETE -H "Authorization:Token <your_token_key>" "https://<tenant_id>.<tenant_region>.portal.cloudappsecurity.com/api/v1/subnet/<ip_range_id>/"
```

If you run into any problems, we're here to help. To get assistance or support for your product issue, please [open a support ticket](/en-us/defender-xdr/contact-defender-support).