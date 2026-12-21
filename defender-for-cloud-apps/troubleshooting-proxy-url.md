---
title: Troubleshooting - What is mcas.ms, mcas-gov.us, or mcas-gov.ms? - Microsoft Defender for Cloud Apps | Microsoft Learn
description: Learn about the `mcas.ms`, `mcas-gov.us`, and `mcas-gov.ms` URL suffixes used by Microsoft Defender for Cloud Apps and Conditional Access app control.
canonicalUrl: https://learn.microsoft.com/en-us/defender-cloud-apps/troubleshooting-proxy-url
platformId: 25f143fd-edd7-5e93-50e0-0ed4db0ff22e
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
feedback_system: Standard
feedback_product_url: https://docs.microsoft.com/cloud-app-security/support-and-ts
breadcrumb_path: /defender-cloud-apps/breadcrumb/toc.json
author: Mravela
ms.author: mravela
ms.collection: M365-security-compliance
ms.service: defender-for-cloud-apps
ms.suite: ems
ms.date: 2026-11-11T00:00:00Z
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1032
ms.topic: troubleshooting
document_id: 4f43e14d-b68f-e8fc-d8be-89dd75179344
document_version_independent_id: 4f43e14d-b68f-e8fc-d8be-89dd75179344
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud-apps/troubleshooting-proxy-url.md
site_name: Docs
depot_name: Learn.defender-cloud-apps
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: troubleshooting-proxy-url
moniker_range_name: ''
source_path: defender-for-cloud-apps/troubleshooting-proxy-url.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud-apps/troubleshooting-proxy-url.md
---

# Troubleshooting - What is mcas.ms, mcas-gov.us, or mcas-gov.ms? - Microsoft Defender for Cloud Apps

This article provides information about the `mcas.ms`, `mcas-gov.us`, and `mcas-gov.ms` URL suffixes used by Conditional Access app control, a SaaS security capability in Microsoft Defender.

## Our system flagged a new domain name system (DNS) entry or generated certificate for `*.mcas.ms`, `*.mcas-gov.us`, or `*.mcas-gov.ms`, but we don't use SaaS security in Microsoft Defender

This is normal behavior and results from Conditional Access app control protecting access to cloud apps in a browser other than Microsoft Edge. Even if your organization doesn't use Conditional Access app control, when someone visits your site or service from an environment that does, and they use a browser other than Microsoft Edge, their URLs are rewritten to protect their access.

For example, Contoso protects its environment using conditional access app control provided by Defender. When a Contoso user visits `fabrikam.com` from Google Chrome, the user is automatically redirected to `fabrikam.com.mcas.ms`. As a result, Fabrikam's phishing team sees a new DNS entry and certificate for `fabrikam.com.mcas.ms`.

So even though Fabrikam doesn't use Conditional Access app control, they see the DNS entry or certificate because Contoso does.

Note

You might also see the following domains in the transparency logs:

- `*.admin-rs-mcas.ms`
- `*.rs-mcas.ms`
- `*.admin-rs-mcas-df.ms`
- `*.rs-mcas-df.ms`
- `*.admin-mcas.ms`
- `*.mcas.ms`
- `*.admin-mcas-df.ms`
- `*.mcas-df.ms`
- `*.admin-mcas-gov.us`
- `*.mcas-gov.us`
- `*.admin-mcas-gov-df.us`
- `*.mcas-gov-df.us`
- `*.admin-mcas-gov.ms`
- `*.mcas-gov.ms`
- `*.admin-mcas-gov-df.ms`
- `*.mcas-gov-df.ms`

## Here's why you see `*.mcas.ms`, `*.mcas-gov.us`, or `*.mcas-gov.ms` in your URL

This kind of URL is expected and indicates that your organization applies extra security controls to protect business-critical data.

They do this by using Conditional Access app control in Defender to replace relevant URLs and cookies relating to cloud apps that you use.

So when you try accessing a cloud app such as Salesforce, SharePoint Online, or AWS, you notice that its URL is suffixed with `.mcas.ms`, `.mcas-gov.us`, or `.mcas-gov.ms`. For example, when using the XYZ app, the URL you're used to seeing changes from `XYZ.com` to `XYZ.com.mcas.ms`.

If the URL doesn't exactly match one of the replacement patterns, such as `<app_site>.com` isn't replaced with `<app_site>.com.mcas.ms`, or if you have other concerns, contact your IT department.

If you don't recognize the remaining portion of the URL, such as **myurl.com**.mcas.ms, as associated with any of your business apps, we recommend that you investigate the issue further and consider blocking the URL to avoid any potential security risks.

Note

Microsoft Edge users benefit from in-browser protection, and aren't redirected to a reverse proxy. Your URLs retain their original syntax in Microsoft Edge, even when access and sessions are protected by Defender. For more information, see [In-browser protection with Microsoft Edge for Business (Preview)](in-browser-protection).