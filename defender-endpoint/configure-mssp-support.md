---
title: Configure managed security service provider support - Microsoft Defender for Endpoint | Microsoft Learn
description: Take the necessary steps to configure the MSSP integration with the Microsoft Defender for Endpoint
canonicalUrl: https://learn.microsoft.com/en-us/defender-endpoint/configure-mssp-support
platformId: 579ce57e-29b6-b321-3e70-3849f750ac0c
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: contributor-sh
ms.author: sihamilt
breadcrumb_path: /defender-endpoint/breadcrumb/toc.json
feedback_system: Standard
permissioned-type: public
feedback_product_url: https://techcommunity.microsoft.com/t5/security-compliance-and-identity/ct-p/MicrosoftSecurityandCompliance
ms.service: defender-endpoint
ms.subservice: onboard
ms.localizationpriority: medium
ms.collection:
- m365-security
- tier3
ms.topic: article
ms.date: 2024-07-24T00:00:00Z
document_id: 6c593e55-e87e-15a4-935b-6ff688436d97
document_version_independent_id: 6c593e55-e87e-15a4-935b-6ff688436d97
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-endpoint/configure-mssp-support.md
site_name: Docs
depot_name: Learn.defender-endpoint
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configure-mssp-support
moniker_range_name: ''
source_path: defender-endpoint/configure-mssp-support.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-endpoint/configure-mssp-support.md
---

# Configure managed security service provider support - Microsoft Defender for Endpoint

## Managed security service provider partnership opportunities

Security is recognized as a key component in running an enterprise; however, some organizations might not have the capacity or expertise to have a dedicated security operations team to manage the security of their endpoints and network, others may want to have a second set of eyes to review alerts in their network.

To address this demand, managed security service providers (MSSP) offer to deliver managed detection and response (MDR) services on top of Defender for Endpoint.

Defender for Endpoint adds partnership opportunities for this scenario and allows MSSPs to take the following actions:

- Get access to MSSP customer's Microsoft Defender portal
- Get email notifications
- Fetch alerts through security information and event management (SIEM) tools

Note

The following terms are used in this article to distinguish between the service provider and service consumer:

- MSSPs: Security organizations who monitor and manage security devices for organizations (customers).
- MSSP customers: Organizations who engage the services of MSSPs.

## MSSP integration

To enable MSSP integration, the MSSP customer needs to grant access to their Defender for Endpoint tenant so that the MSSP can access their Microsoft Defender portal (https://security.microsoft.com).

After access is granted, the MSSP or customer can do the other configuration steps. In general, the following table summarizes the configuration steps to complete:

| Step | Who does it |
| --- | --- |
| **Grant the MSSP access to the Microsoft Defender portal**. This action grants the MSSP access to the MSSP customer's Microsoft Defender portal. | MSSP Customer |
| **Configure alert notifications sent to MSSPs**. This action lets the MSSPs know what alerts they need to address for the MSSP customer. | MSSP customer or MSSP |
| **Fetch alerts from MSSP customer's tenant into SIEM system**. This action allows MSSPs to fetch alerts in SIEM tools. | MSSP |
| **Fetch alerts from MSSP customer's tenant using APIs**. This action allows MSSPs to fetch alerts using APIs. | MSSP |

## Multitenant access for MSSPs

For information on how to implement a multitenant delegated access, see [multitenant access for Managed Security Service Providers](https://techcommunity.microsoft.com/t5/microsoft-defender-atp/multi-tenant-access-for-managed-security-service-providers/ba-p/1533440).