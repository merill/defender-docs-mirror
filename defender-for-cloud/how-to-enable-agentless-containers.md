---
title: Onboard agentless containers for CSPM - Microsoft Defender for Cloud | Microsoft Learn
description: Learn how to onboard agentless containers in Defender CSPM.
canonicalUrl: https://learn.microsoft.com/en-us/azure/defender-for-cloud/how-to-enable-agentless-containers
platformId: 15606799-e2ea-7218-0040-044d8685437b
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
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1013
document_id: 4c49c395-c030-28ce-21b6-ad01773fd510
document_version_independent_id: d2930612-c881-1fc7-101b-f91cabd05338
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud/how-to-enable-agentless-containers.md
site_name: Docs
depot_name: Learn.defender-for-cloud
schema: Conceptual
toc_rel: toc.json
feedback_system: None
asset_id: defender-for-cloud/how-to-enable-agentless-containers
moniker_range_name: ''
source_path: defender-for-cloud/how-to-enable-agentless-containers.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud/how-to-enable-agentless-containers.md
---

# Onboard agentless containers for CSPM - Microsoft Defender for Cloud

Enable agentless container posture in Defender CSPM to gain visibility into Kubernetes clusters and container images without deploying agents.

Agentless container posture is available for Azure, AWS, and GCP environments. This article walks you through enabling agentless container posture in each supported cloud so you can discover running containers, assess vulnerabilities in container registries, and analyze Kubernetes cluster configurations.

## Prerequisites

- [Defender CSPM plan is enabled for your environment](connect-azure-subscription).

## How to onboard agentless container posture in Defender CSPM

Use the following steps to onboard agentless container posture in Defender CSPM for your cloud environment.

# [Azure](#tab/azure)
1. Sign in to the [Azure portal](https://portal.azure.com).
2. Go to **Microsoft Defender for Cloud** &gt; **Environment settings**.
3. Select the relevant subscription.
4. Under **Defender plans**, locate **Defender CSPM**.
5. Select **Settings**.
6. Enable the following settings:

    - **Kubernetes API access**
    - **Registry access**
7. Select **Continue**.
8. Select **Save**.

# [AWS](#tab/aws)
1. Sign in to the [Azure portal](https://portal.azure.com).
2. Go to **Microsoft Defender for Cloud** &gt; **Environment settings**.
3. Select the relevant AWS connector.
4. Under **Defender plans**, locate **Defender CSPM**.
5. Select **Settings**.
6. Enable the following settings:

    - **Kubernetes API access**
    - **Registry access**

    [![Screenshot of the Defender CSPM plan configuration for AWS showing Kubernetes API access and Registry access enabled.](media/concept-agentless-containers/toggle-on-components-amazon.png)](media/concept-agentless-containers/toggle-on-components-amazon.png#lightbox)
7. Select **Continue**.
8. Select **Save**.
9. Select **Next: Configure access**.
10. Redeploy the CloudFormation or Terraform template.
11. Select **Next: Review and generate**.
12. Select **Update**.

# [GCP](#tab/gcp)
1. Sign in to the [Azure portal](https://portal.azure.com).
2. Go to **Microsoft Defender for Cloud** &gt; **Environment settings**.
3. Select the relevant GCP connector.
4. Under **Defender plans**, locate **Defender CSPM**.
5. Select **Settings**.
6. Enable the following settings:

    - **Kubernetes API access**
    - **Registry access**

    [![Screenshot of the Defender CSPM plan configuration for GCP showing Kubernetes API access and Registry access enabled.](media/concept-agentless-containers/toggle-on-components-google.png)](media/concept-agentless-containers/toggle-on-components-google.png#lightbox)
7. Select **Continue**.
8. Select **Save**.
9. Select **Next: Configure access**.
10. Redeploy the Cloud Shell or Terraform template.
11. Select **Next: Review and generate**.
12. Select **Update**.

Note

Kubernetes API access uses Azure Kubernetes Service (AKS) trusted access, a feature that lets Azure resources securely access AKS clusters. For more information, see [Enable Azure resources to access Azure Kubernetes Service (AKS) clusters using Trusted Access](/en-us/azure/aks/trusted-access-feature).

---