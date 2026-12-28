---
title: Start your Defender for Identity deployment security assessment - Identity security in Microsoft Defender | Microsoft Learn
description: Learn how the Start your Defender for Identity deployment assessment helps identify missing sensor installations on domain controllers and other eligible servers.
canonicalUrl: https://learn.microsoft.com/en-us/defender-for-identity/security-assessment-deploy-defender-for-identity
platformId: 99160197-8732-1b14-58e4-53e244625240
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
ms.date: 2026-07-02T00:00:00Z
ms.topic: how-to
ms.reviewer: rlitinsky
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1016
document_id: 73e1d68c-b3fb-128e-6b6e-26d40a4ba279
document_version_independent_id: 73e1d68c-b3fb-128e-6b6e-26d40a4ba279
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-identity/security-assessment-deploy-defender-for-identity.md
site_name: Docs
depot_name: Learn.ATP-Docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: security-assessment-deploy-defender-for-identity
moniker_range_name: ''
source_path: defender-for-identity/security-assessment-deploy-defender-for-identity.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-identity/security-assessment-deploy-defender-for-identity.md
---

# Start your Defender for Identity deployment security assessment - Identity security in Microsoft Defender

This article describes the **Start your Defender for Identity deployment** security assessment, which encourages you to install sensors on domain controllers and other eligible servers. This assessment identifies servers in your environment that lack a Defender for Identity sensor and helps you understand the security risks of incomplete deployment. Use this guide to review the assessment findings in Microsoft Secure Score and take action to deploy sensors across your infrastructure.

## Why is not having Defender for Identity deployed considered a risk?

If you've obtained a Defender for Identity license, but haven't yet deployed Defender for Identity sensors, not only are you not yet using your purchased services, but you may be missing advanced threats in your identity infrastructure.

Defender for Identity uses your on-premises Active Directory signals to identify, detect, and investigate advanced threats, compromised identities, and malicious insider actions directed at your organization.

Defender for Identity is also part of monitoring for Zero Trust. You may also want to use [advanced hunting queries in Microsoft Defender](/en-us/microsoft-365/security/defender/advanced-hunting-overview) to look for threats in identities, devices, and cloud apps.

For more information, see:

- [What is Microsoft Defender for Identity?](what-is)
- [Zero Trust with Defender for Identity](zero-trust)

## How do I use this security assessment?

Use the following steps to review this assessment and remediate it.

1. Review the recommended action at https://security.microsoft.com/securescore?viewid=actions to be alerted if you have a Defender for Identity license, but don't have Defender for Identity deployed.
2. Take appropriate action by deploying Defender for Identity. For more information, see [Deploy Microsoft Defender for Identity with Microsoft Defender XDR](deploy-defender-identity).

Note

While assessments are updated in near real time, scores and statuses are updated every 24 hours. While the list of impacted entities is updated within a few minutes of your implementing the recommendations, the status may still take time until it's marked as **Completed**.