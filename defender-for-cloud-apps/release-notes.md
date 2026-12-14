---
title: What's new - Microsoft Defender for Cloud Apps | Microsoft Learn
description: This article is updated frequently to let you know what's new in the latest release of Microsoft Defender for Cloud Apps.
canonicalUrl: https://learn.microsoft.com/en-us/defender-cloud-apps/release-notes
platformId: 5d9783d4-8da0-0843-847b-aae17323f853
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
feedback_system: Standard
feedback_product_url: https://docs.microsoft.com/cloud-app-security/support-and-ts
breadcrumb_path: /defender-cloud-apps/breadcrumb/toc.json
author: shragar
ms.author: shragar
ms.collection: M365-security-compliance
ms.service: defender-for-cloud-apps
ms.suite: ems
ms.date: 2026-12-07T00:00:00Z
ms.topic: overview
ms.custom:
- msecd-doc-authoring-1033
- sfi-ga-nochange
- sfi-image-nochange
ai-usage: ai-assisted
document_id: 9a3d9f7b-4864-bde6-1ec0-292f4af822bd
document_version_independent_id: 9a3d9f7b-4864-bde6-1ec0-292f4af822bd
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud-apps/release-notes.md
site_name: Docs
depot_name: Learn.defender-cloud-apps
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: release-notes
moniker_range_name: ''
source_path: defender-for-cloud-apps/release-notes.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud-apps/release-notes.md
---

# What's new - Microsoft Defender for Cloud Apps

> 
> *Applies to: Microsoft Defender for Cloud Apps*

This article is updated frequently to let you know what's new in the latest release of Microsoft Defender for Cloud Apps.

For more information on what's new with other Microsoft Defender security products, see:

