---
title: Configure ingest-time normalization and Parser Management | Microsoft Learn
description: Use Microsoft-owned parsers to normalize incoming data to ASIM, choose which data to store, and manage parser versions in Microsoft Sentinel.
canonicalUrl: https://learn.microsoft.com/en-us/azure/sentinel/normalization-manage-ingest-time-parsers
platformId: 4487f2bd-a65b-fff0-67ec-6a4b79a29b14
locale: en-us
uhfHeaderId: azure
page_type: conceptual
author: chenjamedocs
ms.author: chenjame
breadcrumb_path: breadcrumb/toc.json
feedback_help_link_url: https://learn.microsoft.com/answers/tags/423/microsoft-sentinel/
feedback_help_link_type: get-help-at-qna
feedback_product_url: https://feedback.azure.com/d365community/forum/79b1327d-d925-ec11-b6e6-000d3a4f06a4
feedback_system: Standard
learn_banner_products: azure
permissioned-type: public
recommendations: true
recommendation_types:
- Training
- Certification
ms.suite: office
adobe-target: true
ms.service: microsoft-sentinel
ms.subservice: sentinel-siem
search.appverid: met150
ms.reviewer: ofshezaf
ms.topic: how-to
ms.date: 2026-12-17T00:00:00Z
document_id: d9442d89-b1cc-3f32-fca7-0ef3d76ae882
document_version_independent_id: 22024a08-ff6b-a7ac-4d5e-fc85c5b04ffe
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/sentinel/normalization-manage-ingest-time-parsers.md
site_name: Docs
depot_name: Azure.sentinel-azure
schema: Conceptual
toc_rel: toc.json
asset_id: sentinel/normalization-manage-ingest-time-parsers
moniker_range_name: ''
source_path: sentinel/normalization-manage-ingest-time-parsers.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/sentinel/normalization-manage-ingest-time-parsers.md
---

# Configure ingest-time normalization and Parser Management

Use Parser management in the Microsoft Defender portal to normalize incoming data from supported sources with a Microsoft-owned parser. The parser maps source events to an [Advanced Security Information Model (ASIM) schema](normalization-about-schemas) before storage. Queries that read the normalized records don't have to parse the original data each time.

You choose whether to store the normalized output, keep both outputs, or leave ingest-time normalization off and keep only the original output. You don't need to write a transformation for a Microsoft-owned parser. You can continue to use [query-time normalization](normalization-about-parsers) for other sources.

## Before you begin

- Make sure you can access the [Data & connectors experience](manage-data-overview#data--connectors-in-the-microsoft-defender-portal-preview) in the Microsoft Defender portal for the relevant Microsoft Sentinel workspace, and have permission to change the parser configuration.
- Identify the source table and the type of events you want to normalize. The parser list for that table shows the Microsoft-owned parsers applicable to it. An ASIM schema or an ingest-time parser definition in GitHub doesn't by itself mean that you can configure a parser for the source in the portal.
- Check which analytics rules, workbooks, and integrations read the original table directly. Keep the original output if those dependencies or your retention requirements still need the source format.

## Configure a Microsoft-owned parser

1. In the Microsoft Defender portal, go to **Setup & configuration** &gt; **Data & connectors**. On the **Tables** tab, select the source table and open **Normalization** in the table details panel. If this tab is disabled, the selected source table does not have any supported parsers at the time.
2. Select a parser that matches your source and event type. Review the target ASIM schema, the current output mode, and the version information. If the parser is active, review the version in use. If it's inactive, review the available version before you activate it.
3. Activate the parser, choose the output to store, and apply your changes. The default when you activate a parser is normalized data only. To return to original-only output, deactivate the parser.

| Output | What Microsoft Sentinel stores for incoming events in this configuration |
| --- | --- |
| **Original only** (parser inactive) | Original records in the source table. No normalized copy is created by this parser. |
| **Normalized only** (default when activated) | Normalized records in the ASIM destination. The original output isn't stored for this flow. Queries that read only the source table don't see those new records. |
| **Original and normalized** (opt-in) | Original records in the source table and normalized records in the ASIM destination. Keeping two outputs can increase ingestion and storage usage. |

If you want to compare the outputs before you stop storing the original data, retain both outputs first. Verify the destination tables and your existing queries before switching to normalized-only storage.

Important

When you activate an ingest-time parser for a source, ASIM excludes the corresponding query-time parser from its unifying query path so that the same incoming events aren't normalized again. ASIM query results can be temporarily incomplete during the switch. Check both new and historical time ranges before relying on the new configuration for detections or reporting. Keeping both outputs retains the original records but doesn't guarantee that ASIM queries will use both paths for the source.

## Review parser versions and switch versions

In the parser details, open the version list. Review the version in use, the last updated date, and whether a newer version is available. To update a parser, select the available version you want to use and apply your changes. To roll back, select an available previous version and apply your changes.

| Version state | When to use it |
| --- | --- |
| **Current** | The stable production release. |
| **Preview** | An upcoming version you can select for early adoption, when available. |
| **Previous** | The previous stable release, available as a rollback target. |
| **Archived (In Use)** | A version that's no longer offered for selection but that you're still using. If you switch away from it, you can't select it again. |

Where multiple minor versions are offered, the version list shows the latest patch for each offered minor version. A version change, including a rollback, applies to newly processed data. It doesn't reprocess records that are already stored.

## Verify the output and query coverage

After you apply a change, check recently received events for the source:

1. Check the original table, the normalized destination, or both, according to the output you selected. Use events known to have arrived after the change. Verify the expected ASIM fields and values, not just that the destination contains data.
2. In supported Microsoft Sentinel workspace queries, run the schema's [ASIM unifying parser](normalization-about-parsers#unifying-parsers). Check for the new events and confirm that the historical data your content needs is still available. If you kept both outputs, check for duplicates in custom queries that read both tables. After deactivating a parser, verify new original records and query-time coverage before relying on the change.

For example, if the destination is the native DNS table, query it directly to see what was stored:

```kusto
ASimDnsActivityLogs
| where TimeGenerated >= ago(1h)
| summarize Records = count() by EventVendor, EventProduct
```

In the same workspace, use the DNS unifying parser to check the normalized view across sources:

```kusto
_Im_Dns(starttime=ago(1h))
| summarize Records = count() by EventVendor, EventProduct
```

Adjust the time range and filter to your source when comparing the results. The counts don't have to match: the unifying parser can also return DNS events from sources normalized at query time. This example illustrates how to check both views, not which connectors are eligible for managed DNS parsing. ASIM query-time parsers aren't supported in [lake explorer or KQL jobs](normalization-known-issues#sentinel-data-lake).

## Normalize a source without a Microsoft-owned parser

Parser management doesn't create, edit, or upload custom parsers. If no Microsoft-owned parser fits, choose the method that meets your requirements:

- To store normalized records on ingest, use a [custom data collection rule transformation](normalization-ingest-time#implementing-ingest-time-normalization) where your ingestion path supports it. If you use a custom normalized table, add a query-time stub to include it in the appropriate ASIM unifying parser.
- To keep the original records and normalize them when you query, [use an existing query-time parser](normalization-about-parsers) or [develop a custom query-time ASIM parser](isv/normalization-develop-parsers).

For help choosing between the two approaches, see [Normalization and ASIM](normalization).