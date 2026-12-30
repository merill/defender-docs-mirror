---
title: Guide to build and publish Microsoft Sentinel SIEM solutions | Microsoft Learn
description: This article walks you through the entire lifecycle of how to build and publish solutions to Microsoft Sentinel.
canonicalUrl: https://learn.microsoft.com/en-us/azure/sentinel/isv/sentinel-integration-guide
platformId: d582e4e9-6c2c-b495-d91b-1c3eedab4cec
locale: en-us
uhfHeaderId: azure
page_type: conceptual
author: yohasson
ms.author: yohasson
breadcrumb_path: ../breadcrumb/toc.json
feedback_help_link_url: https://learn.microsoft.com/answers/tags/423/microsoft-sentinel/
feedback_help_link_type: get-help-at-qna
feedback_product_url: https://feedback.azure.com/d365community/forum/79b1327d-d925-ec11-b6e6-000d3a4f06a4
feedback_system: Standard
learn_banner_products: azure
permissioned-type: public
recommendations: true
recommendation_types:
- Training
- Certification
ms.suite: office
adobe-target: true
ms.service: microsoft-sentinel
ms.subservice: sentinel-siem
search.appverid: met150
ms.reviewer: jesko
ms.topic: concept-article
ms.date: 2026-12-21T00:00:00Z
ai-usage: ai-assisted
document_id: fa6e0697-1566-04ac-bd21-a6c5129cfd34
document_version_independent_id: 37ed03f9-6382-d86d-e677-e636e5075c96
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/sentinel/isv/sentinel-integration-guide.md
site_name: Docs
depot_name: Azure.sentinel-azure
schema: Conceptual
toc_rel: ../toc.json
asset_id: sentinel/isv/sentinel-integration-guide
moniker_range_name: ''
source_path: sentinel/isv/sentinel-integration-guide.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/sentinel/isv/sentinel-integration-guide.md
---

# Guide to build and publish Microsoft Sentinel SIEM solutions

Microsoft Sentinel SIEM includes a range of capabilities that partners can use to create impactful solutions they can publish through Sentinel SIEM Content Hub. By building on top of Sentinel, partners can enable new scenarios that use security data and analytics capabilities to help customers detect and respond to threats.

Plan the content and its Marketplace identity, build a candidate, and collect evidence for review. For a new offer with Defender XDR content, start the **draft offer before packaging**. Preview and publish it only after the solution PR is approved and merged.

## Prerequisites

Before you create and publish a SIEM solution to Azure Commercial Marketplace, join the Microsoft Cloud Partner Program and create an account in Partner Center. See the following resources for more information:

