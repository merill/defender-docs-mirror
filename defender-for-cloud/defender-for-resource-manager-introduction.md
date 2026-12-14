---
title: Microsoft Defender for Resource Manager - Benefits and Features - Microsoft Defender for Cloud | Microsoft Learn
description: Learn about the benefits and features of Microsoft Defender for Resource Manager to protect your Azure resources from potential threats.
canonicalUrl: https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-resource-manager-introduction
platformId: 34c8fad8-5398-188a-9d06-b7e08d15a9a0
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
breadcrumb_path: /azure/breadcrumb/defender-for-cloud/toc.json
feedback_help_link_url: https://techcommunity.microsoft.com/t5/microsoft-defender-for-cloud/bd-p/MicrosoftDefenderCloud
feedback_help_link_type: ask-the-community
permissioned-type: public
feedback_product_url: ''
adobe-target: true
author: CESANU
ms.author: cesanu
ms.service: defender-for-cloud
ms.date: 2026-11-09T00:00:00Z
ms.topic: overview
ai-usage: ai-assisted
document_id: 8f7f60aa-9d64-43a9-e3e6-bb2e0e5c4492
document_version_independent_id: 34e7b9d4-5fbb-3122-a45d-8349110a8807
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud/defender-for-resource-manager-introduction.md
site_name: Docs
depot_name: Learn.defender-for-cloud
schema: Conceptual
toc_rel: toc.json
feedback_system: None
asset_id: defender-for-cloud/defender-for-resource-manager-introduction
moniker_range_name: ''
source_path: defender-for-cloud/defender-for-resource-manager-introduction.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud/defender-for-resource-manager-introduction.md
---

# Microsoft Defender for Resource Manager - Benefits and Features - Microsoft Defender for Cloud

[Azure Resource Manager](/en-us/azure/azure-resource-manager/management/overview) is the deployment and management service for Azure. It provides a management layer that enables you to create, update, and delete resources in your Azure account. You use management features, like access control, locks, and tags, to secure and organize your resources after deployment.

The cloud management layer is a crucial service connected to all your cloud resources. Because of this, it is also a potential target for attackers. Consequently, we recommend security operations teams monitor the resource management layer closely.

Microsoft Defender for Resource Manager automatically monitors the resource management operations in your organization, whether they're performed through the Azure portal, Azure REST APIs, Azure CLI, or other Azure programmatic clients. Defender for Cloud runs advanced security analytics to detect threats and alerts you about suspicious activity.

## Availability

**Microsoft Defender for Resource Manager** is billed as shown on the [pricing page](https://azure.microsoft.com/pricing/details/defender-for-cloud/). You can also [estimate costs with the Defender for Cloud cost calculator](cost-calculator).

For cloud availability, see the [Defender for Cloud support matrices for Azure commercial/other clouds](support-matrix-defender-for-cloud).

## What are the benefits of Microsoft Defender for Resource Manager?

Microsoft Defender for Resource Manager protects against issues including:

- **Suspicious resource management operations**, such as operations from malicious IP addresses, disabling antimalware, and suspicious scripts running in VM extensions
- **Use of exploitation toolkits** like Microburst or PowerZure (supported in certain versions)
- **Lateral movement** from the Azure management layer to the Azure resources data plane

![Azure Resource Manager overview diagram.](media/defender-for-resource-manager-introduction/consistent-management-layer-with-defender.png)

An overview of the detections provided by Microsoft Defender for Resource Manager is on the [Resource Manager detections overview](alerts-resource-manager).