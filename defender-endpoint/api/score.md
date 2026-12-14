---
title: Score methods and properties - Microsoft Defender for Endpoint | Microsoft Learn
description: Retrieves your organization's exposure score, device secure score, and exposure score by device group
canonicalUrl: https://learn.microsoft.com/en-us/defender-endpoint/api/score
platformId: 8aafd18b-314b-c17e-66f1-c4783e23c0c8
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
document_id: 0153bd8c-c309-782b-f0d7-d1c12473c2eb
document_version_independent_id: 0153bd8c-c309-782b-f0d7-d1c12473c2eb
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-endpoint/api/score.md
site_name: Docs
depot_name: Learn.defender-endpoint
schema: Conceptual
toc_rel: ../toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: api/score
moniker_range_name: ''
source_path: defender-endpoint/api/score.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-endpoint/api/score.md
---

# Score methods and properties - Microsoft Defender for Endpoint

Important

Some information in this article relates to a prereleased product which may be substantially modified before it's commercially released. Microsoft makes no warranties, expressed or implied, with respect to the information provided here.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| Score | Double | The current score. |
| Time | DateTime | The date and time in which the call for this API was made. |
| RbacGroupName | String | The device group name. |
| RbacGroupId | String | The device group ID. |