---
title: Stop and quarantine file API - Microsoft Defender for Endpoint | Microsoft Learn
description: Learn how to stop running a file on a device and delete the file in Microsoft Defender for Endpoint. See an example.
canonicalUrl: https://learn.microsoft.com/en-us/defender-endpoint/api/stop-and-quarantine-file
platformId: d72d6e67-4a63-875d-49ea-2751def753fb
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
document_id: 36c7215b-8496-2ca1-5c0e-3af4c246e367
document_version_independent_id: 36c7215b-8496-2ca1-5c0e-3af4c246e367
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-endpoint/api/stop-and-quarantine-file.md
site_name: Docs
depot_name: Learn.defender-endpoint
schema: Conceptual
toc_rel: ../toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: api/stop-and-quarantine-file
moniker_range_name: ''
source_path: defender-endpoint/api/stop-and-quarantine-file.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-endpoint/api/stop-and-quarantine-file.md
---

# Stop and quarantine file API - Microsoft Defender for Endpoint

## API description

Stop execution of a file on a device and delete it.

## Limitations

- Rate limitations for this API are 100 calls per minute and 1500 calls per hour.

You can only take this action if:

- The device you're taking the action on is running Windows 10, version 1703 or later, or Windows 11
- The file does not belong to trusted third-party publishers or is not signed by Microsoft
- Microsoft Defender Antivirus must at least be running on Passive mode. For more information, see: [Microsoft Defender Antivirus compatibility](../microsoft-defender-antivirus-compatibility).

## Permissions

When obtaining a token using user credentials:

- The user needs to have at least the following role permission: 'Active remediation actions'. For more information, see: [Create and manage roles](../user-roles).
- The user needs to have access to the device, based on device group settings. For more information, see: [Create and manage device groups](../machine-groups).

One of the following permissions is required to call this API. To learn more, including how to choose permissions, see [Use Microsoft Defender for Endpoint APIs](apis-intro)

| Permission type | Permission | Permission display name |
| --- | --- | --- |
| Application | Machine.StopAndQuarantine | 'Stop And Quarantine' |
| Application | Machine.ReadWrite.All | 'Read and write all machine information' |
| Delegated (work or school account) | Machine.StopAndQuarantine | 'Stop And Quarantine' |

## HTTP request

```http
POST https://api.security.microsoft.com/api/machines/{id}/StopAndQuarantineFile
```

## Request headers

| Name | Type | Description |
| --- | --- | --- |
| Authorization | String | Bearer {token}. **Required**. |
| Content-Type | string | application/json. **Required**. |

## Request body

In the request body, supply a JSON object with the following parameters:

| Parameter | Type | Description |
| --- | --- | --- |
| Comment | String | Comment to associate with the action. **Required**. |
| Sha1 | String | Sha1 of the file to stop and quarantine on the device. **Required**. |

## Response

If successful, this method returns 201 - Created response code and [Machine Action](machineaction) in the response body.

## Example

### Request

Here's an example of the request.

```http
POST https://api.security.microsoft.com/api/machines/1e5bc9d7e413ddd7902c2932e418702b84d0cc07/StopAndQuarantineFile
```

```json
{
  "Comment": "Stop and quarantine file on machine due to alert 441688558380765161_2136280442",
  "Sha1": "87662bc3d60e4200ceaf7aae249d1c343f4b83c9"
}
```