- Join the [Microsoft Cloud Partner Program](https://partner.microsoft.com/).
- Create a [Commercial Marketplace account](/en-us/partner-center/marketplace/create-account) in Partner Center.

## Learn about Microsoft Sentinel

To get started, learn about Microsoft Sentinel, identify the data and functionality you want to create, and find the resources to help you learn about the different capabilities that will help you build solutions that keep your customers secure.

| Step | Description |
| --- | --- |
| **Learn about Sentinel** | Microsoft Sentinel provides threat detection, investigation, response, and proactive hunting for your enterprise. For more information, see [What is Microsoft Sentinel?](../overview). |
| **Identify what to build** | The most important step to a successful integration is deciding which types of content to include in your solution. Explore the following resources to understand Microsoft Sentinel.  For more information, see:[Technology Integration Scenarios with Microsoft Sentinel](siem-components-to-include)[Building Microsoft Sentinel Integrations - Part 1: Onboarding](https://www.youtube.com/watch?v=eK5bmKhy2iI)[Decide which components to include in your solution](siem-components-to-include) |
| **Review the docs** | There's a rich collection of documentation to support with your journey. Here are some key resources to get you started.  For more information, see:[Guide to understand Microsoft Sentinel solution repository in GitHub](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions)[Guide to understand ASIM (Advanced Security Information Model) Schema](/en-us/azure/sentinel/normalization-content)[Guide to understand Kusto query language](/en-us/archive/blogs/msdn/ben/getting-started-with-the-kusto-query-language) |
| **Become a Cloud Partner and create a Publisher Account** | Microsoft Sentinel solutions are published on the Azure Commercial Marketplace. To publish to the marketplace, join the cloud partner program.  For more information, see:[Guide to understand Microsoft commercial marketplace](/en-us/partner-center/marketplace-offers/overview)[Guide to create a commercial marketplace account in Microsoft Partner Center](/en-us/partner-center/account-settings/create-account)[Join ISV Success program](https://www.microsoft.com/isv/offer-benefits)[Sign up for Microsoft for Startups program, if applicable](https://www.microsoft.com/startups) |

## Build your solution

For a new offer with Defender XDR content, create a draft **Azure Application** offer and a **Solution template** plan. Copy the full Customer Usage Attribution ID from Partner Center into `trackingId` in `SolutionMetadata.json`; don't generate a placeholder. For an existing offer, verify the resolved attribution ID. See [Publish SIEM solutions to Microsoft Sentinel](publish-sentinel-solutions#prerequisites).

| Step | Description |
| --- | --- |
| **Provisioning environment** | To help you get started with building and testing your solution, we recommend you sign up for an Azure Free Trial and a Microsoft Sentinel Free Trial.  For more information, see:[Sign up for an Azure Free Trial](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn)[Then sign up for a Microsoft Sentinel Free Trial (Scroll down to 'Free trial')](https://azure.microsoft.com/pricing/details/microsoft-sentinel/) |
| **Complete the training lab** | We highly recommend the training lab to get fully ramped up with Microsoft Sentinel. This lab provides hands-on practical experience for product features, capabilities, and scenarios.  For more information, see:[Complete the Microsoft Sentinel Training Lab](/en-us/azure/sentinel/skill-up-resources) |
| **Build a connector** | Microsoft Sentinel is built on data. Most solutions start with bringing the data from a customer's environment into Microsoft Sentinel. To understand how to build a connector, refer to the following resources.  For more information, see:[Develop a SIEM solution for Microsoft Sentinel](develop-siem-solutions-overview)[Build custom connectors with AI in Microsoft Sentinel](create-custom-connector-builder-agent)[Create a pull codeless connector for Microsoft Sentinel](create-codeless-connector)[Webinar: Creating Data Connectors](https://www.youtube.com/watch?v=wXCh17rgtLU) |
| **Build your SIEM content** | In addition to data, your solution can offer a rich array of other components to help customers get the most out of your data. For example, you can offer detections, workbooks, playbooks, and hunting queries to make your offering readily usable by customers.  For more information, see:[Microsoft Sentinel components and patterns](siem-components-to-include) |
| **Security, privacy and compliance** | For details on Secure Future Initiative (SFI) requirements, see https://aka.ms/securefutureinitiativeFollow the Security Development Lifecycle (SDL) practices for:- Threat modeling- Secure configuration- Dependency hygiene- Penetration testing in coordination with your security team - Use only approved tools for vulnerability tracking and patch management. For more information, see [Microsoft Security Development Lifecycle](https://www.microsoft.com/securityengineering/sdl/) |

## Test your solution

1. Ask **XDR Solution Manager** to inventory the selected content, verify dependencies, and [build a V3.1 candidate](develop-siem-solutions-overview#package-your-solution). Use the equivalent manual commands there if you don't use an agent.
2. [Run the official checks](develop-siem-solutions-overview#run-local-validations) against that candidate without rebuilding it.
3. Use [Qualification](develop-siem-solutions-overview#choose-authoring-or-qualification) to verify installation and behavior in an explicitly approved nonproduction target. If you have only offline results, identify the live checks that didn't run.
4. Open a PR in Azure-Sentinel with [sanitized review evidence](develop-siem-solutions-overview#prepare-qualification-evidence-for-your-pull-request). Address CI and reviewer findings. If the candidate changes, update the affected evidence before merge.

## Publish

After the PR is approved and merged, use the reviewed release package for Marketplace submission.

| Step | Description |
| --- | --- |
| **Complete the offer** | Open the draft offer in Partner Center, confirm its plan and version, and upload the release package. See [Publish SIEM solutions to Microsoft Sentinel](publish-sentinel-solutions). |
| **Test Offer Preview** | We create a version of your offer that is accessible only to the preview audience you specified. Creating a preview offer ensures that specific audiences test your solution before your solution is broadly shared with all customers. We recommend keeping your solution in preview for at least four weeks to gather feedback from customers and address any issues that arise.  For more information, see:[Microsoft Sentinel Solution Lifecycle in Partner Center](sentinel-solutions-post-publish-tracking) |
| **Fix certification issues** | Offers submitted to the commercial marketplace must be certified before being published. If your offer fails any of the checks or if you aren't eligible to submit an offer of that type, a certification failure report is sent to your email address. The errors also show up within Action Center in Partner Center. For more information, see [Certification issues](sentinel-solutions-post-publish-tracking#certification). After the issues are fixed, you can resubmit the offer for certification. This triggers the review process again and once the offer passes certification. Your solution is published to the marketplace and available for customers in Microsoft Sentinel content hub within two working days. |
| **Make the offer broadly available** | Ensure that you validate all aspects of your solution in the test offer preview phase before you make the offer live.For more information, see:[Publisher approval](sentinel-solutions-post-publish-tracking#publisher-approval) |
| **Azure Government availability** | For CCF data connector solutions, after publishing to Azure public cloud, enable Azure Government for the plan in Partner Center. See [Publish CCF data connector solutions to Azure Government](azure-government-publishing-guidelines). |

## Go to Market (GTM)

After your solution is in preview for at least four weeks and you address any issues that customers encounter, you can make your solution generally available to all customers.

| Step | Description |
| --- | --- |
| **Remove preview flag** | After the preview period, you can remove the preview flag from your offer to make it generally available to all customers. |
| **Listen for customer feedback** | Continue to monitor feedback and support requests as your solution gains traction. |
| **Enhance solution** | Based on customer feedback, you might need to enhance your solution to meet customer needs. Customer feedback might require the addition of new features, improving performance, or addressing any issues that customers encounter. |

Microsoft offers the following programs to help partners approach Microsoft customers:

- [Microsoft Partner Network (MPN)](https://partner.microsoft.com/): The primary program for partnering with Microsoft is the Microsoft Partner Network. Membership in MPN is required to become an Azure Marketplace publisher, which is where all Microsoft Sentinel solutions are published.
- [Azure Marketplace](https://azure.microsoft.com/marketplace/): Microsoft Sentinel solutions are delivered via Azure Marketplace, where customers discover and deploy both Microsoft and partner-supplied Azure integrations.

    Microsoft Sentinel solutions are one of many types of offers found in Marketplace. You can also find solution offerings embedded in [Microsoft Sentinel content hub](../sentinel-solutions-catalog).
- [Microsoft Intelligent Security Association (MISA)](https://www.microsoft.com/security/partnerships/intelligent-security-association). MISA helps Microsoft Security partners create awareness about partner-created integrations with Microsoft customers and improve discoverability for Microsoft Security product integrations.

    Joining the MISA program requires a nomination from a participating Microsoft Security product team. Building any of the following integrations can qualify partners for nomination:

    - A Microsoft Sentinel data connector and associated content, such as workbooks, sample queries, and analytics rules.
    - Published Logic Apps connector and Microsoft Sentinel playbooks.
    - API integrations, on a case-by-case basis.

To request a MISA nomination review or ask questions, contact `AzureSentinelPartner@microsoft.com`.