---
title: Multi-forest considerations - Identity security in Microsoft Defender | Microsoft Learn
description: Learn about how Microsoft Defender for Identity supports multiple Active Directory forests.
canonicalUrl: https://learn.microsoft.com/en-us/defender-for-identity/deploy/multi-forest
platformId: 42f38fcc-54af-5734-3c92-7dde7f8f60ad
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
feedback_system: Standard
feedback_product_url: https://aka.ms/MDIcommunity
breadcrumb_path: /azure-advanced-threat-protection/bread/toc.json
author: rlitinsky
ms.author: rlitinsky
ms.collection: M365-security-compliance
ms.service: microsoft-defender-for-identity
ms.suite: ems
ms.date: 2026-11-11T00:00:00Z
ms.topic: article
ms.reviewer: martin77s
ai-usage: ai-assisted
document_id: b59dfd88-a72c-71be-cc35-dde16f978377
document_version_independent_id: b59dfd88-a72c-71be-cc35-dde16f978377
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-identity/deploy/multi-forest.md
site_name: Docs
depot_name: Learn.ATP-Docs
schema: Conceptual
toc_rel: ../toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: deploy/multi-forest
moniker_range_name: ''
source_path: defender-for-identity/deploy/multi-forest.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-identity/deploy/multi-forest.md
---

# Multi-forest considerations - Identity security in Microsoft Defender

For identity security, Microsoft Defender supports organizations with multiple Active Directory forests, so you can monitor activity and profile users in multiple forests.

Enterprise organizations typically have several Active Directory forests - often used for different purposes, including legacy infrastructure from corporate mergers and acquisitions, geographical distribution, and security boundaries (red forests).

Securing your multiple Active Directory forests with Microsoft Defender provides the following advantages:

- **View and investigate** activities performed by users across multiple forests from a single location
- **Gain improved detection** and reduce false positives with advanced Active Directory integration and account resolution
- **Gain greater control and easier deployment**, with an improved set of health issues and reporting for cross-org coverage when your domain controllers are all monitored from a single Defender for Identity server

Note

Each Defender for Identity sensor can only report to a single Defender for Identity workspace.

## Detection activity across multiple forests

To detect cross-forest activities, Defender for Identity sensors query domain controllers in remote forests to create profiles for all entities involved, including users and computers from remote forests.

- Defender for Identity sensors can be installed on domain controllers in all forests, even forests with no trust.
- [Add additional credentials](create-directory-service-account-gmsa#configure-a-directory-service-account-in-microsoft-defender-portal) on the **Directory services accounts** page to support any untrusted forests in your environment.

    - Only one credential is required to support all forests with a two-way trust.
    - Additional credentials are required for each forest with non-Kerberos trust or no trust.
    - There's a default limit of 30 credentials per Defender for Identity workspace. [Contact support](../support) if you need to add more than 30 credentials.

For more information, see [Microsoft Defender for Identity Directory Service account recommendations](directory-service-accounts).

## Network traffic impact for multi-forest support

Microsoft Defender maps your forests using the following process:

1. After the Defender for Identity sensor starts running, the sensor queries the remote Active Directory forests and retrieves a list of users and machine data for profile creation.
2. Every 5 minutes, each Defender for Identity sensor queries one domain controller from each domain, from each forest, to map all the forests in the network.

    The Defender for Identity sensors map the forests using the `trustedDomain` Active Directory object, by signing in and checking the trust type.

You may see ad-hoc traffic when the Defender for Identity sensor detects cross forest activity. When this occurs, the Defender for Identity sensors will send an LDAP query to the relevant domain controllers to retrieve entity information.