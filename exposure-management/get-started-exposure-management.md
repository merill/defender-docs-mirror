---
title: Start using Microsoft Security Exposure Management - Microsoft Security Exposure Management | Microsoft Learn
description: Learn how to start using the Microsoft Security Exposure Management dashboard to resolve prioritized exposure risks and monitor internet-facing assets.
canonicalUrl: https://learn.microsoft.com/en-us/security-exposure-management/get-started-exposure-management
platformId: 8859f048-bc15-90ae-a4c0-fb49c985167a
locale: en-us
uhfHeaderId: MSDocsHeader-Security
page_type: conceptual
author: noa-cafri-microsoft
ms.author: noacafri
ms.service: exposure-management
breadcrumb_path: /security-exposure-management/breadcrumb/toc.json
permissioned-type: public
feedback_system: Standard
feedback_product_url: https://techcommunity.microsoft.com/t5/security-compliance-and-identity/ct-p/MicrosoftSecurityandCompliance
ms.topic: overview
ms.date: 2026-06-28T00:00:00Z
ms.custom: sfi-image-nochange
ai-usage: ai-assisted
document_id: 0dfbb923-2ac7-7b27-763a-b0e5aa1bf620
document_version_independent_id: 0dfbb923-2ac7-7b27-763a-b0e5aa1bf620
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/exposure-management/get-started-exposure-management.md
site_name: Docs
depot_name: office.exposure-management
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: get-started-exposure-management
moniker_range_name: ''
source_path: exposure-management/get-started-exposure-management.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/exposure-management/get-started-exposure-management.md
---

# Start using Microsoft Security Exposure Management - Microsoft Security Exposure Management

The [Microsoft Security Exposure Management](microsoft-security-exposure-management) dashboard in the Microsoft Defender portal gives security teams a consolidated, action-oriented view of exposure risk. It consolidates signals from cloud resources and devices, combining internet exposure vulnerabilities, security misconfigurations, and broader risk factors into a single experience, and organizes work around two core actions: **Resolve Now** and **Monitor Exposure**.

## Access Microsoft Security Exposure Management

Microsoft Security Exposure Management is integrated into the Microsoft Defender portal at https://security.microsoft.com. Navigate to **Exposure Management** &gt; **Overview** to open the dashboard.

Before you start, review [Prerequisites and support](prerequisites) for licensing, permissions, and environment requirements.

[![Screenshot of the Exposure Management Overview dashboard showing Resolve Now and Monitor Exposure sections.](media/get-started-exposure-management/exposure-management-overview.png)](media/get-started-exposure-management/exposure-management-overview.png#lightbox)

## Resolve Now

The **Resolve Now** section surfaces prioritized, actionable items across three categories, focused on internet-exposed and business-critical assets:

- **Patch** — Software updates that address known vulnerabilities, prioritized by internet exposure and business criticality.
- **Mitigate** — Risks you can't immediately patch (primarily zero-day vulnerabilities) with suggested compensating controls.
- **Fix** — Misconfigurations and security weaknesses, particularly around internet-exposed cloud assets that increase your attack surface.

Select any item to drill into the details and follow the linked remediation workflows.

## Monitor Exposure

The **Monitor Exposure** section provides a real-time view of your organization's external attack surface and security posture across domains.

### Internet Exposed Resources

The **Internet Exposed Resources** table shows the breakdown of your internet-facing assets by type: cloud assets, devices, and shadow resources. Use this view to quickly understand the external attack surface where your assets are visible to the internet.

### Domain initiative scores

Domain initiative scores show your organization's current security posture as a percentage versus a target score, across five domains: Code, Endpoint, Cloud, Identity, and SaaS. Use these scores to track progress and identify which domains need the most attention to reach your target posture.