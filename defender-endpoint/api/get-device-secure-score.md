---
title: Get the device secure score - Microsoft Defender for Endpoint | Microsoft Learn
description: Retrieves the organizational device secure score.
canonicalUrl: https://learn.microsoft.com/en-us/defender-endpoint/api/get-device-secure-score
platformId: 0b3bc258-d33d-112a-5089-7096519b5f4a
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
ms.date: 2025-11-13T00:00:00Z
document_id: 1467c9f4-fff7-3d19-b7ea-2b61f2607cc9
document_version_independent_id: 1467c9f4-fff7-3d19-b7ea-2b61f2607cc9
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-endpoint/api/get-device-secure-score.md
site_name: Docs
depot_name: Learn.defender-endpoint
schema: Conceptual
toc_rel: ../toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: api/get-device-secure-score
moniker_range_name: ''
source_path: defender-endpoint/api/get-device-secure-score.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-endpoint/api/get-device-secure-score.md
---

# Get the device secure score - Microsoft Defender for Endpoint

Retrieves your [Microsoft Secure Score for Devices](/en-us/defender-vulnerability-management/tvm-microsoft-secure-score-devices). A higher Microsoft Secure Score for Devices means your endpoints are more resilient from cybersecurity threat attacks.

## Permissions

One of the following permissions is required to call this API. To learn more, including how to choose permissions, see [Use Microsoft Defender for Endpoint APIs](apis-intro) for details.

| Permission type | Permission | Permission display name |
| --- | --- | --- |
| Application | Score.Read.All | 'Read Threat and Vulnerability Management score' |
| Delegated (work or school account) | Score.Read | 'Read Threat and Vulnerability Management score' |

## HTTP request

```http
GET /api/configurationScore
```

## Request headers

| Name | Type | Description |
| --- | --- | --- |
| Authorization | String | Bearer {token}. **Required**. |

## Request body

Empty

## Response

If successful, this method returns 200 OK, with the device secure score data in the response body.

## Example

### Request example

Here is an example of the request.

```http
GET https://api.security.microsoft.com/api/configurationScore
```

### Response example

Here's an example of the shortned response list.

```json
{
    "@odata.context": "https://api.security.microsoft.com/api/$metadata#ConfigurationScore/$entity",
    "time": "2019-12-03T09:15:58.1665846Z",
    "score": 340
}
```