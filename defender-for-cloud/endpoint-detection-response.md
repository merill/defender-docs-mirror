---
title: Assess Defender for Endpoint EDR settings - Microsoft Defender for Cloud | Microsoft Learn
description: Learn how Defender uses agentless scanning to assess Defender for Endpoint EDR settings and help remediate misconfigurations.
canonicalUrl: https://learn.microsoft.com/en-us/azure/defender-for-cloud/endpoint-detection-response
platformId: 618d0af5-0fe6-0c2f-8444-353382b82f95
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
ms.date: 2026-12-11T00:00:00Z
ai-usage: ai-assisted
ms.custom: sfi-image-nochange, msecd-doc-authoring-1032
document_id: a5436ea8-3f3d-3217-e1a9-755f02491089
document_version_independent_id: f5557b86-072f-d732-6348-87aa47bdf998
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud/endpoint-detection-response.md
site_name: Docs
depot_name: Learn.defender-for-cloud
schema: Conceptual
toc_rel: toc.json
feedback_system: None
asset_id: defender-for-cloud/endpoint-detection-response
moniker_range_name: ''
source_path: defender-for-cloud/endpoint-detection-response.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud/endpoint-detection-response.md
---

# Assess Defender for Endpoint EDR settings - Microsoft Defender for Cloud

Defender for Servers Plan 1 and Plan 2 include Microsoft Defender for Endpoint (MDE) protection for [servers running supported operating systems](support-matrix-defender-for-servers#operating-system-eligibility-for-mde-provisioning). This article describes agentless assessment of MDE EDR settings in Defender. It explains how to detect misconfigurations and review recommendations to remediate them.

## Understand EDR capabilities in Defender for Endpoint

EDR capabilities in Defender for Endpoint detect, investigate, and respond to advanced threats. These capabilities include advanced threat hunting (see [Advanced threat hunting overview](/en-us/defender-xdr/advanced-hunting-overview)) and automatic investigation and remediation (see [Automatic investigation and remediation](/en-us/defender-xdr/m365d-autoir)).

- Defender for Cloud uses agentless scanning to assess EDR settings. See [About agentless data collection](concept-agentless-data-collection).
- Agentless scanning for EDR settings is available when Defender for Cloud is running in your Azure subscription and either Defender for Servers Plan 2 ([Enable Defender for Servers Plan 2](tutorial-enable-servers-plan)) or the Defender cloud security posture management (Defender CSPM) plan ([Enable Defender CSPM](tutorial-enable-cspm-plan)) is enabled.

## Assess Defender for Endpoint settings

When machines run Defender for Endpoint as their EDR solution, Defender for Servers scans them agentlessly. These checks confirm that Defender for Endpoint is configured correctly. Checks include:

- Full and quick scans are older than seven days
- Signatures are out of date
- Antivirus is off or partially configured

If misconfigurations are found, Defender for Cloud presents recommendations such as:

- `EDR configuration issues should be resolved on virtual machines`
- `EDR configuration issues should be resolved on EC2s`
- `Anti-Virus component in your EDR is off or partially configured`
- `Anti-Virus component of your EDR uses outdated signatures`

Once you locate these recommendations ([Review security recommendations](review-security-recommendations)), you can remediate them ([Implement security recommendations](implement-security-recommendations)).