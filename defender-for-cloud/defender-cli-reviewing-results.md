---
title: Review CI/CD Pipeline Results in Cloud Security Explorer - Microsoft Defender for Cloud | Microsoft Learn
description: Learn how to use Cloud Security Explorer in Microsoft Defender for Cloud to review CI/CD pipeline results and map them to container images effectively.
canonicalUrl: https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-cli-reviewing-results
platformId: 46ae146d-3a4d-4416-cfc9-7074d81ff89d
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
ms.date: 2025-11-06T00:00:00Z
ms.topic: concept-article
ai-usage: ai-assisted
document_id: a8699191-7c80-a372-c7ea-b1961073c85f
document_version_independent_id: 6e8d3a3e-5be7-d08c-fdd0-f38c373c0ee7
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud/defender-cli-reviewing-results.md
site_name: Docs
depot_name: Learn.defender-for-cloud
schema: Conceptual
toc_rel: toc.json
feedback_system: None
asset_id: defender-for-cloud/defender-cli-reviewing-results
moniker_range_name: ''
source_path: defender-for-cloud/defender-cli-reviewing-results.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud/defender-cli-reviewing-results.md
---

# Review CI/CD Pipeline Results in Cloud Security Explorer - Microsoft Defender for Cloud

After your CI/CD pipeline completes a scan with Defender for Cloud CLI, you can review the results in Cloud Security Explorer. Cloud Security Explorer lets you query and visualize the relationship between your CI/CD pipelines and container images, helping you identify vulnerabilities and track security findings across your DevOps environment.

## Query pipeline results

1. After the pipeline runs successfully, go to Microsoft Defender for Cloud.
2. In the **Defender for Cloud** menu, select **Cloud Security Explorer**.
3. Select **Select resource types** dropdown, select **DevOps**, and then select **Done**.

    ![Screenshot of CI/CD pipeline in Cloud Security Explorer.](media/cli-cicd/cloud-security-explorer.png)
4. Select the + icon to add new search criteria.

    ![Screenshot of new search in Cloud Security Explorer.](media/cli-cicd/cloud-security-explorer-search.png)
5. Choose the **Select condition** dropdown. Then select **Data**, and then select **Pushes**.

    ![Screenshot of selecting condition Cloud Security Explorer.](media/cli-cicd/cloud-security-explorer-push.png)
6. Choose the **Select resource types** dropdown. Then select **Containers**, then **Container Images**, and then select **Done**.

    ![Screenshot of selecting container images in Cloud Security Explorer.](media/cli-cicd/cloud-security-explorer-containers.png)
7. Select the scope you selected during the creation of the integration in Environment settings.

    ![Screenshot of selecting scope in Cloud Security Explorer.](media/cli-cicd/cloud-security-explorer-scope.png)
8. Select **Search**.

    ![Screenshot of CI/CD pipeline in Cloud Security Explorer.](media/cli-cicd/cloud-security-explorer.png)
9. See the results of pipeline to images mapping.

## Correlate with monitored containers

1. In Cloud Security Explorer, enter the following query: **CI/CD Pipeline** -&gt; **Pipeline** + **Container Images** -&gt; **Contained in** + **Container registries (group)**.
2. Review the resource names to see the container mapping.