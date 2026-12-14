---
title: Azure Monitor Agent (AMA) in Microsoft Defender for Cloud - Microsoft Defender for Cloud | Microsoft Learn
description: Learn how Microsoft Defender for Cloud uses the Azure Monitor Agent (AMA) for Defender for SQL Servers on Machines and the free data ingestion benefit in Defender for Servers Plan 2.
canonicalUrl: https://learn.microsoft.com/en-us/azure/defender-for-cloud/auto-deploy-azure-monitoring-agent
platformId: 2a000314-5b0f-1b74-7482-335656ac6e8c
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
ms.custom: template-how-to, msecd-doc-authoring-1013
ai-usage: ai-assisted
document_id: bb7752d3-bb10-69e8-7595-4e018c9c6783
document_version_independent_id: daf31d82-7978-b665-9d08-4d05595ed0a2
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud/auto-deploy-azure-monitoring-agent.md
site_name: Docs
depot_name: Learn.defender-for-cloud
schema: Conceptual
toc_rel: toc.json
feedback_system: None
asset_id: defender-for-cloud/auto-deploy-azure-monitoring-agent
moniker_range_name: ''
source_path: defender-for-cloud/auto-deploy-azure-monitoring-agent.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud/auto-deploy-azure-monitoring-agent.md
---

# Azure Monitor Agent (AMA) in Microsoft Defender for Cloud - Microsoft Defender for Cloud

Microsoft Defender for Cloud uses the Azure Monitor Agent (AMA) to:

- Protect databases in the Defender for SQL Servers on Machines plan.
- Take advantage of the [free data ingestion](data-ingestion-benefit) benefit provided in Defender for Servers Plan 2.

## AMA in Defender for SQL Servers on Machines

Defender for SQL Servers on Machines uses the AMA to collect machine information for posture assessment. This data helps detect misconfigurations and prevent attacks.

- The AMA replaces the Log Analytics agent (also known as the Microsoft Monitoring Agent (MMA)) that the plan previously used.
- The MMA is deprecated. If you're using MMA, migrate to AMA by using the [auto-provisioning instructions for Defender for SQL Servers on Machines](defender-for-sql-autoprovisioning).

Important

The AMA configuration for SQL Servers on Machines applies only to government clouds.

Autoprovisioning for the AMA is turned on by default when you enable the database plan. You can turn automatic provisioning off and on as needed.

The AMA is implemented as a virtual machine extension, but you can deploy it in other ways. For deployment options, see [Monitor virtual machines with Azure Monitor agent](/en-us/azure/azure-monitor/vm/monitor-virtual-machine-agent).