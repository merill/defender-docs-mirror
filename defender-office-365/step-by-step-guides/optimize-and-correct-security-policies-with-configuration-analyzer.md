---
title: Optimize and correct threat policies with configuration analyzer - Microsoft Defender for Office 365 | Microsoft Learn
description: Use Configuration Analyzer to compare your email threat policies with Standard and Strict recommendations, apply suggested changes, and review historical configuration changes.
canonicalUrl: https://learn.microsoft.com/en-us/defender-office-365/step-by-step-guides/optimize-and-correct-security-policies-with-configuration-analyzer
platformId: 8c9740c7-c6a7-68c2-8bc4-7968cb43f05a
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: OzWilderMS
ms.author: ozwilder
breadcrumb_path: /defender-office-365/breadcrumb/toc.json
permissioned-type: public
feedback_system: Standard
feedback_product_url: https://techcommunity.microsoft.com/t5/security-compliance-and-identity/ct-p/MicrosoftSecurityandCompliance
ms.service: defender-office-365
ms.localizationpriority: medium
ms.collection:
- m365-guidance-templates
- m365-security
- tier3
ms.topic: how-to
ms.date: 2026-07-02T00:00:00Z
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1016
document_id: 0bc05260-98f7-abad-c73e-e89a9b358721
document_version_independent_id: 0bc05260-98f7-abad-c73e-e89a9b358721
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-office-365/step-by-step-guides/optimize-and-correct-security-policies-with-configuration-analyzer.md
site_name: Docs
depot_name: Learn.defender-office-365
schema: Conceptual
toc_rel: ../toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: step-by-step-guides/optimize-and-correct-security-policies-with-configuration-analyzer
moniker_range_name: ''
source_path: defender-office-365/step-by-step-guides/optimize-and-correct-security-policies-with-configuration-analyzer.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-office-365/step-by-step-guides/optimize-and-correct-security-policies-with-configuration-analyzer.md
---

# Optimize and correct threat policies with configuration analyzer - Microsoft Defender for Office 365

## Overview

Configuration analyzer is a central location for managing email threat policies in your tenant. Compare your settings with Standard and Strict recommendations. You can also apply changes and review past updates that affected your security posture.

## Prerequisites

- A Microsoft 365 organization with cloud mailboxes.
- Sufficient permissions (Security Administrator role)
- 5 minutes to perform the steps below.

## Compare settings and apply recommendations

Perform the following steps to compare your settings and apply recommended changes:

1. Navigate to [Configuration analyzer in the Microsoft Defender portal](https://security.microsoft.com/configurationAnalyzer).
2. Select **Standard recommendations** or **Strict recommendations** from the top menu.
3. If your settings differ from the chosen baseline, suggested changes appear.
4. Select a recommendation to view the suggested action, affected policy, and current setting.
5. To apply it, select **Apply recommendation**, then select **OK** to confirm.
6. To edit a policy directly, select **View policy** instead. A new tab opens with the policy for the selected recommendation.

## View historical configuration changes

In **Configuration analyzer**, select **Configuration drift analysis and history** from the top menu bar.

This page shows changes made to your threat policies in the selected time range. It also shows whether each change improved or lowered your security posture.

To learn more details about Configuration Analyzer, see [Configuration analyzer](../configuration-analyzer-for-security-policies).