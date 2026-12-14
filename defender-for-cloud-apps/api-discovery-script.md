---
title: Generate block script - cloud discovery API - Microsoft Defender for Cloud Apps | Microsoft Learn
description: This article describes the discovery_block_scripts request in the Defender for Cloud Apps cloud discovery API.
canonicalUrl: https://learn.microsoft.com/en-us/defender-cloud-apps/api-discovery-script
platformId: a9f2b825-f399-4f61-0f4c-df6850688bb6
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
document_id: a0c56eb6-d676-9d03-440e-a0c64dd516f7
document_version_independent_id: a0c56eb6-d676-9d03-440e-a0c64dd516f7
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud-apps/api-discovery-script.md
site_name: Docs
depot_name: Learn.defender-cloud-apps
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: api-discovery-script
moniker_range_name: ''
source_path: defender-for-cloud-apps/api-discovery-script.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud-apps/api-discovery-script.md
---

# Generate block script - cloud discovery API - Microsoft Defender for Cloud Apps

Note

This request is not available for Microsoft 365 Cloud App Security.

Run the GET request to get a block script for your network appliance.

## HTTP request

```rest
GET /api/discovery_block_scripts/
```

## Request URL parameters

| Parameter | Description |
| --- | --- |
| format | The format of the network appliance. |

The following formats are currently supported:

| Appliance | Format |
| --- | --- |
| BlueCoat ProxySG | 102 |
| Cisco ASA | 104 |
| Fortinet FortiGate | 108 |
| Juniper SRX | 129 |
| Palo Alto | 112 |
| Websense | 135 |
| Zscaler | 120 |

Note

If you can't find your appliance, generate a block script manually using the portal.

## Response

This request returns the block script as text.

## Example

### Request

Here is an example of the request.

Bearer token:

```rest
curl -XGET -H "Authorization:Bearer <your_token>" "https://<tenant_id>.<tenant_region>.portal.cloudappsecurity.com/api/discovery_block_scripts/?format=102&type=banned"
```

Legacy token:

```rest
curl -XGET -H "Authorization:Token <your_token_key>" "https://<tenant_id>.<tenant_region>.portal.cloudappsecurity.com/api/discovery_block_scripts/?format=102&type=banned"
```

Note

This API supports both `token` and `bearer` options. When using the `token` option, enter the token you generated in the **API Token** tab. When using the `bearer` option, provide the token you generated through Azure AD Graph.

### Response example

```text
url.domain=application.com deny
url.domain=application.be deny
url.domain=application.co deny
```

If you run into any problems, we're here to help. To get assistance or support for your product issue, please [open a support ticket](/en-us/defender-xdr/contact-defender-support).