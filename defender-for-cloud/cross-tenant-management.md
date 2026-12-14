---
title: Cross-tenant management - Microsoft Defender for Cloud | Microsoft Learn
description: Learn how to set up cross-tenant management to manage the security posture of multiple tenants in Defender for Cloud using Azure Lighthouse.
canonicalUrl: https://learn.microsoft.com/en-us/azure/defender-for-cloud/cross-tenant-management
platformId: bf338768-aeb1-29ef-52c4-532d34b22de9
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
ms.topic: concept-article
ms.date: 2026-08-07T00:00:00Z
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1015
document_id: 712d7c01-4d10-cc34-1d42-955c513a6d85
document_version_independent_id: 7ff988fe-55ae-d79c-08cc-566ffc209e1e
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud/cross-tenant-management.md
site_name: Docs
depot_name: Learn.defender-for-cloud
schema: Conceptual
toc_rel: toc.json
feedback_system: None
asset_id: defender-for-cloud/cross-tenant-management
moniker_range_name: ''
source_path: defender-for-cloud/cross-tenant-management.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud/cross-tenant-management.md
---

# Cross-tenant management - Microsoft Defender for Cloud

Cross-tenant management enables you to view and manage the security posture of multiple tenants in Defender for Cloud by using [Azure Lighthouse](/en-us/azure/lighthouse/overview). Manage multiple tenants efficiently, from a single view, without having to sign in to each tenant's directory.

- Service providers can manage the security posture of resources, for multiple customers, from within their own tenant.
- Security teams of organizations with multiple tenants can view and manage their security posture from a single location.

## Set up cross-tenant management

[Azure delegated resource management](/en-us/azure/lighthouse/concepts/architecture) is one of the key components of Azure Lighthouse. Set up cross-tenant management by delegating access to resources of managed tenants to your own tenant using these instructions from Azure Lighthouse's documentation: [Onboard a customer to Azure Lighthouse](/en-us/azure/lighthouse/how-to/onboard-customer).

## Security and access considerations

Azure Lighthouse grants identities in the managing tenant access to delegated Azure resources. The users and their Azure role assignments aren't created as local objects in the managed tenant. As a result, the users and assignments don't appear on the subscription's **Access control (IAM)** page. To review or remove delegations, use the [**Service providers** page](/en-us/azure/lighthouse/how-to/view-manage-service-providers).

The managed tenant's Azure Activity Log records actions performed through Azure Lighthouse. The **Event initiated by** field identifies the acting user, whether the user is from the managing tenant or the managed tenant. For more information, see [Monitor service provider activity](/en-us/azure/lighthouse/how-to/view-service-provider-activity).

## How cross-tenant management works in Defender for Cloud

You're able to review and manage subscriptions across multiple tenants in the same way that you manage multiple subscriptions in a single tenant.

Note

Cloud Security Explorer doesn't support cross-tenant querying through Azure Lighthouse. Queries run only against subscriptions in your active Microsoft Entra tenant. To query resources in a managed tenant, switch directories to that tenant in the Azure portal. You need a supported Azure role, such as Reader, in that tenant.

From the top menu bar, select the filter icon, and select the subscriptions, from each tenant's directory, you'd like to view.

![Screenshot that shows where the cross tenant filter button is located.](media/cross-tenant-management/cross-tenant-filter.png)

The views and actions are basically the same. Here are some examples:

- **Manage security policies**: From one view, manage the security posture of many resources with [policies](tutorial-security-policy), take actions with security recommendations, and collect and manage security-related data.
- **Improve Secure Score and compliance posture**: Cross-tenant visibility enables you to view the overall security posture of all your tenants and where and how to best improve the [secure score](secure-score-security-controls) and [compliance posture](regulatory-compliance-dashboard) for each of them.
- **Remediate recommendations**: Monitor and remediate a [recommendation](review-security-recommendations) for many resources from various tenants at one time. You can then immediately tackle the vulnerabilities that present the highest risk across all tenants.
- **Manage Alerts**: Detect [alerts](alerts-overview) throughout the different tenants. Take action on resources that are out of compliance with actionable [remediation steps](manage-respond-alerts).
- **Manage advanced cloud defense features and more**: Manage the various threat protection services, such as [just-in-time (JIT) Virtual Machine (VM) access](just-in-time-access-usage).