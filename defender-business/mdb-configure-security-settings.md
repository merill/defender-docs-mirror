---
title: Set up Security Policies and Settings in Microsoft Defender for Business - Microsoft Defender for Business | Microsoft Learn
description: Security policies in Microsoft Defender for Business help protect your devices. Learn how to review, create, and edit policies in the Defender portal or Intune.
canonicalUrl: https://learn.microsoft.com/en-us/defender-business/mdb-configure-security-settings
platformId: 93619019-9868-9167-b0c0-975163c5825d
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: noa-cafri-microsoft
ms.author: noacafri
breadcrumb_path: /defender-business/breadcrumb/toc.json
feedback_system: Standard
permissioned-type: public
feedback_product_url: https://techcommunity.microsoft.com/t5/security-compliance-and-identity/ct-p/MicrosoftSecurityandCompliance
ms.topic: overview
ms.service: defender-business
ms.localizationpriority: medium
ms.date: 2026-06-10T00:00:00Z
ms.reviewer: efratka
ms.collection:
- SMB
- m365-security
- m365solution-mdb-setup
- highpri
- tier1
document_id: bce81127-0e3c-4b63-5aa5-df4c578e1e5a
document_version_independent_id: bce81127-0e3c-4b63-5aa5-df4c578e1e5a
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-business/mdb-configure-security-settings.md
site_name: Docs
depot_name: Learn.defender-business
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: mdb-configure-security-settings
moniker_range_name: ''
source_path: defender-business/mdb-configure-security-settings.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-business/mdb-configure-security-settings.md
---

# Set up Security Policies and Settings in Microsoft Defender for Business - Microsoft Defender for Business

This article shows you how to review, create, or edit your security policies, and how to navigate advanced settings in [Microsoft Defender for Business](mdb-overview).

![Diagram that depicts step 6 - Review and edit security policies in Defender for Business.](media/mdb-setup-step6.png)

When you set up or maintain Defender for Business, an important task is reviewing and configuring device policies:

- **Default policies**:

    - [Next-generation protection](mdb-next-generation-protection)
    - [Firewall protection](mdb-firewall)
- **Other settings**:

    - [Attack surface reduction features](mdb-asr)
- **Settings for advanced features**:

    - [Turn on (or off) advanced features](mdb-portal-advanced-feature-settings#view-settings-for-advanced-features)
    - [Specifying which time zone to use in the Microsoft Defender portal](mdb-portal-advanced-feature-settings#view-and-edit-other-settings-in-the-microsoft-365-defender-portal)
    - [Whether to receive preview features as they become available](/en-us/defender-xdr/preview)

## Choose where to manage security policies and devices

Before you create or edit security policies, decide which portal to use:

- [Microsoft Defender portal](https://security.microsoft.com)
- [Microsoft Intune admin center](https://intune.microsoft.com)

The following table explains both options.

| Option | Description |
| --- | --- |
| Defender portal | A one-stop shop for managing company devices, security policies, and security settings in Defender for Business. With a simplified configuration process, you can use the Defender portal to: <br>- Onboard devices.<br>- Access your security policies and settings.<br>- Use the [Microsoft Defender Vulnerability Management dashboard](mdb-view-tvm-dashboard).<br>- [View and manage incidents](mdb-view-manage-incidents)<br><br>. |
| Intune admin center | Although Defender for Business doesn't include Microsoft Intune, you can use the Intune admin center to: <br>- Manage your company devices and apps, including how they access your company data.<br>- Onboard devices and access your security policies and settings in Intune.<br>- Set up and configure attack surface reduction rules.<br><br> If your company has Intune, you can continue using Intune to manage your devices and security policies. To learn more, see [Manage device security with endpoint security policies in Microsoft Intune](/en-us/intune/intune-service/protect/endpoint-security-policy). |

If you use Intune, and you attempt to view or edit security policies in the Defender portal by going to **Configuration management** &gt; **Device configuration**, you're prompted to choose whether to continue using Intune, or switch to using the Defender portal, as shown in the following screenshot:

![Screenshot showing the prompt to keep using Intune or switch to the Microsoft Defender portal.](media/mdb-usingintune-switchquestion.png)

In the preceding screenshot, **Use Defender for Business configuration instead** refers to using the Defender portal. The Defender portal provides a simplified configuration experience designed for small and medium-sized businesses. If you decide to use the Defender portal, you need to delete any existing security policies in Intune to avoid policy conflicts. For more information, see [I need to resolve a policy conflict](mdb-troubleshooting#i-need-to-resolve-a-policy-conflict).

Note

Policies you manage in the Defender portal are listed in the Intune admin center as **Antivirus** or **Firewall** policies. When you view your firewall policies in the Intune admin center, you see two policies listed: one policy for firewall protection and another for custom rules.

You can export your list of policies from the Intune admin center.