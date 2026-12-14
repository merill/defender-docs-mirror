---
title: Microsoft Sentinel in the Microsoft Defender portal | Microsoft Learn
description: Learn how Microsoft Sentinel integrates into the Microsoft Defender portal, compare capabilities with the Azure portal experience, and plan your transition.
canonicalUrl: https://learn.microsoft.com/en-us/azure/sentinel/microsoft-sentinel-defender-portal
platformId: 561d77c0-ef3a-ee02-3b45-ecd664f5299f
locale: en-us
uhfHeaderId: azure
page_type: conceptual
author: noa-cafri-microsoft
ms.author: noacafri
breadcrumb_path: breadcrumb/toc.json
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
ms.reviewer: soulisabag
ms.topic: overview
ms.date: 2026-11-12T00:00:00Z
ms.collection: usx-security
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1032
document_id: d90c1ec3-1323-0cf2-b10a-9bdc104b9f3a
document_version_independent_id: 591e2fc1-c503-258e-e0b2-fc4394590f5e
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/sentinel/microsoft-sentinel-defender-portal.md
site_name: Docs
depot_name: Azure.sentinel-azure
schema: Conceptual
toc_rel: toc.json
asset_id: sentinel/microsoft-sentinel-defender-portal
moniker_range_name: ''
source_path: sentinel/microsoft-sentinel-defender-portal.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/sentinel/microsoft-sentinel-defender-portal.md
---

# Microsoft Sentinel in the Microsoft Defender portal

Microsoft Defender provides a unified cybersecurity solution that integrates endpoint protection, cloud security, identity protection, email security, threat intelligence, exposure management, and SIEM into a centralized platform powered by a modern data lake. It uses AI-driven defense to help organizations anticipate and stop attacks, ensuring efficient and effective security operations.

Microsoft Sentinel is generally available in the Microsoft Defender portal, either with [Microsoft Defender](/en-us/defender-xdr/microsoft-365-defender) or on its own, delivering a unified SIEM and XDR experience for faster and more accurate threat detection and response, simplified workflows, and enhanced operational efficiency.

This article describes the Microsoft Sentinel experience in the Defender portal. The following sections compare capabilities, list navigation changes, and identify features that are limited without Defender services.

Microsoft Sentinel is generally available in the Microsoft Defender portal, including for customers without Microsoft Defender XDR or an E5 license. You can use Microsoft Sentinel in the Defender portal even if you aren't using other Microsoft Defender services.

After **March 31, 2027**, Microsoft Sentinel will no longer be supported in the Azure portal and will be available only in the Microsoft Defender portal.

If you're currently using Microsoft Sentinel in the Azure portal, we recommend that you start planning your transition to the Defender portal now to ensure a smooth transition and take full advantage of the [unified security operations experience offered by Microsoft Defender](/en-us/defender-xdr/isoc-overview).

For more information, see:

