---
title: Plan a Defender for Servers deployment - Microsoft Defender for Cloud | Microsoft Learn
description: Design a solution to protect on-premises and multicloud servers with Microsoft Defender for Servers.
canonicalUrl: https://learn.microsoft.com/en-us/azure/defender-for-cloud/plan-defender-for-servers
platformId: 3ad6b622-e048-e66d-eca5-5c6187662fdf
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
document_id: 7f4c46df-42d0-b015-eec8-b670bbeb2844
document_version_independent_id: 7559f935-99aa-0e34-db90-03f255c5513c
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud/plan-defender-for-servers.md
site_name: Docs
depot_name: Learn.defender-for-cloud
schema: Conceptual
toc_rel: toc.json
feedback_system: None
asset_id: defender-for-cloud/plan-defender-for-servers
moniker_range_name: ''
source_path: defender-for-cloud/plan-defender-for-servers.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud/plan-defender-for-servers.md
---

# Plan a Defender for Servers deployment - Microsoft Defender for Cloud

The Defender for Servers plan in Microsoft Defender for Cloud reduces security risk by providing actionable recommendations to improve and remediate machine security posture. Defender for Servers also helps protect machines against real-time security threats and attacks.

This guide helps you design and plan an effective Defender for Servers deployment.

## About this guide

The intended audience of this guide includes cloud solution and infrastructure architects, security architects and analysts, and anyone involved in protecting cloud and hybrid servers and workloads.

The guide answers these questions:

- What does Defender for Servers do and how is it deployed?
- Where is my data stored and when do I need a Log Analytics workspace?
- How do I control access to Defender for Servers resources?
- Which Defender for Servers plan should I choose, and where should I deploy the plan?
- What agents and extensions are needed in my deployment?
- How do I scale a deployment?

## Before you begin

Before you begin deployment planning:

- Learn more about [Defender for Cloud](defender-for-cloud-introduction) capabilities, and [review pricing details](https://azure.microsoft.com/pricing/details/defender-for-cloud/).
- [Get an overview](defender-for-servers-overview) of Defender for Servers.
- Review operating-system eligibility. Following the November 2026 billing policy update, Windows workstation operating systems aren't automatically onboarded through Defender for Servers. See [supported server operating systems](support-matrix-defender-for-servers#operating-system-eligibility-for-mde-provisioning), [workstation guidance](tutorial-enable-servers-plan#workstation-operating-systems), and the [billing policy update](release-notes#defender-for-servers-changes-to-automatic-provisioning-following-the-new-billing-policy).
- If you're deploying for AWS machines or GCP projects, review the [multicloud planning guide](plan-multicloud-security-get-started).
- Onboarding AWS/GCP and on-premises machines as Azure Arc VMs ensures that you can use all features in Defender for Servers. Before you begin planning, learn more about [Azure Arc](/en-us/azure/azure-arc/overview).

## Deployment steps

The following table summarizes Defender for Servers deployment steps.

| **Step** | **Details** | **Outcome** |
| --- | --- | --- |
| **Connect AWS/GCP machines** | To protect AWS and GCP machines with Defender for Servers, [connect AWS accounts](quickstart-onboard-aws) and [GCP projects](quickstart-onboard-gcp) to Defender for Cloud. You can enable Defender for Cloud plans, including Defender for Servers, as part of the connection process. To take full advantage of Defender for Servers features, we recommend onboarding AWS and GCP machines as Azure Arc VMs. Installation of the Azure Arc agent is available as part of the connection process. | AWS and GCP machines are successfully onboarded to Defender for Cloud. |
| **Connect on-premises machines** | To protect on-premises machines, we recommend [onboarding on-premises machines as Azure Arc VMs](quickstart-onboard-machines). You can [directly onboard on-premises machines to Defender for Cloud](onboard-machines-with-defender-for-endpoint). However, with direct onboarding you won't have full access to Defender for Servers Plan 2 features. | On-premises machines are successfully onboarded to Defender for Cloud |
| **Review operating-system eligibility** | Confirm that machines intended for Defender for Servers automatic provisioning run [supported server operating systems](support-matrix-defender-for-servers#operating-system-eligibility-for-mde-provisioning). For Windows workstations, use a Defender for Endpoint workstation onboarding method and license. See the [billing policy update](release-notes#defender-for-servers-changes-to-automatic-provisioning-following-the-new-billing-policy). | Provisioning and licensing workflows match each machine's operating-system classification. |
| **Enable Defender for Servers** | [Deploy a Defender for Servers plan](tutorial-enable-servers-plan). | Defender for Servers starts protecting [servers running supported operating systems](support-matrix-defender-for-servers#operating-system-eligibility-for-mde-provisioning) within the deployment scope. |
| **Take advantage of free data ingestion** | To take advantage of 500 MB of free daily ingestion per node for eligible security data, enable Defender for Servers Plan 2 on the Log Analytics workspace to which the machines report. Data must be collected through a supported method, such as Azure Monitor Agent (AMA). Creating a data collection rule alone doesn't enable the benefit. For more information, see [Defender for Servers data ingestion benefit](data-ingestion-benefit). | Free daily ingestion is configured for supported data types. |
| **Prepare for OS assessment** | For Defender for Servers Plan 2 to [assess operation system configuration settings](operating-system-misconfiguration) against compute security baselines in Microsoft Cloud Security Benchmark, machines must be running the Azure Policy machine configuration extension. [Learn more](security-baseline-guest-configuration) about setting up the extension. | Defender for Servers Plan 2 collects OS configuration information for assessment. |
| **Set up file integrity monitoring** | After enabling Defender for Servers Plan 2, you [set up file integrity monitoring after enabling the plan](file-integrity-monitoring-overview). You need a Log Analytics workspace for file integrity monitoring. You can use an existing workspace, or create a new workspace when you configure the feature. | Defender for Servers monitors critical file changes. |