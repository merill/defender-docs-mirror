---
title: Contact Asset Filters - Defender EASM contact asset filters | Microsoft Learn
description: This article outlines the filter functionality available in Microsoft Defender External Attack Surface Management for contact assets specifically, including operators and applicable field values.
canonicalUrl: https://learn.microsoft.com/en-us/azure/external-attack-surface-management/contact-asset-filters
platformId: 235fc041-ade4-6ae7-97b5-69f51d82ca5e
locale: en-us
uhfHeaderId: azure
page_type: conceptual
author: danielledennis
ms.author: dandennis
breadcrumb_path: breadcrumb/toc.json
feedback_help_link_url: https://learn.microsoft.com/answers/tags/133/azure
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
ms.service: defender-easm
ms.date: 2026-07-02T00:00:00Z
ms.topic: how-to
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1016
document_id: a61057b1-025b-04b9-8b20-529d2bdfe31d
document_version_independent_id: 397e6da2-8858-5db0-0b0f-d4e33962957b
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/easm/contact-asset-filters.md
site_name: Docs
depot_name: Azure.easm-azure
schema: Conceptual
toc_rel: toc.json
asset_id: external-attack-surface-management/contact-asset-filters
moniker_range_name: ''
source_path: easm/contact-asset-filters.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/easm/contact-asset-filters.md
---

# Contact Asset Filters - Defender EASM contact asset filters

The following filters specifically apply to contact assets. Use the contact-asset filters when searching for a specific contact.

## Freeform filters

The following filters require that the user manually enters the value with which they want to search. This list is organized by the number of applicable operators for each filter, then alphabetically. Many of the manually entered values are case-sensitive.

| Filter name | Description | Value format | Applicable operators |
| --- | --- | --- | --- |
| Whois Email | The primary contact email in a Whois record. | name@domain.com | `Equals``Not Equals``Starts with``Does not start with``Matches``Does Not Match``In``Not in``Starts with in``Does not start with in``Matches in``Does not match in``Contains``Does Not Contain``Contains In``Does Not Contain In``Empty``Not Empty` |