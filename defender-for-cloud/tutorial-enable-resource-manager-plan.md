---
title: Protect your resources with the Resource Manager plan - Microsoft Defender for Cloud | Microsoft Learn
description: Learn how to enable the Defender for Resource Manager plan on your Azure subscription for Microsoft Defender for Cloud.
canonicalUrl: https://learn.microsoft.com/en-us/azure/defender-for-cloud/tutorial-enable-resource-manager-plan
platformId: 40a17164-6542-b9f7-3295-1c88fe20fa68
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
ms.topic: install-set-up-deploy
ms.date: 2025-05-13T00:00:00Z
ai-usage: ai-assisted
document_id: 36b32e85-75a0-a61f-6ccc-b949f3f6c0db
document_version_independent_id: b5fae97e-cc6d-da2f-8a0f-2bd7eaa80e67
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud/tutorial-enable-resource-manager-plan.md
site_name: Docs
depot_name: Learn.defender-for-cloud
schema: Conceptual
toc_rel: toc.json
feedback_system: None
asset_id: defender-for-cloud/tutorial-enable-resource-manager-plan
moniker_range_name: ''
source_path: defender-for-cloud/tutorial-enable-resource-manager-plan.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud/tutorial-enable-resource-manager-plan.md
---

# Protect your resources with the Resource Manager plan - Microsoft Defender for Cloud

[Azure Resource Manager](/en-us/azure/azure-resource-manager/management/overview) is the deployment and management service for Azure. It provides a management layer that enables you to create, update, and delete resources in your Azure account. You use management features, like access control, locks, and tags, to secure and organize your resources after deployment.

Microsoft Defender for Resource Manager automatically monitors the resource management operations in your organization, whether they're performed through the Azure portal, Azure REST APIs, Azure CLI, or other Azure programmatic clients. Defender for Cloud runs advanced security analytics to detect threats and alerts you about suspicious activity.

Learn more about [Microsoft Defender for Resource Manager](defender-for-resource-manager-introduction).

You can learn more about Defender for Resource Manager's pricing on [the pricing page](https://azure.microsoft.com/pricing/details/defender-for-cloud/). You can also [estimate costs with the Defender for Cloud cost calculator](cost-calculator).

## Prerequisites

- You need a Microsoft Azure subscription. If you don't have an Azure subscription, you can [sign up for a free subscription](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).
- You must [enable Microsoft Defender for Cloud](get-started#enable-defender-for-cloud-on-your-azure-subscription) on your Azure subscription.

## Enable the Resource Manager plan

Microsoft Defender for Resource Manager automatically monitors the resource management operations in your organization, whether they're performed through the Azure portal, Azure REST APIs, Azure CLI, or other Azure programmatic clients. Defender for Cloud runs advanced security analytics to detect threats and alerts you about suspicious activity.

**To enable the Defender for Resource Manager plan on your subscription**:

1. Sign in to the [Azure portal](https://portal.azure.com).
2. Search for and select **Microsoft Defender for Cloud**.
3. In the Defender for Cloud menu, select **Environment settings**.
4. Select the relevant subscription.
5. On the Defender plans page, toggle the Resource Manager plan to **On**.

    [![Screenshot of the Defender for Cloud plans that shows where to enable the Resource Manager plan toggle.](media/tutorial-enable-resource-manager-plan/enable-resource-manager.png)](media/tutorial-enable-resource-manager-plan/enable-resource-manager.png#lightbox)
6. Select **Save**.

## View your current coverage

Defender for Cloud provides access to [workbooks](custom-dashboards-azure-workbooks) through [Azure workbooks](/en-us/azure/azure-monitor/visualize/workbooks-overview). Workbooks are customizable reports that provide insights into your security posture.

The [coverage workbook](custom-dashboards-azure-workbooks#coverage-workbook) helps you understand your current coverage by showing which plans are enabled on your subscriptions and resources.