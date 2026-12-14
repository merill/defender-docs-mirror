---
title: Understand Defender for Servers data collection in Microsoft Defender for Cloud - Microsoft Defender for Cloud | Microsoft Learn
description: Understand how the Defender for Servers plan collects data.
canonicalUrl: https://learn.microsoft.com/en-us/azure/defender-for-cloud/plan-defender-for-servers-agents
platformId: e105aa3f-2c25-f39e-977e-89d723049869
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
breadcrumb_path: /azure/breadcrumb/defender-for-cloud/toc.json
feedback_help_link_url: https://techcommunity.microsoft.com/t5/microsoft-defender-for-cloud/bd-p/MicrosoftDefenderCloud
feedback_help_link_type: ask-the-community
permissioned-type: public
feedback_product_url: ''
adobe-target: true
author: arielsaghiv
ms.author: asaghiv
ms.service: defender-for-cloud
ms.topic: concept-article
ms.date: 2026-12-11T00:00:00Z
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1032
document_id: 9ca98031-cedc-b483-8d3f-f7fbeafbbc89
document_version_independent_id: 1ef67f2c-30ac-c000-dc70-582f0fe4d4e7
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud/plan-defender-for-servers-agents.md
site_name: Docs
depot_name: Learn.defender-for-cloud
schema: Conceptual
toc_rel: toc.json
feedback_system: None
asset_id: defender-for-cloud/plan-defender-for-servers-agents
moniker_range_name: ''
source_path: defender-for-cloud/plan-defender-for-servers-agents.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud/plan-defender-for-servers-agents.md
---

# Understand Defender for Servers data collection in Microsoft Defender for Cloud - Microsoft Defender for Cloud

This article helps you to understand how [Defender for Servers](defender-for-servers-overview) in Microsoft Defender for Cloud collects data for assessment.

## Before you begin

This article is the *fourth* article in the Defender for Servers planning guide. Before you begin, review the earlier articles:

1. Start [planning your deployment](plan-defender-for-servers).
2. Review [Defender for Servers access roles](plan-defender-for-servers-roles).
3. Select a [Defender for Servers plan](plan-defender-for-servers-select-plan)

## Data collection

Defender for Servers uses a number of methods to collect machine information, including [agentless machine scanning](concept-agentless-data-collection) and the [Defender for Endpoint agent](integration-defender-for-endpoint).

| **Feature** | **Data collection method** |
| --- | --- |
| [Assess machines for an EDR solution](detect-endpoint-detection-response-solutions) | Agentless scanning |
| [Assess Defender for Endpoint as an EDR solution](endpoint-detection-response) | Agentless scanning. |
| [Scan software inventory](/en-us/defender-vulnerability-management/tvm-software-inventory) | Agentless scanning. Software inventory is provided by the integration with Defender Vulnerability Management. |
| [Scan for vulnerabilities](auto-deploy-vulnerability-assessment) | Agentless scanningAgent-based scanning with the Defender for Endpoint agent.Bring your own license (BYOL) scanning with a [supported third-party solution](deploy-vulnerability-assessment-byol-vm).[Learn about](auto-deploy-vulnerability-assessment#hybrid-scanning-behavior) hybrid scanning using both agentless and agent-based scanning. |
| [Scan machines for secrets](secrets-scanning-servers) | Agentless scanning. |
| [Scan machines for malware](agentless-malware-scanning) | Agentless malware scanning uses disk snapshots and doesn't require the Defender for Endpoint agent. It is available in Defender for Servers Plan 2 with agentless scanning enabled. Separately, Defender for Servers P1 and P2 include [agent-based Defender for Endpoint antimalware protection](/en-us/defender-endpoint/next-generation-protection) for [servers running supported operating systems](support-matrix-defender-for-servers#operating-system-eligibility-for-mde-provisioning). |
| [Scan for OS misconfigurations](operating-system-misconfiguration) | Assess OS configuration against compute security baselines in the Microsoft Cloud Security Benchmark using the [Azure Machine Configuration extension](security-baseline-guest-configuration). |
| [Scan for file and registry changes with file integrity monitoring](file-integrity-monitoring-overview) | Defender for Endpoint agent. |
| [Scan for system and patch updates](enable-periodic-system-updates) | Relies on [Azure Update Manager VM extension](/en-us/azure/update-manager/workflow-update-manager). |
| [Use free data ingestion benefit](data-ingestion-benefit) | Azure Monitor agent (AMA). |