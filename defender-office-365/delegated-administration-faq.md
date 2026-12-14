---
title: Delegated administration FAQ - Microsoft Defender for Office 365 | Microsoft Learn
description: Admins can view frequently asked questions and answers about delegated administration tasks in Microsoft 365 for Microsoft partners and resellers.
canonicalUrl: https://learn.microsoft.com/en-us/defender-office-365/delegated-administration-faq
platformId: 8c0a1c7b-45f2-108e-4974-9304a73a4e97
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: faq
summary: "<div class=\"TIP\">\n<p>Tip</p>\n<p><em>Did you know you can try the features in Microsoft Defender for Office 365 Plan 2 for free?</em> Use the 90-day Defender for Office 365 trial at the <a href=\"https://security.microsoft.com/trialHorizontalHub?sku=MDO&amp;ref=DocsRef\">Microsoft Defender portal trials hub</a>. Learn about who can sign up and trial terms on <a href=\"/defender-office-365/try-microsoft-defender-for-office-365\">Try Microsoft Defender for Office 365</a>.</p>\n</div>\n<p>This article provides frequently asked questions and answers about delegated administration tasks in Microsoft 365 for Microsoft partners and resellers. Delegated administration includes the ability to manage the built-in security features for all cloud mailboxes in other tenants (companies).</p>"
schema: FAQ
author: OzWilderMS
ms.author: ozwilder
breadcrumb_path: /defender-office-365/breadcrumb/toc.json
permissioned-type: public
feedback_system: Standard
feedback_product_url: https://techcommunity.microsoft.com/t5/security-compliance-and-identity/ct-p/MicrosoftSecurityandCompliance
f1.keywords: NOCSH
ms.date: 2023-06-22T00:00:00Z
audience: ITPro
ms.topic: faq
ms.localizationpriority: medium
ms.assetid: d6a87ce8-2c22-433a-b430-5eab14f6afdc
ms.collection:
- m365-security
- tier3
ms.custom: seo-marvel-apr2020
ms.service: defender-office-365
document_id: 0d3a45b8-da41-3c13-8071-127131cc2781
document_version_independent_id: 0d3a45b8-da41-3c13-8071-127131cc2781
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-office-365/delegated-administration-faq.yml
site_name: Docs
depot_name: Learn.defender-office-365
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: delegated-administration-faq
moniker_range_name: ''
source_path: defender-office-365/delegated-administration-faq.yml
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-office-365/delegated-administration-faq.yml
---

# Delegated administration FAQ - Microsoft Defender for Office 365

Tip

*Did you know you can try the features in Microsoft Defender for Office 365 Plan 2 for free?* Use the 90-day Defender for Office 365 trial at the [Microsoft Defender portal trials hub](https://security.microsoft.com/trialHorizontalHub?sku=MDO&amp;ref=DocsRef). Learn about who can sign up and trial terms on [Try Microsoft Defender for Office 365](/en-us/defender-office-365/try-microsoft-defender-for-office-365).

This article provides frequently asked questions and answers about delegated administration tasks in Microsoft 365 for Microsoft partners and resellers. Delegated administration includes the ability to manage the built-in security features for all cloud mailboxes in other tenants (companies).

## I'm a reseller and I need to manage my customer tenants. How does this work?

If you're a Microsoft partner or reseller, and you've signed up to be a Microsoft Cloud Solution Provider (CSP), you can request *delegated administration* capabilities in your customer's Microsoft 365 organization. For more information, see the following articles:

- [Cloud Solution Provider program](/en-us/partner-center/csp-overview)
- [Obtain permissions to manage a customer's service or subscription](/en-us/partner-center/customers-revoke-admin-privileges).

## I'm a customer, not a reseller. How can I set up delegated administrator for my subtenants?

Delegated administration is only available for resellers and partners. However, there's a sample PowerShell script to help you view policies in your subtenants (companies). For more information, see [Sample script to view Built-in security add-on for on-premises mailboxes settings for multiple on-premises organizations](/en-us/exchange/standalone-eop/sample-script-standalone-eop-settings-to-multiple-tenants).

## Can I prevent my subtenant admin from modifying my policy?

No. Microsoft 365 doesn't currently have this capability.

## Can I get consolidated reporting across all of my subtenants?

Consolidated reporting across the companies you manage isn't available in Microsoft 365 admin center reports. However, you can get reports by using [Microsoft Graph](/en-us/graph/overview).