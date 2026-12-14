---
title: Monitoring web browsing security in Microsoft Defender for Endpoint - Microsoft Defender for Endpoint | Microsoft Learn
description: Monitor web browsing security in Microsoft Defender for Endpoint by using web protection reports in the Microsoft Defender portal. Learn about available threat detection metrics and summary views.
canonicalUrl: https://learn.microsoft.com/en-us/defender-endpoint/web-protection-monitoring
platformId: b52ccde7-befb-c14e-f07e-fedbf139041a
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
ms.collection:
- m365-security
- tier2
- mde-asr
ms.topic: how-to
ms.date: 2026-07-03T00:00:00Z
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1016
document_id: 37fa4558-ed17-594c-b78c-eb8d85be01e2
document_version_independent_id: 37fa4558-ed17-594c-b78c-eb8d85be01e2
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-endpoint/web-protection-monitoring.md
site_name: Docs
depot_name: Learn.defender-endpoint
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: web-protection-monitoring
moniker_range_name: ''
source_path: defender-endpoint/web-protection-monitoring.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-endpoint/web-protection-monitoring.md
---

# Monitoring web browsing security in Microsoft Defender for Endpoint - Microsoft Defender for Endpoint

Web protection lets you monitor your organization's web browsing security through reports under **Reports &gt; Web protection** in the Microsoft Defender portal. The report contains cards that provide web threat detection statistics.

- **Web threat protection detections over time** - this trending card displays the number of web threats detected by type during the selected time period (Last 30 days, Last 3 months, Last 6 months)

    [![The card showing web threats protection detections over time](media/wtp-blocks-over-time.png)](media/wtp-blocks-over-time.png#lightbox)
- **Web threat protection summary** - this card displays the total web threat detections in the past 30 days, showing distribution across the different types of web threats. Selecting a slice opens the list of the domains that were found with malicious or unwanted websites.

    [![The card showing web threats protection summary](media/wtp-summary.png)](media/wtp-summary.png#lightbox)

Note

It can take up to 12 hours before a block is reflected in the cards or the domain list.

## Types of web threats

Web protection categorizes malicious and unwanted websites as:

- **Phishing** - websites that contain spoofed web forms and other phishing mechanisms designed to trick users into divulging credentials and other sensitive information
- **Malicious** - websites that host malware and exploit code
- **Custom indicator** - websites whose URLs or domains you've added to your [custom indicator list](indicators-overview) for blocking

## View the domain list

Select a specific web threat category in the **Web threat protection summary** card to open the **Domains** page. The **Domains** page displays the list of the domains under that threat category. The **Domains** page provides the following information for each domain:

- **Access count** - number of requests for URLs in the domain
- **Blocks** - number of times requests were blocked
- **Access trend** - change in number of access attempts
- **Threat category** - type of web threat
- **Devices** - number of devices with access attempts

Select a domain to view the list of devices that have attempted to access URLs in that domain and the list of URLs.