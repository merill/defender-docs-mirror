---
title: Microsoft Sentinel Advanced Security Information Model (ASIM) parsers overview | Microsoft Learn
description: This article provides an overview of Advanced Security Information Model (ASIM) parsers and a link to more detailed ASIM parsers documents.
canonicalUrl: https://learn.microsoft.com/en-us/azure/sentinel/normalization-parsers-overview
platformId: c6cfeeae-ab94-3e45-c9d2-81fa37acfe39
locale: en-us
uhfHeaderId: azure
page_type: conceptual
author: noa-cafri-microsoft
ms.author: noacafri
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
ms.topic: concept-article
ms.date: 2026-12-10T00:00:00Z
document_id: 6882c803-0a9f-8b3e-3002-9c98da1d395a
document_version_independent_id: d220fee0-22fb-00c8-44d3-bca878cc5603
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/sentinel/normalization-parsers-overview.md
site_name: Docs
depot_name: Azure.sentinel-azure
schema: Conceptual
toc_rel: toc.json
asset_id: sentinel/normalization-parsers-overview
moniker_range_name: ''
source_path: sentinel/normalization-parsers-overview.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/sentinel/normalization-parsers-overview.md
---

# Microsoft Sentinel Advanced Security Information Model (ASIM) parsers overview

In Microsoft Sentinel, parsing and [normalizing](normalization) happens both in query time and ingest time. A parser maps source-specific logs to an ASIM schema. A query-time parser is a Kusto Query Language (KQL) function that runs over stored data. An ingest-time parser is a transformation that runs on incoming data before it's stored. Both can contribute to the same ASIM query, but you configure and maintain them differently.

Users [use Advanced Security Information Model (ASIM) parsers](normalization-about-parsers) instead of table names in their queries to view data in a normalized format, and to include all data relevant to the schema in your query.

To understand how parsers fit within the ASIM architecture, refer to the [ASIM architecture diagram](normalization#asim-components).

## Query Time Parsers

### Built-in ASIM parsers and workspace-deployed parsers

ASIM parsers are built in and available out-of-the-box in every Microsoft Sentinel workspace.

ASIM also supports deploying parsers to specific workspaces [from GitHub](https://aka.ms/DeployASIM), using an ARM template. Workspace deployed parsers are used for ASIM parser development and management. Workspace deployed parsers are functionally equivalent, but have slightly different naming conventions, allowing both parser sets to coexist with built-in parsers in the same Microsoft Sentinel workspace. Read more about [workspace deployed parsers](normalization-about-workspace-parsers) to deploy, use and manage them.

It is recommended to use built-in parsers when developing ASIM content. Workspace deployed parsers are typically used during the parser development process or to provide modified versions of built-in parsers as described in [managing parsers](normalization-manage-parsers)

### Parser hierarchy and naming

ASIM includes two levels of parsers: **unifying** parser and **source-specific** parsers. The user usually uses the **unifying** parser for the relevant schema, ensuring all data relevant to the schema is queried. The **unifying** parser in turn calls **source-specific** parsers to perform the actual parsing and normalization, which is specific for each source.

The unifying parser name is `_Im_<schema>` where `<schema>` stands for the specific schema it serves. Source-specific parsers can also be used independently. Their naming convention is `_Im_<schema>_<source>V<version>`. You can find a list of source-specific parsers in the [ASIM parsers list](normalization-parsers-list).

Note

A corresponding set of parsers that use `_ASim_<schema>`. These parsers do not support filtering parameters and are provided for backward compatibility.

Tip

The parser hierarchy adds a layer to support customization. For more information, see [Managing ASIM parsers](normalization-develop-parsers).

## Ingest Time Parsers

There are two groups of ingest time parsers - Microsoft-owned parsers that are managed and configured through [Parser management](normalization-manage-ingest-time-parsers) and customer-authored DCR transformations. For more information, also refer to [ingest time normalization](normalization-ingest-time).