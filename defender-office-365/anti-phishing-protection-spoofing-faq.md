---
title: Anti-spoofing protection FAQ - Microsoft Defender for Office 365 | Microsoft Learn
description: Admins can view frequently asked questions and answers about anti-spoofing protection in Microsoft 365.
canonicalUrl: https://learn.microsoft.com/en-us/defender-office-365/anti-phishing-protection-spoofing-faq
platformId: d690920d-e549-e25f-f3b6-88f8099ba35f
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: faq
summary: "<div class=\"TIP\">\n<p>Tip</p>\n<p><em>Did you know you can try the features in Microsoft Defender for Office 365 Plan 2 for free?</em> Use the 90-day Defender for Office 365 trial at the <a href=\"https://security.microsoft.com/trialHorizontalHub?sku=MDO&amp;ref=DocsRef\">Microsoft Defender portal trials hub</a>. Learn about who can sign up and trial terms on <a href=\"/defender-office-365/try-microsoft-defender-for-office-365\">Try Microsoft Defender for Office 365</a>.</p>\n</div>\n<p><strong>Applies to</strong></p>\n<ul>\n<li><a href=\"eop-about\">Built-in security features for all cloud mailboxes</a></li>\n<li><a href=\"mdo-about#defender-for-office-365-plan-1-vs-plan-2-cheat-sheet\">Microsoft Defender for Office 365 Plan 1 and Plan 2</a></li>\n<li><a href=\"/defender-xdr/microsoft-365-defender\">Microsoft Defender XDR</a></li>\n</ul>\n<p>This article provides frequently asked questions and answers about anti-spoofing protection for all organizations with cloud mailboxes.</p>\n<p>For questions and answers about anti-spam protection, see <a href=\"anti-spam-protection-faq\">Frequently asked questions: Anti-spam protection</a>.</p>\n<p>For questions and answers about anti-malware protection, see <a href=\"anti-malware-protection-faq\">Frequently asked questions: Anti-malware protection</a></p>"
schema: FAQ
author: OzWilderMS
ms.author: ozwilder
breadcrumb_path: /defender-office-365/breadcrumb/toc.json
permissioned-type: public
feedback_system: Standard
feedback_product_url: https://techcommunity.microsoft.com/t5/security-compliance-and-identity/ct-p/MicrosoftSecurityandCompliance
f1.keywords: NOCSH
ms.date: 2023-06-20T00:00:00Z
audience: ITPro
ms.topic: faq
ms.localizationpriority: medium
search.appverid: MET150
ms.collection:
- m365-security
- tier2
ms.service: defender-office-365
document_id: 6db24b2a-4880-c80d-8d29-0a82ddba8360
document_version_independent_id: 6db24b2a-4880-c80d-8d29-0a82ddba8360
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-office-365/anti-phishing-protection-spoofing-faq.yml
site_name: Docs
depot_name: Learn.defender-office-365
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: anti-phishing-protection-spoofing-faq
moniker_range_name: ''
source_path: defender-office-365/anti-phishing-protection-spoofing-faq.yml
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-office-365/anti-phishing-protection-spoofing-faq.yml
---

# Anti-spoofing protection FAQ - Microsoft Defender for Office 365

Tip

*Did you know you can try the features in Microsoft Defender for Office 365 Plan 2 for free?* Use the 90-day Defender for Office 365 trial at the [Microsoft Defender portal trials hub](https://security.microsoft.com/trialHorizontalHub?sku=MDO&amp;ref=DocsRef). Learn about who can sign up and trial terms on [Try Microsoft Defender for Office 365](/en-us/defender-office-365/try-microsoft-defender-for-office-365).

**Applies to**

- [Built-in security features for all cloud mailboxes](eop-about)
- [Microsoft Defender for Office 365 Plan 1 and Plan 2](mdo-about#defender-for-office-365-plan-1-vs-plan-2-cheat-sheet)
- [Microsoft Defender XDR](/en-us/defender-xdr/microsoft-365-defender)

This article provides frequently asked questions and answers about anti-spoofing protection for all organizations with cloud mailboxes.

For questions and answers about anti-spam protection, see [Frequently asked questions: Anti-spam protection](anti-spam-protection-faq).

For questions and answers about anti-malware protection, see [Frequently asked questions: Anti-malware protection](anti-malware-protection-faq)

## Why did Microsoft choose to junk unauthenticated inbound email?

Microsoft believes that the risk of continuing to allow unauthenticated inbound email is higher than the risk of losing legitimate inbound email.

## Does junking unauthenticated inbound email cause legitimate email to be marked as spam?

When Microsoft enabled this feature in 2018, some false positives happened (good messages were marked as bad). Over time, senders adjusted to the requirements. The number of messages that were misidentified as spoofed became negligible for most email paths.

Microsoft itself first adopted the new email authentication requirements several weeks before deploying it to customers. While there was disruption at first, it gradually declined.

## Is spoof intelligence available to Microsoft 365 customers without Defender for Office 365?

Yes. As of October 2018, spoof intelligence is available to all organizations with cloud mailboxes.

## How can I report spam or non-spam messages back to Microsoft?

See [Report messages and files to Microsoft](submissions-report-messages-files-to-microsoft).

## What happens if I disable anti-spoofing protection for my organization?

We don't recommend disabling anti-spoofing protection. Disabling the protection allows more delivered phishing and spam messages in your organization. Not all phishing is spoofing, and not all spoofed messages will be missed. However, your risk is higher.

Now that [Enhanced Filtering for Connectors](/en-us/exchange/mail-flow-best-practices/use-connectors-to-configure-mail-flow/enhanced-filtering-for-connectors) is available, we no longer recommended turning off anti-spoofing protection when your email is routed through a non-Microsoft service before arriving at Microsoft 365.

## Does anti-spoofing protection mean I'm protected from all phishing?

Unfortunately, no. Attackers constantly adapt to use other techniques (for example, compromised accounts or accounts in free email services). However, anti-phishing protection works better to detect these other types of phishing methods. The protection layers in Microsoft 365 are designed work together and build on top of each other.

## Do other large email services block unauthenticated inbound email?

Nearly all large email services implement traditional SPF, DKIM, and DMARC checks. Some services have other, more strict checks, but few go as far as Microsoft 365 to block unauthenticated email and treat them as spoofed messages. However, the industry is becoming more aware about issues with unauthenticated email, particularly because of the problem of phishing.

## Do I still need to enable the Advanced Spam Filter setting "SPF record: hard fail" ('MarkAsSpamSpfRecordHardFail') if I enable anti-spoofing?

No. This ASF setting is no longer required. Anti-spoofing protection considers both SPF hard fails and a wider set of criteria. If you have anti-spoofing enabled and the **SPF record: hard fail** (*MarkAsSpamSpfRecordHardFail*) turned on, you'll probably get more false positives.

We recommend that you disable this feature as it provides almost no additional benefit for detecting spam or phishing messages, and would instead generate mostly false positives. For more information, see [Advanced Spam Filter (ASF) settings in anti-spam policies](anti-spam-policies-asf-settings-about).

## Does Sender Rewriting Scheme help fix forwarded email?

SRS only partially fixes the problem of forwarded email. By rewriting the SMTP **MAIL FROM** value, SRS can ensure that the forwarded message passes SPF at the next destination. However, because anti-spoofing is based on the **From** address in combination with the **MAIL FROM** or DKIM-signing domain (or other signals), it's not enough to prevent SRS forwarded email from being marked as spoofed.