- [Transition your Microsoft Sentinel environment to the Defender portal](move-to-defender)
- [Planning your move to Microsoft Defender portal for all Microsoft Sentinel customers](https://techcommunity.microsoft.com/blog/microsoft-security-blog/planning-your-move-to-microsoft-defender-portal-for-all-microsoft-sentinel-custo/4428613) (blog)

Important

After **March 31, 2027**, Microsoft Sentinel will no longer be supported in the Azure portal and will be available only in the Microsoft Defender portal. All customers using Microsoft Sentinel in the Azure portal will be [redirected to the Defender portal and will use Microsoft Sentinel in the Defender portal only](overview#microsoft-sentinel-in-the-azure-portal-retirement-timeline).

If you're still using Microsoft Sentinel in the Azure portal, we recommend that you start planning your [transition to the Defender portal](move-to-defender) to ensure a smooth transition and take full advantage of the [unified security operations experience offered by Microsoft Defender](/en-us/defender-xdr/isoc-overview).

## Feature comparison: Microsoft Sentinel in the Azure portal vs. the Defender portal

The following tables compare Microsoft Sentinel capabilities in the Azure portal with capabilities in the Defender portal.

### Incidents and investigation

| **Capability area** | **Sentinel in Azure portal** | **Sentinel in Defender portal** | **Benefits** |
| --- | --- | --- | --- |
| Core SIEM capabilities | Full SIEM functionality (ingestion, analytics rules, incidents, workbooks, hunting) | Full SIEM functionality integrated into unified SIEM and Defender experience. | Same SIEM power, better operating model |
| Incident management | Sentinel incident queue separate from Defender | [Unified incident queue](/en-us/defender-xdr/incidents-overview) for SIEM and XDR, with [Security Copilot for incident investigation](sentinel-security-copilot) to summarize and respond. Incidents are automatically enriched with Defender signals. | Single pane of glass, deeper analyst insights |
| Alert correlation and threat detection | Separate correlation for Sentinel and Defender incidents | Automatic [cross-domain correlation](/en-us/defender-xdr/incidents-overview) with AI/ML for faster threat detection. | Reduced alert fatigue, full attack story in one incident |
| Investigation experience | Log-centric workflows | [Attack story and incident graph](/en-us/defender-xdr/investigate-incidents#attack-story) with [unified entity pages](entity-pages) for devices, users, IPs, and Azure resources. Includes [blast radius analysis](/en-us/defender-xdr/investigate-incidents#blast-radius-analysis) to visualize possible attack propagation paths and assess business impact. Entity pages combine Sentinel and Defender data to provide expanded investigation context. | Visual investigation, faster root-cause analysis |
| Threat intelligence (TI) | TI managed within Sentinel | Rich TI embedded in incidents, hunting, and investigations including premium Microsoft Threat Intelligence feed. | Better intelligence, operationalized out of the box |

### Hunting and AI

| **Capability area** | **Sentinel in Azure portal** | **Sentinel in Defender portal** | **Benefits** |
| --- | --- | --- | --- |
| Advanced hunting | Sentinel-only (Log Analytics) | Unified [advanced hunting](https://go.microsoft.com/fwlink/p/?linkid=2264410) for SIEM, Defender, and the data lake, with [Security Copilot in advanced hunting](/en-us/defender-xdr/advanced-hunting-security-copilot) for KQL generation. Supports hunting in the tenant and workspaces and reuse of existing Sentinel workspace queries and functions. | Broader dataset, richer context, no context-switching |
| AI-assisted SOC (Security Copilot) | Not available | Native Security Copilot: [automated incident summary](/en-us/defender-xdr/security-copilot-m365d-incident-summary), [guided response actions](/en-us/defender-xdr/security-copilot-m365d-guided-response), [script analysis](/en-us/defender-xdr/security-copilot-m365d-script-analysis), [file analysis](/en-us/defender-xdr/copilot-in-defender-file-analysis), [incident reports](/en-us/defender-xdr/security-copilot-m365d-create-incident-report), and [autonomous Security Copilot agents](/en-us/defender-xdr/security-copilot-agents-defender) for alert triage, threat intelligence briefing, and [threat hunting](/en-us/defender-xdr/advanced-hunting-security-copilot-threat-hunting-assistant). [Included capacity for E5/E7 customers](/en-us/copilot/security/security-copilot-inclusion). | Faster investigation, lower skill barrier, agentic defense |
| Post-incident recommendations | Not available | Tailored recommendations via [Exposure Management](/en-us/security-exposure-management/microsoft-security-exposure-management), including attack path analysis to identify exploitable vulnerabilities. | Proactive posture improvement |

### Automation and workflow

| **Capability area** | **Sentinel in Azure portal** | **Sentinel in Defender portal** | **Benefits** |
| --- | --- | --- | --- |
| Automation and SOAR | Manual playbook creation | AI-assisted [playbook generator](automation/generate-playbook) and integrated SOAR, including [automatic attack disruption](/en-us/defender-xdr/automatic-attack-disruption) | Faster response, reduced manual effort |
| Case management | Not available | [Case management](/en-us/defender-xdr/siem-defender-case-management) for managing incident response work, tasks, evidence, and activity history | Track response work and case activity in one place |
| SOC workflow / UX | Multiple portals, tool switching | Unified SecOps experience in the Defender portal | Less context-switching, faster response |
| SOC optimization | Limited, fragmented views | Guided [SOC optimization](soc-optimization/soc-optimization-access) recommendations, available [programmatically via API](soc-optimization/soc-optimization-api); see [optimization reference](soc-optimization/soc-optimization-reference) | More actionable guidance, measurable improvements |

### Data and cost

| **Capability area** | **Sentinel in Azure portal** | **Sentinel in Defender portal** | **Benefits** |
| --- | --- | --- | --- |
| Data lake and long-term analytics | Log Analytics-centric | Centralized [data lake](datalake/sentinel-lake-overview) with tiered retention, massive-scale analytics, and simplified onboarding | Enterprise-wide visibility, lower costs at scale |
| Cost and data optimization | Separate billing models | Unified schema for Sentinel and Defender, with [advanced hunting raw logs free for 30 days without ingestion](/en-us/defender-xdr/advanced-hunting-microsoft-defender#what-to-expect-for-defender-xdr-tables-streamed-to-microsoft-sentinel) | Simplified billing, reduced ingestion costs |
| Defender data integration | Enable the Defender XDR connector in Sentinel | Automatically integrates Sentinel with Defender | Defender data integrated by default |
| Unified data model | Separate schemas | Normalized schema for Defender and SIEM | Simpler queries, less transform work |

### Platform and administration

| **Capability area** | **Sentinel in Azure portal** | **Sentinel in Defender portal** | **Benefits** |
| --- | --- | --- | --- |
| Innovation focus / roadmap | Maintenance and parity only | Primary innovation surface, all new Sentinel experiences land here first | Faster access to new capabilities, optimized workflows |
| Multi-tenant / MSSP operations | Azure Lighthouse | Native multi-tenant operations (MTO) with easy delegation and management | Centralized SOC management |
| Cross-tenant visibility | Manual | Unified cross-tenant incidents and alerts | MSSP efficiency |
| RBAC model | Azure RBAC | Unified Defender RBAC, with row-level RBAC support | Granular permissions, simpler administration |
| Extensibility and APIs | Sentinel APIs | Unified Defender and Sentinel APIs | Broader integration surface |
| Support timeline | Supported until March 31, 2027 | Long-term home for Sentinel | Future-proof investment |

## Limited or unavailable capabilities with Microsoft Sentinel only in the Defender portal

When you onboard Microsoft Sentinel to the Defender portal without enabling Defender capabilities or other services, the following capabilities are limited or unavailable:

- [Microsoft Security Exposure Management](/en-us/security-exposure-management/microsoft-security-exposure-management)
- [Custom detection rules](/en-us/defender-xdr/custom-detections-overview), provided by Microsoft Defender
- The [Action center](/en-us/defender-xdr/m365d-action-center), provided by Microsoft Defender

## Quick reference

Some Microsoft Sentinel capabilities, like the unified incident queue, are integrated with other Microsoft Defender capabilities in the Defender portal. Many other Microsoft Sentinel capabilities are available in the **Microsoft Sentinel** section of the Defender portal.

The following image shows the Microsoft Sentinel menu in the Defender portal:

[![Screenshot of the Defender portal left navigation with the Microsoft Sentinel section.](media/microsoft-sentinel-defender-portal/navigation-defender-portal.png)](media/microsoft-sentinel-defender-portal/navigation-defender-portal.png#lightbox)

The following sections describe where to find Microsoft Sentinel features in the Defender portal. They're intended for existing customers who are moving to the Defender portal. The sections are organized as Microsoft Sentinel is in the Azure portal.

For more information, see [Transition your Microsoft Sentinel environment to the Defender portal](move-to-defender).

### General

The following table lists the changes in navigation between the Azure and Defender portals for the **General** section in the Azure portal.

| Azure portal | Defender portal |
| --- | --- |
| **Overview** | **Overview** |
| **Logs** | **Investigation & response** &gt; **Advanced hunting** |
| **News & guides** | Not available |

### Threat management

The following table lists the changes in navigation between the Azure and Defender portals for the **Threat management** section in the Azure portal.

| Azure portal | Defender portal |
| --- | --- |
| **Incidents** | **Investigation & response** &gt; **Incidents & alerts** &gt; **Incidents** |
| **Workbooks** | **Dashboards & reports** &gt; **Workbooks** |
| **Hunting** | **Investigation & response** &gt; **Hunts** |
| **Notebooks** | **Investigation & response** &gt; **Notebooks** |
| **Threat intelligence** | **Threat intelligence** &gt; **Intel explorer** |
| **MITRE ATT&CK** | **Threat intelligence** &gt; **MITRE ATT&CK** |

### Content management

The following table lists the changes in navigation between the Azure and Defender portals for the **Content management** section in the Azure portal.

| Azure portal | Defender portal |
| --- | --- |
| **Content hub** | **Content management** &gt; **Content hub** |
| **Repositories** | **Content management** &gt; **Repositories** |
| **Community** | **Content management** &gt; **Community** |

### Configuration

The following table lists the changes in navigation between the Azure and Defender portals for the **Configuration** section in the Azure portal.

Note

To open the automation page in the [Microsoft Defender portal](https://security.microsoft.com/), use the path for your package:

- In Microsoft Sentinel in the Defender portal: **Microsoft Sentinel** &gt; **Configuration** &gt; **Automation**.
- In ISOC main navigation menu: **Automation**.

| Azure portal | Defender portal |
| --- | --- |
| **Workspace manager** | Not available |
| **Data connectors** | **Setup & configuration** &gt; **Data management** &gt; **Data & connectors** &gt; **Connectors** tab. Select **Classic connectors - Microsoft Sentinel** from the connector selector. |
| **Analytics** | **Investigation & response** &gt; **Detection** &gt; **Analytics**AND**Investigation & response** &gt; **Detection** &gt; **Custom detection rules** |
| **Watchlists** | **Setup & configuration** &gt; **Data management** &gt; **Watchlist** |
| **Automation** | Automation navigation by package |
| **Settings** | **Setup & configuration** &gt; **Settings** &gt; **Microsoft Sentinel** |

### Manage redirection to the Defender portal

Microsoft Sentinel is moving to the Microsoft Defender portal. Support for Microsoft Sentinel in the Azure portal ends on **March 31, 2027**. After that date, Microsoft Sentinel is only available in the Defender portal. 

To help your team get ready, Microsoft Sentinel pages in the Azure portal send users to the matching page in the Defender portal.

[!NOTE] Redirection doesn't change your data, your workspaces, your billing or your costs. Billing meters stay the same. 

**Timeline**

- **Until March 31, 2027**, You can turn off redirection temporarily if your team needs more time.
- **From March 31, 2027,** Support for Microsoft Sentinel in the Azure portal ends. Microsoft Sentinel is available only in the Defender portal.

**How redirection works**

When redirection is on, a user who opens a redirected Microsoft Sentinel page in the Azure portal goes to the matching page in the Defender portal. 

- **Connected workspace:** The user sees the message "This page has moved to the Defender portal" and can continue where they left off.

**Workspace not connected:** The user sees the message "This page has moved to the Defender portal" with steps to connect the workspace. To keep using the page, an admin needs to connect the workspace to the Defender portal. For more information, see [Connect Microsoft Sentinel to the Defender portal](/en-us/azure/sentinel/move-to-defender). 

Both messages include a link to turn off redirection if your team needs more time. 

Redirection is set per user, for each workspace. When you turn off redirection, it's turned off only for you. 

**Turn off redirection**

If you aren't ready to work in the Defender portal yet, you can turn off redirection temporarily. Turning off redirection is available until March 31, 2027. 

[!IMPORTANT] Turning off redirection lasts only **two weeks**. After two weeks, redirection turns back on and you'll be redirected again. To keep it off, turn it off again. 

1. In the Azure portal, go to **Microsoft Sentinel** and select your workspace.
2. Select **Settings**&gt;**Defender portal redirection**.
3. Turn off **Redirect to the Defender portal**.
4. Select what's keeping your team from moving to the Defender portal: 

    1. We plan to move later
    2. Our team needs time to learn the new experience
    3. Our workflows or integrations depend on the Azure portal
    4. We need help setting up access and permissions
    5. We're missing a feature we need (tell us which feature)
5. Save your changes.

Redirection is turned off for you on this workspace for two weeks. You can open Microsoft Sentinel pages in the Azure portal without being redirected. 

You can open the Defender portal directly at [security.microsoft.com](https://security.microsoft.com/) at any time. 

**Frequently asked questions**

1. **Does redirection change my data or my costs?** No. Your data, workspaces, billing meters and costs stay the same.
2. **Can I turn off redirection permanently?** No. Each time you turn it off, it stays off for two weeks, and then you're redirected again. You can turn it off again until March 31, 2027. After that date, Microsoft Sentinel is available only in the Defender portal.
3. **Who in my organization is affected when I turn off redirection?** Only you. Redirection is set per user, for each workspace. When you turn off redirection, it's turned off only for you. Other users in your organization are still redirected.
4. **What happens if my workspace isn't connected to the Defender portal?** Users are still redirected. The redirection page explains how to connect your workspace. An admin needs to connect the workspace in the Defender portal to keep using Microsoft Sentinel there.
5. **Can I still go back to the Azure portal?** Yes, until March 31, 2027. Turn off redirection as described in [Turn off redirection](https://microsofteur-my.sharepoint.com/personal/noak_microsoft_com/_layouts/15/embed.aspx?uniqueId=70f8f7cb-fcc3-4db5-8941-6fc93e0f86d4&amp;access_token=v1.eyJzaXRlaWQiOiJhZDZmZDZlNS01YWFiLTRkNjQtOGIyOC1kNDJiZjI4YTFkZmQiLCJhcHBfZGlzcGxheW5hbWUiOiJNMzY1Q2hhdENsaWVudCIsImFwcGlkIjoiYzBhYjhjZTktZTlhMC00MmU3LWIwNjQtMzNkNDIyZGY0MWYxIiwic25pZCI6Ijg5IiwiYXVkIjoiMDAwMDAwMDMtMDAwMC0wZmYxLWNlMDAtMDAwMDAwMDAwMDAwL21pY3Jvc29mdGV1ci1teS5zaGFyZXBvaW50LmNvbUA3MmY5ODhiZi04NmYxLTQxYWYtOTFhYi0yZDdjZDAxMWRiNDciLCJleHAiOiIxNzk2MjgyMTkyIn0.ChQKBGFjcnMSDGMyLGMzLGM2LGMxMApECgxlbnRyYV9jbGFpbXMSNENQQ2h4TmdHRUFBYUZuaGlTRE5mT1d4MU5sVXlUbTVuVUd0eFpVNTRRVkVxQURBQlFBRT0KMgoKYWN0b3JhcHBpZBIkMDAwMDAwMDMtMDAwMC0wMDAwLWMwMDAtMDAwMDAwMDAwMDAwEgsI7tq_l9bF6D8QBRoNMjAuMjMxLjEzMi4zNCosU0JzVE1aWG91ckpzS3VEOUt4OU56cmRBdnA2TWR5QjEzUmxZbHRwTStTOD0whwE4AUIQolTOtYJwAAA63ZCJwd7xkUoQaGFzaGVkcHJvb2Z0b2tlblILWyJkdmNfY21wIl1aC1siYXBwX3JlcyJdaiQwMDZkMjE5YS1kOTYyLTVhYjctYjU1MS01MDUyNmJiNWFjZjVyKTBoLmZ8bWVtYmVyc2hpcHwxMDAzMjAwM2IzODc3NjBiQGxpdmUuY29tegEyggESCb-I-XLxhq9BEZGrLXzQEdtHkgEDTm9hmgEJS2F0c292aWNoogESbm9ha0BtaWNyb3NvZnQuY29tqgEQMTAwMzIwMDNCMzg3NzYwQrIBXWFsbGZpbGVzLndyaXRlIGNvbnRhaW5lci5zZWxlY3RlZCBncm91cC5yZWFkIGFsbHNpdGVzLndyaXRlIGFsbHByb2ZpbGVzLnJlYWQgYWxscHJvZmlsZXMucmVhZMgBAeIBFnhiSDNfOWx1NlUyTm5nUGtxZU54QVE.D5H2ZzlH5IKlzPtagKTuTTarBk5b20XZ8sE6eb_KqPU&amp;viewer=Markdown&amp;embed=%7B%22htp%22%3Atrue%2C%22nb%22%3Atrue%2C%22o%22%3A%22https%3A%2F%2Fcopilot.cloud.microsoft%22%2C%22theme%22%3A%7B%22isInverted%22%3Afalse%7D%2C%22vo%22%3Atrue%2C%22clickTime%22%3A1796225092866%7D&amp;client_id=Microsoft_Cowork&amp;correlationId=a7912914-d02d-455e-a6f2-35ed8bd7b174#turn-off-redirection). Remember that Microsoft Sentinel in the Azure portal closes on March 31, 2027.