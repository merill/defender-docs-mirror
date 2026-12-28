---
title: Identity security operational guide - Identity security in Microsoft Defender | Microsoft Learn
description: Learn about the Microsoft Defender for Identity activities that we recommend for your team on a daily, weekly, and monthly basis.
canonicalUrl: https://learn.microsoft.com/en-us/defender-for-identity/ops-guide/ops-guide
platformId: 2a1d4950-de59-ae70-7060-8f6ec03791db
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
feedback_system: Standard
feedback_product_url: https://aka.ms/MDIcommunity
breadcrumb_path: /azure-advanced-threat-protection/bread/toc.json
author: martin77s
ms.author: maschvar
ms.collection: M365-security-compliance
ms.service: microsoft-defender-for-identity
ms.suite: ems
ms.date: 2024-01-29T00:00:00Z
ms.topic: article
ms.reviewer: martin77s
ai-usage: ai-assisted
document_id: aaf278c4-83bb-8628-e27c-f8c82e71d781
document_version_independent_id: aaf278c4-83bb-8628-e27c-f8c82e71d781
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-identity/ops-guide/ops-guide.md
site_name: Docs
depot_name: Learn.ATP-Docs
schema: Conceptual
toc_rel: ../toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: ops-guide/ops-guide
moniker_range_name: ''
source_path: defender-for-identity/ops-guide/ops-guide.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-identity/ops-guide/ops-guide.md
---

# Identity security operational guide - Identity security in Microsoft Defender

Review recommended identity security activities in Microsoft Defender for your team on a daily, weekly, and monthly basis.

| Cadence | Tasks |
| --- | --- |
| **Daily** | - [Triage incidents by priority](ops-guide-daily#triage-incidents-by-priority)- [Configure tuning rules for benign true positives / false positive alerts](ops-guide-daily#configure-tuning-rules-for-benign-true-positives--false-positive-alerts) - [Review the Identity Security dashboard](ops-guide-daily#review-the-identity-security-dashboard)- [Proactively hunt](ops-guide-daily#proactively-hunt) - [Review Defender for Identity health issues](ops-guide-daily#review-defender-for-identity-health-issues) |
| **Weekly** | - [Review Secure score recommendations](ops-guide-weekly#review-secure-score-recommendations) - [Review and respond to emerging threats](ops-guide-weekly#review-and-respond-to-emerging-threats)- [Proactively hunt](ops-guide-weekly#proactively-hunt) |
| **Monthly** | - [Review tuned alerts and adjust tuning if needed](ops-guide-monthly#review-tuned-alerts-and-adjust-tuning-if-needed) - [Track new changes in Microsoft Defender XDR and Defender for Identity](ops-guide-monthly#track-new-changes-in-microsoft-defender-xdr-and-defender-for-identity) |
| **Quarterly / Ad hoc**Depending on your organization's needs and processes | - [Review Microsoft service health](ops-guide-quarterly#review-microsoft-service-health) - [Review server setup process to include sensors](ops-guide-quarterly#review-server-setup-process-to-include-sensors)- [Check domain configuration via PowerShell](ops-guide-quarterly#check-domain-configuration-via-powershell) |

You might want to proactively hunt on a daily or weekly basis, depending on your level as a SOC analyst.