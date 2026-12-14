---
title: ExposureGraphNodes table in the advanced hunting schema - Microsoft Defender XDR | Microsoft Learn
description: Learn about the ExposureGraphNodes table of the advanced hunting schema, which provides attack surface information, to help you understand how potential threats might reach, and compromise, valuable assets.
canonicalUrl: https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-exposuregraphnodes-table
platformId: fed9615f-d7c3-b957-18d3-cd0a0165977b
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: yohasson
ms.author: yohasson
breadcrumb_path: /defender-xdr/breadcrumb/toc.json
permissioned-type: public
feedback_system: Standard
feedback_product_url: https://techcommunity.microsoft.com/t5/microsoft-365-defender/bd-p/MicrosoftThreatProtection
ms.service: defender-xdr
ms.subservice: adv-hunting
ms.localizationpriority: medium
ms.collection:
- m365-security
- tier3
ms.custom:
- cx-ti
- cx-ah
ms.topic: reference
ms.date: 2025-03-28T00:00:00Z
document_id: cde50b4c-7f4a-b6c5-43c3-d7dbe0f728d8
document_version_independent_id: cde50b4c-7f4a-b6c5-43c3-d7dbe0f728d8
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-xdr/advanced-hunting-exposuregraphnodes-table.md
site_name: Docs
depot_name: MSDN.defender-xdr
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: advanced-hunting-exposuregraphnodes-table
moniker_range_name: ''
source_path: defender-xdr/advanced-hunting-exposuregraphnodes-table.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-xdr/advanced-hunting-exposuregraphnodes-table.md
---

# ExposureGraphNodes table in the advanced hunting schema - Microsoft Defender XDR

**Applies to:**

- Microsoft Defender XDR
- Microsoft Security Exposure Management (public preview)

Important

Some information relates to prereleased product which may be substantially modified before it's commercially released. Microsoft makes no warranties, express or implied, with respect to the information provided here.

The `ExposureGraphNodes` table in the [advanced hunting](advanced-hunting-overview) schema contains organizational entities and their properties. These include entities like devices, identities, user groups, and cloud assets such as virtual machines (VMs), storage, and containers. Each node corresponds to an individual entity and encapsulates information about its characteristics, attributes, and security related insights within the organizational structure. Use this reference to construct queries that return information from this table.

This advanced hunting table is populated by records from various Microsoft Defender services, including Defender for Endpoint, Defender for Identity, Defender for Cloud, Entra ID, and others. The table also gets populated by third-party data through the various Security Exposure Management data connectors. The more security products you deploy, the richer the graph becomes with more meaningful data. If your organization hasn't deployed any service in Microsoft Defender, queries that use the table aren't going to work or return any results. For more information about how to deploy services in the Defender portal, read [Deploy supported services](deploy-supported-services).

For information on other tables in the advanced hunting schema, [see the advanced hunting reference](advanced-hunting-schema-tables).

| Column name | Data type | Description |
| --- | --- | --- |
| `NodeId` | `string` | Unique node identifier |
| `NodeLabel` | `string` | Node label |
| `NodeName` | `string` | Node display name |
| `Categories` | `dynamic` | Categories of the node in JSON format |
| `NodeProperties` | `dynamic` | Properties of the node, including insights related to the resource, such as whether the resource is exposed to the internet, or vulnerable to remote code execution. Values are JSON formatted raw data (unstructured). |
| `EntityIds` | `dynamic` | All known node identifiers in JSON format |