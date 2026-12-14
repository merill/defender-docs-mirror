---
title: Protect your organization against web threats - Microsoft Defender for Endpoint | Microsoft Learn
description: Learn about web protection in Microsoft Defender for Endpoint and how it can protect your organization.
canonicalUrl: https://learn.microsoft.com/en-us/defender-endpoint/web-threat-protection
platformId: a7389c3b-9efd-31ba-4068-a5f667f24ba6
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: ericlaw1979
ms.author: ericlaw
breadcrumb_path: /defender-endpoint/breadcrumb/toc.json
feedback_system: Standard
permissioned-type: public
feedback_product_url: https://techcommunity.microsoft.com/t5/security-compliance-and-identity/ct-p/MicrosoftSecurityandCompliance
ms.service: defender-endpoint
ms.subservice: asr
ms.localizationpriority: medium
ms.date: 2026-07-03T00:00:00Z
ms.collection:
- m365-security
- tier2
- mde-asr
ms.topic: how-to
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1016
document_id: 63898444-75a3-1cda-106a-69f79d1bff49
document_version_independent_id: 63898444-75a3-1cda-106a-69f79d1bff49
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-endpoint/web-threat-protection.md
site_name: Docs
depot_name: Learn.defender-endpoint
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: web-threat-protection
moniker_range_name: ''
source_path: defender-endpoint/web-threat-protection.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-endpoint/web-threat-protection.md
---

# Protect your organization against web threats - Microsoft Defender for Endpoint

Web threat protection is part of [Web protection](web-protection-overview) in Defender for Endpoint. It uses [network protection](network-protection) to secure your devices against web threats. By integrating with Microsoft Edge and popular third-party browsers like Chrome and Firefox, web threat protection stops web threats without a web proxy and can protect devices while they're away or on premises. Web threat protection stops access to phishing sites, malware vectors, exploit sites, untrusted or low-reputation sites, and sites that you've blocked because they're in your [custom indicator list](indicators-overview).

Before you configure web threat protection, review the Prerequisites section, which requires enabling network protection or Microsoft Defender SmartScreen.

Note

It might take up to two hours for devices to receive new custom indicators.

## Prerequisites

Web threat protection uses network protection to provide web browsing security in Edge (excepting Windows devices), non-Microsoft web browsers and nonbrowser processes. On Windows devices, web threat protection in Edge uses Microsoft Defender SmartScreen and network protection isn't required to be enabled.

To turn on Microsoft Defender SmartScreen in Edge: [Configure Microsoft Defender SmartScreen](/en-us/deployedge/microsoft-edge-policies#smartscreenenabled).

To turn on network protection on your devices:

- Edit the Defender for Endpoint security baseline under **Web & Network Protection** to enable network protection before deploying or redeploying it. [Learn about reviewing and assigning the Defender for Endpoint security baseline](configure-machines-security-baseline#review-and-assign-the-microsoft-defender-for-endpoint-security-baseline)
- Turn network protection on using Intune device configuration, SCCM, Group Policy, or your MDM solution. [Read more about enabling network protection](enable-network-protection)

Note

If you set network protection to **Audit only**, blocking is unavailable. Also, you are able to detect and log attempts to access malicious and unwanted websites on Microsoft Edge only.

## Configure web threat protection

The legacy **Web protection** policy in Intune has been deprecated and web threat protection is enabled if [network protection](enable-network-protection) or [Microsoft Defender SmartScreen](/en-us/deployedge/microsoft-edge-policies#smartscreenenabled) is enabled on your devices.