---
title: Integrating Microsoft Defender XDR into your security operations - Microsoft Defender XDR | Microsoft Learn
description: The basics of integrating Microsoft Defender XDR into your security operations.
canonicalUrl: https://learn.microsoft.com/en-us/defender-xdr/integrate-microsoft-365-defender-secops
platformId: fd246494-a26a-0829-cf07-308c3d98ccc3
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: noa-cafri-microsoft
ms.author: noacafri
breadcrumb_path: /defender-xdr/breadcrumb/toc.json
permissioned-type: public
feedback_system: Standard
feedback_product_url: https://techcommunity.microsoft.com/t5/microsoft-365-defender/bd-p/MicrosoftThreatProtection
ms.service: defender-xdr
f1.keywords: NOCSH
ms.localizationpriority: medium
audience: ITPro
ms.collection:
- msftsolution-secops
- tier2
ms.topic: concept-article
search.appverid:
- MOE150
- MET150
ms.date: 2021-07-15T00:00:00Z
document_id: 3f9d9289-6887-9f7e-12d0-78dcee3c5e6b
document_version_independent_id: 3f9d9289-6887-9f7e-12d0-78dcee3c5e6b
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-xdr/integrate-microsoft-365-defender-secops.md
site_name: Docs
depot_name: MSDN.defender-xdr
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: integrate-microsoft-365-defender-secops
moniker_range_name: ''
source_path: defender-xdr/integrate-microsoft-365-defender-secops.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-xdr/integrate-microsoft-365-defender-secops.md
---

# Integrating Microsoft Defender XDR into your security operations - Microsoft Defender XDR

**Applies to:**

- Microsoft Defender XDR

A modern Security Operations Center (SOC) is an intelligence-driven, adaptive organization that embraces threat defense strategy of moving security processes earlier in the deployment process so that security is built in. This means that the traditional assignment of isolated technologies and processes to single security analysts no longer supports the vast increase in data coming in from multiple sources. Security analysts and engineers are being asked to take a more holistic approach and to use shared insights across different platforms and disciplines to take effective action.

For this reason, the deployment and implementation of the Microsoft Defender XDR platform will need careful planning with the SOC team to optimize the day-to-day operations and lifecycle management of the Microsoft Defender XDR service itself. This content explores several concepts on how to operationalize and integrate Microsoft Defender XDR with either new or existing people, processes, and technologies that form the basis for modern security operations.

If you are not already familiar with Microsoft Defender XDR, see these articles:

- [Get started with Microsoft Defender XDR](get-started)
- [Turn on Microsoft Defender XDR](m365d-enable)

If your organization has already implemented some aspects of Microsoft Defender XDR, these articles can either affirm or help improve your existing architecture and processes.

Note

As a Microsoft partner, Protiviti contributed to and provided material feedback to this article.

## Target audience

This content is designed for the following:

- DevOps and Security Operations (SecOps) teams
- Security engineering teams
- IT teams
- CISOs and CTOs
- Red, Blue, and Purple Teams
- CSIRT & forensic teams
- Microsoft 365 administrators