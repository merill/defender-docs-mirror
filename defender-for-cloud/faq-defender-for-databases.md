---
title: Common Questions - Defender for Databases - Microsoft Defender for Cloud | Microsoft Learn
description: Get answers to frequently asked questions about Microsoft Defender for Databases.
canonicalUrl: https://learn.microsoft.com/en-us/azure/defender-for-cloud/faq-defender-for-databases
platformId: b61581fb-2513-b33f-7b7f-cdd9c47c636c
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: faq
summary: <p>Get answers to common questions about Microsoft Defender for Databases.</p>
schema: FAQ
breadcrumb_path: /azure/breadcrumb/defender-for-cloud/toc.json
feedback_help_link_url: https://techcommunity.microsoft.com/t5/microsoft-defender-for-cloud/bd-p/MicrosoftDefenderCloud
feedback_help_link_type: ask-the-community
permissioned-type: public
feedback_product_url: ''
adobe-target: true
author: CESANU
ms.author: cesanu
ms.service: defender-for-cloud
ms.topic: faq
ms.date: 2025-05-18T00:00:00Z
document_id: 44b778d4-d34f-01bd-d6ca-993c70a5e976
document_version_independent_id: a3009f44-5891-64cf-4ad3-1a72d74e8c76
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud/faq-defender-for-databases.yml
site_name: Docs
depot_name: Learn.defender-for-cloud
toc_rel: toc.json
feedback_system: None
asset_id: defender-for-cloud/faq-defender-for-databases
moniker_range_name: ''
source_path: defender-for-cloud/faq-defender-for-databases.yml
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud/faq-defender-for-databases.yml
---

# Common Questions - Defender for Databases - Microsoft Defender for Cloud

Get answers to common questions about Microsoft Defender for Databases.

## Is there a performance effect from deploying Microsoft Defender for SQL Servers on Machines?

Microsoft Defender for SQL Servers on Machines focuses on security, but it has a split architecture to balance data uploading and speed with performance:

- Some of our detectors, including an [Extended Events trace](/en-us/azure/azure-sql/database/xevent-db-diff-from-svr) named `SQLAdvancedThreatProtectionTraffic`, run on the machine for real-time speed advantages.
- Other detectors run in the cloud to spare the machine from heavy computational loads.

Lab tests of our solution showed CPU usage averaging 3% for peak slices, compared against benchmark loads. An analysis of our current user data shows a negligible effect on CPU and memory usage.

Performance always varies between environments, machines, and loads. These statements serve as a general guideline, not a guarantee for any individual deployment.

## What happens to the old scan results and baselines after I switch to express configuration?

Old results and baseline settings remain available on your storage account, but they won't be updated or used by the system. You don't need to maintain these files for SQL vulnerability assessment to work after you switch to express configuration, but you can keep your old baseline definitions for future reference.

When express configuration is enabled, you don't have direct access to the result and baseline data because it's stored on internal Microsoft storage.

## Why is my Azure SQL server marked as unhealthy for "SQL servers should have vulnerability assessment configured," even though I set it up properly by using classic configuration?

The policy behind this recommendation checks for the existence of subassessments for the server. With classic configuration, system databases are scanned only if at least one user database exists. A server without any user databases doesn't have scans or reported scan results, which causes the policy to remain unhealthy.

Switching to express configuration mitigates the issue by enabling scheduled and manual scans for system databases.

## Can I set up recurring scans with express configuration?

Express configuration automatically sets up recurring scans for all databases under your server. This behavior is the default, and it isn't configurable at the server or database level.

## Is there a way with express configuration to get the weekly email report that's provided in classic configuration?

You can use workflow automation and Logic Apps email scheduling, by following the Microsoft Defender for Cloud processes:

- Time-based triggers
- Scan-based triggers
- Support for disabled rules

## Why can't I set database policies anymore?

The SQL vulnerability assessment reports all vulnerabilities and misconfigurations in your environment, so including all databases is helpful. Defender for SQL Servers on Machines is billed per server, not per database.

## Can I revert to classic configuration?

Yes. You can revert to classic configuration by using the existing REST APIs and PowerShell cmdlets. When you revert to classic configuration, a notification appears in the Azure portal for changing to express configuration.

## Will express configuration become available for other types of SQL?

Stay tuned for updates!

## Can I choose which experience is the default?

No. Express configuration is the default for every new, supported Azure SQL database.

## Does express configuration change scanning behavior?

No, express configuration provides the same scanning behavior and performance.

## Does express configuration have any effect on pricing?

Express configuration doesn't require a storage account, so you don't need to pay extra storage fees unless you choose to keep old scan and baseline data.

## What does the 1-MB cap per rule mean?

Any individual rule can't produce results that are more than 1 MB. When results for the rule reach that limit, they stop. You can't set a baseline for the rule, the rule isn't included in the overall recommendation health, and the results appear as **Not applicable**.

## After I enable Microsoft Defender for SQL Servers on Machines, how long do I need to wait to see a successful deployment?

It takes approximately 30 minutes to update the protection status via the SQL IaaS Agent Extension, assuming that all the prerequisites are fulfilled.

## How does Defender for SQL Servers on Machines collect logs from the SQL server?

Defender for SQL Servers on Machines uses Extended Events, beginning with SQL Server 2017. On previous versions of SQL Server, Defender for SQL Servers on Machines collects the logs by using the SQL Server audit logs.