---
title: Delete Indicator API. - Microsoft Defender for Endpoint | Microsoft Learn
description: Learn how to use the Delete Indicator API to delete an Indicator entity by ID in Microsoft Defender for Endpoint.
canonicalUrl: https://learn.microsoft.com/en-us/defender-endpoint/api/delete-ti-indicator-by-id
platformId: f64f8cab-582a-2eff-7961-0d5e45903d19
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: noa-cafri-microsoft
ms.author: noacafri
breadcrumb_path: /defender-endpoint/breadcrumb/toc.json
feedback_system: Standard
permissioned-type: public
feedback_product_url: https://techcommunity.microsoft.com/t5/security-compliance-and-identity/ct-p/MicrosoftSecurityandCompliance
ms.service: defender-endpoint
ms.localizationpriority: medium
ms.collection:
- m365-security
- tier3
- must-keep
ms.topic: reference
ms.subservice: reference
ms.custom: api
ms.date: 2025-12-11T00:00:00Z
document_id: 6aaa2a43-4b31-1803-301c-1a0ae4968f2b
document_version_independent_id: 6aaa2a43-4b31-1803-301c-1a0ae4968f2b
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-endpoint/api/delete-ti-indicator-by-id.md
site_name: Docs
depot_name: Learn.defender-endpoint
schema: Conceptual
toc_rel: ../toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: api/delete-ti-indicator-by-id
moniker_range_name: ''
source_path: defender-endpoint/api/delete-ti-indicator-by-id.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-endpoint/api/delete-ti-indicator-by-id.md
---

# Delete Indicator API. - Microsoft Defender for Endpoint

## API description

Deletes an [Indicator](ti-indicator) entity by ID.

## Limitations

Rate limitations for this API are 100 calls per minute and 1,500 calls per hour.

## Permissions

One of the following permissions is required to call this API. To learn more, including how to choose permissions, see [Get started](apis-intro).

| Permission type | Permission | Permission display name |
| --- | --- | --- |
| Application | Ti.ReadWrite.All | 'Read and write Indicators' |

## HTTP request

```http
Delete https://api.security.microsoft.com/api/indicators/{id}
```

## Request headers

| Name | Type | Description |
| --- | --- | --- |
| Authorization | String | Bearer {token}. **Required**. |

## Request body

Empty

## Response

If Indicator exists and deleted successfully - 204 OK without content.

If Indicator with the specified ID wasn't found - 404 Not Found.

## Example

### Request

Here's an example of the request.

```http
DELETE https://api.security.microsoft.com/api/indicators/995
```