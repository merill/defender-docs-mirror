---
title: Modify Defender for Servers plan settings in Microsoft Defender for Cloud - Microsoft Defender for Cloud | Microsoft Learn
description: Learn how to configure settings in the Defender for Servers plan in Microsoft Defender for Cloud.
canonicalUrl: https://learn.microsoft.com/en-us/azure/defender-for-cloud/configure-servers-coverage
platformId: ffc7740c-4515-c003-7bd3-ff9919d1061f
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
ms.topic: install-set-up-deploy
ms.date: 2026-12-11T00:00:00Z
ms.custom: msecd-doc-authoring-1032
ai-usage: ai-assisted
document_id: fc264d3c-93a0-957a-38ea-d3e95f26af98
document_version_independent_id: d6bdf8e4-241f-87e0-2029-230bb92a4fe7
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud/configure-servers-coverage.md
site_name: Docs
depot_name: Learn.defender-for-cloud
schema: Conceptual
toc_rel: toc.json
feedback_system: None
asset_id: defender-for-cloud/configure-servers-coverage
moniker_range_name: ''
source_path: defender-for-cloud/configure-servers-coverage.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud/configure-servers-coverage.md
---

# Modify Defender for Servers plan settings in Microsoft Defender for Cloud - Microsoft Defender for Cloud

After [deploying the Defender for Servers plan](tutorial-enable-servers-plan) in Microsoft Defender for Cloud, you can check which machines are protected by the plan, and configure plan settings as needed.

## Check machine protection

Find machines protected by the plan.

1. In Defender for Cloud, select **Inventory**.
2. In the **Resource Type** query, you can filter the inventory to narrow down results to resources supported by Defender for Servers. For example:

    - Use the **Resource type** query to find virtual machines, AWS EC2 instances, and GCP Compute instances.
    - Use the **Environment** query to narrow down to Azure, AWS, or GCP resources.
3. In the virtual machine list, review the **Defender for Cloud** column:

    [![Screenshot that shows you where to select Inventory from the main menu.](media/configure-servers-coverage/select-inventory.png)](media/configure-servers-coverage/select-inventory.png#lightbox)
4. If the column setting is **On**, then Defender for Cloud is enabled, along with any plans switched on in Defender for Cloud, including Defender for Servers.

You can also check protection coverage for all subscriptions and resources using the [Coverage workbook](custom-dashboards-azure-workbooks#coverage-workbook).

## Modify plan settings

Some features are turned on by default when you enable Defender for Servers. You can modify plan features manually as follows:

1. In subscription enabled for Defender for Cloud, select **Environment settings**.
2. Locate Defender for Servers and select **Settings**.
3. In **Settings and monitoring**, select the setting you want to modify.

    | **Feature** | **Details** | **Modify plan** |
    | --- | --- | --- |
    | **Vulnerability assessment** | When you enable Defender for Servers Plan 1 (P1) or Plan 2 (P2), [vulnerability scanning](auto-deploy-vulnerability-assessment) is enabled by default. | [Manually configure](deploy-vulnerability-assessment-defender-vulnerability-management) vulnerability scanning settings. |
    | **Endpoint protection** | Defender for Servers Plan 1 (P1) and Plan 2 (P2) include Microsoft Defender for Endpoint (MDE) protection for [servers running supported operating systems](support-matrix-defender-for-servers#operating-system-eligibility-for-mde-provisioning). The endpoint-protection setting controls MDE provisioning. Windows workstation operating systems aren't automatically onboarded through Defender for Servers; use the appropriate MDE workstation onboarding method and license. See [workstation guidance](tutorial-enable-servers-plan#workstation-operating-systems) and the [billing policy change](release-notes#defender-for-servers-changes-to-automatic-provisioning-following-the-new-billing-policy). | [Turn endpoint protection on and off](enable-defender-for-endpoint) in a plan. |
    | **Agentless scanning** | [Agentless scanning](concept-agentless-data-collection) provides a number of scanning capabilities. It's enabled by default when Defender for Servers Plan 2 (or the Defender Cloud Security Posture Management (CSPM) plan) is turned on. | [Turn agentless scanning on and off](enable-agentless-scanning-vms), and [exclude machines from agentless scanning](exclude-machines-agentless-scanning). |
    | **File integrity monitoring** | When you enable Defender for Servers Plan 2, you can turn on file integrity monitoring. It's not turned on by default | [Learn about](file-integrity-monitoring-compare-baselines) and [enable](file-integrity-monitoring-enable-defender-endpoint) file integrity monitoring |