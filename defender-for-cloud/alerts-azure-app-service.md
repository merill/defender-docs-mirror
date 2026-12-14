---
title: Alerts for Azure App Service - Microsoft Defender for Cloud | Microsoft Learn
description: This article lists the security alerts for Azure App Service visible in Microsoft Defender for Cloud.
canonicalUrl: https://learn.microsoft.com/en-us/azure/defender-for-cloud/alerts-azure-app-service
platformId: 844727f2-381a-e329-858a-07050ff14c5d
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
breadcrumb_path: /azure/breadcrumb/defender-for-cloud/toc.json
feedback_help_link_url: https://techcommunity.microsoft.com/t5/microsoft-defender-for-cloud/bd-p/MicrosoftDefenderCloud
feedback_help_link_type: ask-the-community
permissioned-type: public
feedback_product_url: ''
adobe-target: true
author: noa-cafri-microsoft
ms.author: noacafri
ms.service: defender-for-cloud
ms.topic: reference
ms.custom: linux-related-content
ms.date: 2024-06-03T00:00:00Z
ai-usage: ai-assisted
document_id: 0dbd857e-88d2-6aea-2a74-e08f583f6e8b
document_version_independent_id: 0abed294-5a43-edb2-08f6-b2b654023b53
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud/alerts-azure-app-service.md
site_name: Docs
depot_name: Learn.defender-for-cloud
schema: Conceptual
toc_rel: toc.json
feedback_system: None
asset_id: defender-for-cloud/alerts-azure-app-service
moniker_range_name: ''
source_path: defender-for-cloud/alerts-azure-app-service.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud/alerts-azure-app-service.md
---

# Alerts for Azure App Service - Microsoft Defender for Cloud

This article lists the security alerts you might get for Azure App Service from Microsoft Defender for Cloud and any Microsoft Defender plans you enabled. The alerts shown in your environment depend on the resources and services you're protecting, and your customized configuration.

Note

Some of the recently added alerts powered by Microsoft Defender Threat Intelligence and Microsoft Defender for Endpoint might be undocumented.

[Learn how to respond to these alerts](manage-respond-alerts).

[Learn how to export alerts](continuous-export).

## Azure App Service alerts

[Further details and notes](defender-for-app-service-introduction)

## Cloud native detection

App Services operate at the application layer, enabling web apps to process user interactions and manage request flows. Defender for App Services analyzes patterns in these requests to identify behaviors that may indicate security threats. Critical events in web request logs are captured that indicate potential security threats, such as attempts to execute unauthorized code or manipulate application logic.

Examples of suspicious operations captured by Defender for App Services include:

- **Remote code execution** can allow an adversary to run arbitrary commands, potentially gaining control over the application environment.
- **Injection attempts** can manipulate application logic or access sensitive data, leading to data breaches or unauthorized actions.
- **Compromise indicators** can indicate the application is already compromised and may be leveraged to launch attacks against other systems or services.

## Workload runtime detection

Defender for App Services monitors the workload runtime activity to detect suspicious operations, including process creation events.

Examples of suspicious workload runtime activity include:

- **Web shell activity** - Defender for App Services monitors the activity on the running containers to identify behaviors that resemble web shell invocations.
- **Crypto mining activity** - Defender for App Services uses several heuristics to identify crypto mining activity on the running containers, including suspicious download activity, CPU optimization, suspicious process execution, and more.
- **Reconnaissance tools** – Defender for App Services identifies usage of reconnaissance tools that have been used for malicious activities.

Note

For alerts that are in preview: The [Azure Preview Supplemental Terms](https://azure.microsoft.com/support/legal/preview-supplemental-terms/) include additional legal terms that apply to Azure features that are in beta, preview, or otherwise not yet released into general availability.