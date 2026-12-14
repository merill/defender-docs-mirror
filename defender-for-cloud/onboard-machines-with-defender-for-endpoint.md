---
title: Use Direct onboarding for servers - Microsoft Defender for Cloud | Microsoft Learn
description: Associate existing endpoint-protected servers with Defender for Servers and review the affected population.
canonicalUrl: https://learn.microsoft.com/en-us/azure/defender-for-cloud/onboard-machines-with-defender-for-endpoint
platformId: 301d6f11-4fa0-764c-d257-a94d471374b3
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
ms.topic: how-to
ms.custom: msecd-doc-authoring-1032
ms.date: 2026-12-11T00:00:00Z
ai-usage: ai-assisted
document_id: 83692c99-fa1a-4cfc-f334-c43aaea4b3d9
document_version_independent_id: 7ec06c35-846b-5f11-33f7-01fc5e6039be
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud/onboard-machines-with-defender-for-endpoint.md
site_name: Docs
depot_name: Learn.defender-for-cloud
schema: Conceptual
toc_rel: toc.json
feedback_system: None
asset_id: defender-for-cloud/onboard-machines-with-defender-for-endpoint
moniker_range_name: ''
source_path: defender-for-cloud/onboard-machines-with-defender-for-endpoint.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud/onboard-machines-with-defender-for-endpoint.md
---

# Use Direct onboarding for servers - Microsoft Defender for Cloud

Direct onboarding brings servers already protected by Microsoft Defender for Endpoint into the cloud security experience in Microsoft Defender. It complements your protected Azure subscriptions and connected AWS and GCP environments by adding individual servers outside them. These servers can be on-premises, in Azure, AWS, GCP, or another cloud. For details, see Who is affected.

With [Defender for Servers Plan 1](defender-for-servers-overview#plan-protection-features), you get server security capabilities, including endpoint detection and response, and pay per server-hour. Your existing Defender for Endpoint agent and configuration stay the same.

Defender for Servers charges are billed through an Azure subscription you select, called the designated subscription. For non-Azure servers, Direct onboarding creates individual mirrored Azure assets; the servers themselves don't move or change subscriptions. Azure servers stay in their existing subscriptions, which continue to bill their Azure usage and workloads.

Direct onboarding doesn't cancel an existing prepaid Defender for Endpoint for Servers license. See Billing for how to request an adjustment.

Note

To connect your non-Azure machines via Azure Arc, see [Connect on-premises servers to Defender for Servers](quickstart-onboard-machines).

## Who is affected

Important

The setting applies tenant-wide to existing and future supported servers onboarded to Defender for Endpoint that aren't in an Azure subscription with Defender for Servers enabled and aren't onboarded through a multicloud connector. This includes on-premises servers and servers in Azure, AWS, GCP, and other clouds. Servers onboarded through Direct onboarding are billed hourly for Defender for Servers through the designated subscription. You can't select individual servers or limit it to a pilot group.

Review the full affected population before enabling the setting, including servers with an existing Azure Arc connection.

## Prerequisites

- Servers must have the Defender for Endpoint agent installed and be [onboarded to Defender for Endpoint](/en-us/defender-endpoint/onboard-server). Direct onboarding doesn't install the agent.
- Servers meet [Defender for Endpoint requirements](/en-us/defender-endpoint/minimum-requirements) and report healthy telemetry.
- The selected Azure subscription and Defender for Endpoint use the same Microsoft Entra tenant.
- You have the **Owner** role on the selected Azure subscription and the **Security Administrator** role or a higher-privileged role in Microsoft Entra ID.
- Review connection limits to confirm this method meets your needs.

## Billing

Direct onboarding doesn't move your existing Defender for Endpoint license or deployment. When a server's Defender for Endpoint sensor is connected through Direct onboarding, Defender for Servers Plan 1 charges are billed per server-hour through the designated subscription, regardless of where the server runs.

For an Azure server, Direct onboarding doesn't change where its Azure usage and workloads are billed:

| Charge | Subscription billed |
| --- | --- |
| Defender for Servers Plan 1 through Direct onboarding | The designated subscription selected for Direct onboarding. |
| Azure server usage and workloads | The subscription containing the Azure server, according to its billing arrangement. |

Direct onboarding doesn't cancel a standalone prepaid Microsoft Defender for Endpoint for Servers license. To account for that license against your hourly Defender for Servers charges and avoid paying twice for Defender for Endpoint, open a support request for a billing adjustment. The adjustment takes effect when approved and isn't retroactive. Follow the [steps to request a discount](faq-defender-for-servers#can-i-get-a-discount-if-i-already-have-a-microsoft-defender-for-endpoint-license-).

## Configure Direct onboarding

To enable Direct onboarding in the Azure portal:

1. Sign in to [Environment settings in the Azure portal](https://ms.portal.azure.com/#view/Microsoft_Azure_Security/SecurityMenuBlade/%7E/EnvironmentSettings).
2. Select **Direct onboarding**.
3. Set **Direct onboarding** to **On**.
4. Select the designated subscription for servers onboarded through Defender for Endpoint.
5. Select **Save**.

Non-Azure servers might take up to 24 hours to appear in the selected subscription.

## Verify Direct onboarding

1. In Defender, confirm that affected servers are represented as individual servers under the designated subscription with Defender for Servers Plan 1. For non-Azure servers, these are mirrored assets; Direct onboarding doesn't connect the AWS or GCP environment.
2. Check endpoint health separately using the [onboarding checks](/en-us/defender-endpoint/onboard-server#verify-onboarding).
3. Check for duplicate records. Keep the endpoint agent current; older versions can interfere with correlation when a server uses multiple connection methods.

The following minimum agent versions help Defender correlate servers that use multiple connection methods:

| Operating system | Minimum agent version |
| --- | --- |
| Windows Server 2019 and later | 10.8555 |
| Windows Server 2016 or Windows Server 2012 R2 ([modern, unified solution](/en-us/defender-endpoint/onboard-server#functionality-in-the-modern-unified-solution-for-windows-server-2016-and-windows-server-2012-r2)) | 10.8560 |
| Linux (AMD64) | 30.101.23052.009 |
| Linux (ARM64) | 30.101.25022.004 |

## Feature limits

Direct onboarding uses the existing Defender for Endpoint agent, whether servers are on-premises or in a cloud environment. For AWS or GCP servers onboarded through a multicloud connector, use Azure Arc to access Arc-dependent capabilities.

Direct onboarding doesn't provide Azure management capabilities such as Azure Policy or Guest Configuration. Continue to manage endpoint settings through your existing supported tools.

### Manage security settings

| Server type | Management options |
| --- | --- |
| **Windows Server** | [Defender for Endpoint security settings management](/en-us/defender-endpoint/mde-security-settings-management)[Configuration Manager](/en-us/intune/configmgr/protect/deploy-use/defender-advanced-threat-protection)[Group Policy](/en-us/defender-endpoint/use-group-policy-microsoft-defender-antivirus)[PowerShell](/en-us/powershell/module/defender/)[WMI](/en-us/defender-endpoint/use-wmi-microsoft-defender-antivirus) |
| **Linux Server** | [Defender for Endpoint security settings management](/en-us/defender-endpoint/mde-security-settings-management)[Configure security settings in Defender for Endpoint on Linux](/en-us/defender-endpoint/linux-preferences) |