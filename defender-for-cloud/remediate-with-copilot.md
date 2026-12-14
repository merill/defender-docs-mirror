---
title: Remediate Recommendations with Microsoft Security Copilot - Microsoft Defender for Cloud | Microsoft Learn
description: Learn how to remediate recommendations with Copilot in Microsoft Defender for Cloud and improve your security posture.
canonicalUrl: https://learn.microsoft.com/en-us/azure/defender-for-cloud/remediate-with-copilot
platformId: e89652f3-1ec2-3e44-3426-9c07c55bdcac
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
ms.topic: how-to
ms.date: 2026-07-03T00:00:00Z
ms.custom: msecd-doc-authoring-1013
ai-usage: ai-assisted
document_id: 9b7d3e3f-59ac-fa25-5fee-a2d79009c5c6
document_version_independent_id: 33af7702-9a48-c3e0-f3cf-7ee51f264696
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud/remediate-with-copilot.md
site_name: Docs
depot_name: Learn.defender-for-cloud
schema: Conceptual
toc_rel: toc.json
feedback_system: None
asset_id: defender-for-cloud/remediate-with-copilot
moniker_range_name: ''
source_path: defender-for-cloud/remediate-with-copilot.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud/remediate-with-copilot.md
---

# Remediate Recommendations with Microsoft Security Copilot - Microsoft Defender for Cloud

Microsoft Defender for Cloud integrates with Microsoft Security Copilot so you can remediate recommendations by using natural language prompts. This workflow helps you reduce risk and improve your security posture.

After Security Copilot summarizes a recommendation in Defender for Cloud, you can choose how to handle it. You can then use prompts to guide the remediation process. Before you start, ensure you have Defender for Cloud enabled, access to Azure Copilot, and Security Compute Units assigned for Security Copilot.

## Prerequisites

Before you begin, ensure you complete the following steps:

- [Enable Microsoft Defender for Cloud](connect-azure-subscription)
- [Review Azure Copilot overview](/en-us/azure/copilot/overview)
- [Get started with Microsoft Security Copilot](/en-us/copilot/security/get-started-security-copilot)

## Remediate a recommendation

Copilot in Defender for Cloud can help you remediate recommendations.

1. Sign in to the [Azure portal](https://portal.azure.com).
2. Search for and select **Microsoft Defender for Cloud**.
3. Go to **Recommendations**.
4. Select a recommendation.
5. Select **Summarize with Copilot**.
6. Review the summary.
7. Select **Fix with Copilot**.
8. Follow the prompts to have Copilot fix the recommendation.
9. (Optional) If a script is presented, select **Run** to apply the remediation.

If you're unable or unsure how to remediate a recommendation, ask Copilot for more information. You can also delegate the recommendation to an appropriate person if needed.