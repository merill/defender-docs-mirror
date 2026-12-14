---
title: Stream Microsoft Defender for Endpoint event - Microsoft Defender for Endpoint | Microsoft Learn
description: Learn how to configure Microsoft Defender for Endpoint to stream Advanced Hunting events to Event Hubs or Azure storage account
canonicalUrl: https://learn.microsoft.com/en-us/defender-endpoint/api/raw-data-export
platformId: 97454742-feb7-279a-7b74-a4bb993dab29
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
ms.date: 2020-12-18T00:00:00Z
document_id: 047f3dae-0140-ba37-2b87-612d6935205b
document_version_independent_id: 047f3dae-0140-ba37-2b87-612d6935205b
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-endpoint/api/raw-data-export.md
site_name: Docs
depot_name: Learn.defender-endpoint
schema: Conceptual
toc_rel: ../toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: api/raw-data-export
moniker_range_name: ''
source_path: defender-endpoint/api/raw-data-export.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-endpoint/api/raw-data-export.md
---

# Stream Microsoft Defender for Endpoint event - Microsoft Defender for Endpoint

Tip

For the full data streaming experience available, see [Stream Microsoft Defender XDR events](/en-us/defender-xdr/streaming-api). If you're using Microsoft Defender for Business, see [Use the streaming API with Microsoft Defender for Business](/en-us/defender-business/mdb-streaming-api).

## Stream Advanced Hunting events to Event Hubs and/or Azure storage account

Microsoft Defender for Endpoint supports streaming events available through [Advanced Hunting](/en-us/defender-xdr/advanced-hunting-overview) to an [Event Hubs](/en-us/azure/event-hubs/) and/or [Azure storage account](/en-us/azure/storage/common/storage-account-overview).