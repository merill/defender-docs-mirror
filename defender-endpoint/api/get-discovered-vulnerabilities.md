---
title: Get discovered vulnerabilities - Microsoft Defender for Endpoint | Microsoft Learn
description: Retrieves a collection of discovered vulnerabilities related to a given device ID.
canonicalUrl: https://learn.microsoft.com/en-us/defender-endpoint/api/get-discovered-vulnerabilities
platformId: e9b637da-b468-7c23-1b80-f29447683a79
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: noa-cafri-microsoft
ms.author: nagarmoshe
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
document_id: 05e63888-e4de-aef9-d1a1-b58c6fefcafb
document_version_independent_id: 05e63888-e4de-aef9-d1a1-b58c6fefcafb
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-endpoint/api/get-discovered-vulnerabilities.md
site_name: Docs
depot_name: Learn.defender-endpoint
schema: Conceptual
toc_rel: ../toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: api/get-discovered-vulnerabilities
moniker_range_name: ''
source_path: defender-endpoint/api/get-discovered-vulnerabilities.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-endpoint/api/get-discovered-vulnerabilities.md
---

# Get discovered vulnerabilities - Microsoft Defender for Endpoint

## API description

Retrieves a collection of discovered vulnerabilities related to a given device ID.

## Limitations

Rate limitations for this API are 50 calls per minute and 1500 calls per hour.

If the result set is too large, this API can return **413 Request Entity Too Large**. Use the software vulnerabilities assessment export APIs to retrieve the data instead. For more information, see [Export software vulnerabilities assessment per device](get-assessment-software-vulnerabilities).

## Permissions

One of the following permissions is required to call this API. To learn more, including how to choose permissions, see [Use Microsoft Defender for Endpoint APIs](apis-intro)

| Permission type | Permission | Permission display name |
| --- | --- | --- |
| Application | Vulnerability.Read.All | 'Read Threat and Vulnerability Management vulnerability information' |
| Delegated (work or school account) | Vulnerability.Read | 'Read Threat and Vulnerability Management vulnerability information' |

## HTTP request

```http
GET /api/machines/{machineId}/vulnerabilities
```

## Request headers

| Name | Type | Description |
| --- | --- | --- |
| Authorization | String | Bearer {token}. **Required**. |

## Request body

Empty

## Response

If successful, this method returns 200 OK with the discovered vulnerability information in the body.

## Example

### Request

Here is an example of the request.

```http
GET https://api.security.microsoft.com/api/machines/ac233fa6208e1579620bf44207c4006ed7cc4501/vulnerabilities
```

### Response

Here is an example of the response.

```json
{
    "@odata.context": "https://api.security.microsoft.com/api/$metadata#Collection(Analytics.Contracts.PublicAPI.PublicVulnerabilityDto)",
    "value": [
        {
            "id": "CVE-2019-1348",
            "name": "CVE-2019-1348",
            "description": "Git could allow a remote attacker to bypass security restrictions, caused by a flaw in the --export-marks option of git fast-import. By persuading a victim to import specially-crafted content, an attacker could exploit this vulnerability to overwrite arbitrary paths.",
            "severity": "Medium",
            "cvssV3": 4.3,
            "exposedMachines": 1,
            "publishedOn": "2019-12-13T00:00:00Z",
            "updatedOn": "2019-12-13T00:00:00Z",
            "publicExploit": false,
            "exploitVerified": false,
            "exploitInKit": false,
            "exploitTypes": [],
            "exploitUris": []
        }
    ]
}
```