- [What's new in Microsoft Defender XDR](/en-us/microsoft-365/security/defender/whats-new)
- [What's new in Microsoft Defender for Endpoint](/en-us/microsoft-365/security/defender-endpoint/whats-new-in-microsoft-defender-endpoint)
- [What's new in Microsoft Defender for Identity](/en-us/defender-for-identity/whats-new)

For news about earlier releases, see [Archive of past updates for Microsoft Defender for Cloud Apps](release-note-archive).

## December 2026

### SSPM enabled by default for supported app connectors

Starting in December 2026, Microsoft Defender for Cloud Apps is enabling SaaS security posture management (SSPM) by default for supported app connectors. This applies both to apps you connect going forward and to supported apps you've already connected. As the change rolls out, security posture recommendations for these apps will begin appearing in Microsoft Secure Score and Microsoft Security Exposure Management.

Learn more: [SaaS security posture management](posture-overview) and [Protect connected apps](/en-us/defender-cloud-apps/protect-connected-apps).

### App governance supports unified RBAC (Preview)

App governance now supports Microsoft Defender unified role-based access control (RBAC), in addition to supported Microsoft Entra ID roles. You can use unified RBAC custom roles to delegate app governance access based on your team's responsibilities and manage permissions centrally in Microsoft Defender.

For more information, see [Configure SaaS security admin access in Microsoft Defender](manage-admins).

## November 2026

### GitHub connector enhancements (Preview)

The GitHub connector in Microsoft Defender for Cloud Apps now supports both **Organization-level** and **Enterprise-level** connections. This update helps security teams centralize onboarding and improve visibility across GitHub Enterprise environments.

We strongly recommend creating a **new connector instance** and connecting at the **Enterprise level**. With a single enterprise connection, all organizations in that enterprise are covered, eliminating per-organization connector setup, reducing administrative overhead, and giving defenders full visibility into enterprise-wide GitHub activity.

If you connect at the **Enterprise level**, you also gain stronger protection against identity-driven attacks in developer workflows, including device code phishing scenarios targeting GitHub Copilot CLI.

For setup guidance, see [Protect your GitHub Enterprise environment](protect-github). For detection and disruption coverage, see [Protect AI agents from trusted-identity attacks (Preview)](/en-us/defender-xdr/security-for-ai/protect-ai-agents-from-trusted-identity-attacks).

## October 2026

### Automatic enablement of SaaS accounts integration with Identity inventory

Starting **October 15, 2026**, the SaaS accounts integration between Microsoft Defender for Cloud Apps and Identity inventory will transition from opt-in to automatic enablement. The integration will be enabled automatically for eligible tenants that don't use the **User group admin** or **App/instance admin** roles. Eligible tenants don't need to take any action.

For more information, see [Identity inventory integration](https://aka.ms/saas-accounts-integration).

## August 2026

### Unified RBAC is enabled by default for new Defender for Cloud Apps customers

Starting in August 2026, Microsoft Defender unified role-based access control (RBAC) is automatically enabled for **new** Defender for Cloud Apps customers. No manual workload activation is required.

Unified RBAC provides a centralized experience for managing roles and permissions across Microsoft Defender products. For more information, see [Microsoft Defender unified role-based access control](/en-us/defender-xdr/manage-rbac) and [Configure admin access in Defender for Cloud Apps](manage-admins).

## June 2026

### File policies retiring January 6, 2027

File-based data protection is moving from Defender for Cloud Apps to Microsoft Purview. File policies retire on **January 6, 2027**. Review your existing file policies and recreate them as Microsoft Purview DLP or auto-labeling policies before the retirement date. For detailed guidance, including parity gaps and governance action mapping, see [Migrate file policies to Microsoft Purview](migrate-file-policies-to-purview).

### Salesforce connector enhancements (Preview)

Modern Salesforce attacks increasingly abuse OAuth tokens, connected apps, sessions, and APIs, often bypassing MFA and traditional controls. The Salesforce connector for Microsoft Defender for Cloud Apps is now better equipped to detect these attacks. The connector ingests Salesforce Real-Time Event Monitoring data for near real-time detection of identity and OAuth threats with richer investigation context, and adds OAuth app governance for Salesforce Connected Apps and External Client Apps (ECAs).

We recommend that Salesforce administrators enable Real-Time Event Monitoring in the Salesforce console for the best detection coverage. Enabling it gives you better latency and more robust detections.

- **Real-time event monitoring**: When a Salesforce administrator enables **Storing data** for the relevant events in Salesforce Event Manager, the Salesforce connector ingests Salesforce Real-Time Event Monitoring data within minutes. This improves detection coverage for OAuth abuse, session hijacking, credential stuffing, and anomalous API activity, and the OAuth apps inventory includes Salesforce Connected Apps and External Client Apps (ECAs). For more information, see [Enable Salesforce real-time event monitoring](protect-salesforce#enable-salesforce-real-time-event-monitoring-preview).
- **Highly privileged and Unused app insights for Salesforce OAuth apps**: The OAuth apps tab on the [Application inventory](applications-inventory) now includes **Highly privileged apps** and **Unused apps** as actionable insights for Salesforce. These insights also contribute to the **Highly privileged** and **Unused** statistics on the **Non-human identities** tab of the [Identity inventory](/en-us/defender-for-identity/identity-inventory).
- **Permissions visible for Salesforce OAuth apps**: The **Permissions** list on the **App governance** page now includes Salesforce Connected Apps and External Client Apps (ECAs), so you can review the permissions granted to each Salesforce OAuth app. For more information, see [View your app details with app governance](app-governance-visibility-insights-view-apps).

## May 2026

### Disable informational alerts for unsanctioned app access (Preview)

You can now disable informational alerts generated when users access unsanctioned apps. A new **Generate alert for blocked app access** toggle in the Microsoft Defender for Endpoint settings lets you suppress these alerts while keeping blocking enforcement active. For more information, see [Disable informational alerts for unsanctioned app access](mde-govern#disable-informational-alerts-for-unsanctioned-app-access-preview).

## March 2026

### Updates to Secure Score category calculations for increased accuracy

To improve accuracy and better protect organizational identities, some security recommendations categorized as **Cloud apps** recommendations are now considered identity‑related and grouped under the **Identity** category. While the total Secure Score remains unchanged, individual identity and app scores may change.

## January 2026

### Workday connector updated to least-privilege permission model

The Workday connector now requires only “View” permissions to function. We have removed the “Modify” permission requirement to better align with the principle of least privilege. While existing configurations will continue to work, admins are encouraged to update the Workday account settings to remove these unnecessary rights as a security best practice.

For more information see: [How Defender for Cloud Apps helps protect your Workday environment](protect-workday)

## December 2025

### Microsoft Defender for Cloud Apps permissions are now integrated with Microsoft Defender unified RBAC

[Integration of Microsoft Defender for Cloud Apps permissions with Microsoft Defender unified RBAC](/en-us/defender-xdr/whats-new-in-microsoft-defender-urbac#microsoft-defender-for-cloud-apps-permissions-are-now-integrated-with-microsoft-defender-xdr-unified-rbac) is now available worldwide. For more information, see [Map Microsoft Defender for Cloud Apps permissions to the Microsoft Defender unified RBAC permissions](/en-us/defender-xdr/compare-rbac-roles#map-microsoft-defender-xdr-unified-rbac-permissions-to-existing-rbac-permissions). To activate the Defender for Cloud Apps workload, see [Activate Microsoft Defender unified RBAC](/en-us/defender-xdr/activate-defender-rbac).

### Increased availability of App governance unused app insights feature (Preview)

The Microsoft Defender for Cloud Apps app governance unused app insights feature helps administrators identify and manage unused Microsoft 365-connected OAuth apps, enforce policy-based governance, and use advanced hunting queries for better security. This feature is now available for most commercial cloud customers. For more information, see [Secure apps with app hygiene features](app-governance-secure-apps-app-hygiene-features).