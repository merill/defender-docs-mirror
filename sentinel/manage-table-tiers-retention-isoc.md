---
title: Manage tables, tiers, and retention in ISOC | Microsoft Learn
description: Review ISOC data ingestion, retention, and billing, and configure table retention and data tier settings in the Microsoft Defender portal.
canonicalUrl: https://learn.microsoft.com/en-us/azure/sentinel/manage-table-tiers-retention-isoc
platformId: 2228f8ba-fcec-a86e-fea2-54ab22708957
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
ms.reviewer: noak
ms.topic: how-to
ms.date: 2026-12-21T00:00:00Z
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1016
document_id: 6fe7ce50-1d91-c3f4-a8bb-67653435110a
document_version_independent_id: 8de438ef-51c0-6790-3048-829ea80eb65b
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/sentinel/manage-table-tiers-retention-isoc.md
site_name: Docs
depot_name: Azure.sentinel-azure
schema: Conceptual
toc_rel: toc.json
asset_id: sentinel/manage-table-tiers-retention-isoc
moniker_range_name: ''
source_path: sentinel/manage-table-tiers-retention-isoc.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/sentinel/manage-table-tiers-retention-isoc.md
---

# Manage tables, tiers, and retention in ISOC

Integrated Security Operations Center (ISOC) in Microsoft Defender supports Microsoft security data and additional Microsoft and non-Microsoft security data.

## How data is handled

Native Microsoft Defender data is available directly in the Microsoft Defender experience and doesn't need to be separately ingested into an ISOC workspace.

Other supported Microsoft and non-Microsoft data can be connected through an ISOC workspace by using [data connectors](/en-us/azure/sentinel/connect-data-sources?tabs=defender-portal).

## Microsoft security data

ISOC supports Microsoft security data from the following sources:

- Microsoft Defender for Endpoint
- Microsoft Defender for Office 365
- Microsoft Defender for Identity
- Microsoft Defender for Cloud Apps
- Microsoft Defender for Cloud
- Microsoft Entra

Eligible customers with Microsoft Defender Suite, Microsoft 365 E5, or Microsoft 365 E7 can use supported Microsoft Defender security data as part of the ISOC experience.

For Microsoft 365 E5 plan details and pricing, see [Microsoft 365 E5 for Enterprise](https://www.microsoft.com/microsoft-365/enterprise/e5#Pricing).

To compare the security capabilities included with Microsoft 365 enterprise plans, see [Microsoft 365 Security Enterprise Plans](https://www.microsoft.com/security/pricing/enterprise-plans).

### 90-day retention

Starting November 15, 2026, eligible customers receive up to 90 days of included retention for supported Microsoft Defender data.

The retention benefit applies at the workload level, except for the tables listed in Retention exceptions. As additional supported tables become available for an included workload, they're also included in the retention benefit unless otherwise noted.

The following tables and data sources are currently included:

- **Alerts**

    - `AlertEvidence`
    - `AlertInfo`
- **Behaviors**

    Retention varies by underlying source; 90-day retention applies only to supported, enabled sources.

    - `BehaviorEntities` (Preview)
    - `BehaviorInfo` (Preview)
- **Microsoft Defender for Cloud**

    A full 90-day history is expected by January 3, 2027 for data covered by the current rollout.

    - `CloudPolicyEnforcementEvents`
    - `CloudKeyVaultEvents` (Preview)
    - `CloudProcessEvents`
    - `CloudStorageAggregatedEvents` (Preview)
    - `CloudAuditEvents`
    - `CloudDnsEvents`
- **Microsoft Defender for Cloud Apps**

    - `CloudAppEvents`
    - `OAuthAppInfo` (Preview)
- **Microsoft Defender for Endpoint**

    - `DeviceEvents`
    - `DeviceFileEvents`
    - `DeviceImageLoadEvents`
    - `DeviceLogonEvents`
    - `DeviceNetworkEvents`
    - `DeviceProcessEvents`
    - `DeviceRegistryEvents`
    - `DisruptionAndResponseEvents`
- **Microsoft Defender for Identity**

    - `IdentityDirectoryEvents`
    - `IdentityEvents` (Preview)
    - `IdentityLogonEvents`
    - `IdentityQueryEvents`
- **Microsoft Defender for Office 365**

    - `CallActivityEvents`
    - `CampaignInfo` (Preview)
    - `EmailAttachmentInfo`
    - `EmailEvents`
    - `EmailPostDeliveryEvents`
    - `EmailUrlInfo`
    - `FileMaliciousContentInfo` (Preview)
    - `MessageEvents`
    - `MessagePostDeliveryEvents`
    - `MessageUrlInfo`
    - `UrlClickEvents`
- **Microsoft Entra**

    - `EntraIdSignInEvents`
    - `EntraIdSpnSignInEvents`
    - `GraphAPIAuditEvents`

### Extend Microsoft Defender data retention

When you enable streaming for supported Microsoft Defender data, the retention period starts at 180 days.

Extended retention applies to new data after you enable it. Data that was collected before you enabled extended retention isn't backfilled.

Additional charges apply when you extend retention beyond the retention included with ISOC.

### Retention exceptions

The following tables don't receive the 90-day included retention benefit. They're stored in XDR for 30 days. As with other supported tables, extended retention starts at 180 days.

| Table | Retention in XDR | Extended retention starts at |
| --- | --- | --- |
| `AgentsInfo` | 30 days. | 180 days. |
| `IdentityAccountInfo` | 30 days. | 180 days. |

## Additional Microsoft and non-Microsoft security data

An ISOC workspace is required to ingest additional Microsoft and non-Microsoft security data through [more than 500 data connectors](/en-us/azure/sentinel/data-connectors-reference).

Additional Microsoft and non-Microsoft security data is billed separately from the Microsoft security data included with the ISOC benefit. Ingested data can be retained for up to 90 days as part of the ISOC ingestion experience.

Additional ingestion and retention charges will apply depending on the data you ingest and how long you retain it.

## How data tiers and retention work

You can retain data in one of two tiers:

- **Analytics tier**: This tier makes data available for alerting, hunting, workbooks, and more. It retains data in two states:

    - **Analytics retention**: In this "hot" state, data is fully available for real-time analytics, including high-performance queries, analytics rules, and threat hunting. By default, supported Microsoft Defender XDR tables retain data in this tier for 90 days, except for the tables listed in Retention exceptions. You can extend the retention period of supported tables at a prorated monthly long-term retention charge.
    - **Total retention**: By default, all data in the analytics tier is mirrored to the data lake for the same retention period. You can extend the retention of your data in the lake beyond the analytics retention, for up to 12 years of total retention at a low cost.
- **Data Lake tier**: In this low-cost "cold" tier, ISOC retains your data in the data lake only. Data in the Data Lake tier isn't available for real-time analytics features and threat hunting. However, you can access data in the lake whenever you need it through [KQL jobs](datalake/kql-jobs), analyze trends over time by running scheduled KQL or Spark jobs, and aggregate insights from incoming data at a regular cadence by using summary rules.
- **XDR data**: Except for the tables listed in Retention exceptions, supported Microsoft Defender XDR threat hunting data is available in the Analytics tier for 90 days by default. Extending retention beyond 90 days in the Analytics tier incurs ingestion and storage costs. You can also ingest exclusively into the Data Lake tier, but supported data remains available in the Analytics tier for its included retention period. Ingesting XDR data directly into the Data Lake tier is more cost-effective, but it involves ingestion, storage, and processing costs.

For more information about the differences between the Analytics tier and the Data Lake tier, see Compare the analytics and data lake tiers.

For more information about the Microsoft Sentinel data lake, see [What is Microsoft Sentinel data lake](datalake/sentinel-lake-overview).

## Compare the analytics and data lake tiers

This table compares the Analytics and Data Lake tiers and their key characteristics:

| Comparison | Analytics tier | Data Lake tier |
| --- | --- | --- |
| Key characteristics | High-performance querying and indexing for logs (also known as hot, or interactive retention). | Cost-effective long-term retention of large data volumes (also known as cold storage). |
| Best for | Real-time analytics rules, alerting, hunting, workbooks, and all Microsoft Sentinel features. | - Compliance and regulatory logging.- Historical trend analysis and forensics.- Low-touch data that's not needed for real-time alerts. |
| Ingestion cost | Standard | Minimal |
| Query price included | ✅ | ❌ |
| Optimized query performance | ✅ | ❌ Slower queries.Good for auditing. Not optimized for real-time analysis. |
| Query capabilities | [Full query capabilities](/en-us/azure/azure-monitor/logs/get-started-queries) in the Microsoft Defender portal, the Azure portal, and by using APIs. | - [Full query capabilities](/en-us/azure/azure-monitor/logs/get-started-queries), including unions and joins.- Run scheduled KQL or Spark jobs.- Use notebooks. |
| Full set of real-time analytics features | ✅ | ❌ Limitations on some features, including analytics rules, hunting queries, parsers, watchlists, workbooks, and playbooks. |
| [Search jobs](investigate-large-datasets) | ✅ | ✅ |
| [Summary rules](summary-rules) | ✅ | ✅ [Full KQL on a single table](/en-us/azure/azure-monitor/logs/basic-logs-query), which you can extend with data from an analytics table using [lookup](/en-us/azure/data-explorer/kusto/query/lookup-operator) |
| [Restore](restore) | ✅ | ❌ KQL and Notebook jobs can promote data to the analytics tier. |
| [Data export](/en-us/azure/azure-monitor/logs/logs-data-export) | ✅ | ❌ |
| Retention period | 90 days for Microsoft Sentinel and supported Microsoft Defender XDR tables, subject to Retention exceptions.You can extend retention for supported tables at a prorated monthly long-term retention charge. | Same as analytics retention, by default. Can be extended to up to 12 years. |

## What happens when you modify table settings

You can switch a table's tier and retention settings at any time.

When you change a table's tier from Analytics to Data Lake, all real-time analytics and hunting queries stop working.

When you shorten a table's total retention, Microsoft waits 30 days before removing the data, so you can revert the change and avoid data loss if you made a configuration error.

When you increase total retention, the new retention period applies to all data that was already ingested into the table and wasn't yet removed.

When you change the analytics retention settings of a table with existing data, the change takes effect immediately.

***Example***:

- You have a table in the Analytics tier with 180 days of analytics retention. By default, total retention is also set to 180 days.
- You change analytics retention to 90 days without changing total retention, which remains 180 days.
- ISOC automatically removes the last 90 days of data from analytics retention, but continues to store data that's 90-180 days old in the Data Lake tier.

## Manage table settings

To configure table retention and tier settings in the Microsoft Defender portal, follow these steps:

1. Select **Setup & Configuration** &gt; **Data management** &gt; **Data & connectors** from the left navigation pane.

    The **Tables** page lists all the tables you can manage in the Microsoft Defender portal and each table's current settings.
2. Select a table on the **Tables** screen.

    Selecting a table opens the table details panel. The panel has tabs, such as **Overview**, **Data Sources**, **Schema**, **Transformations**, and **Retention**.

    [![Screenshot of the Tables page with the AlertEvidence table selected and its details panel open on the Overview tab.](media/manage-data-overview/table-management-microsoft-defender-portal.png)](media/manage-data-overview/table-management-microsoft-defender-portal.png#lightbox)
3. Select the **Retention** tab.

    The **Retention** tab lets you modify retention settings in the current tier and change the storage tier, if necessary. To show or hide the settings for a tier, select **Show Data retention settings** or **Hide Data retention settings**.

    Available settings depend on the table. Review the options and warnings shown for the selected table rather than assuming that every table supports the full ranges listed here.

    [![Screenshot of the Retention tab for the CommonSecurityLog table, showing Analytics retention and Total retention settings.](media/manage-data-overview/manage-table-settings-microsoft-defender-portal.png)](media/manage-data-overview/manage-table-settings-microsoft-defender-portal.png#lightbox)

    - **Analytics tier retention settings**:

        - **Analytics retention**: Select a retention period from the available values for the table.
        - **Total retention**: Set a value up to 12 years of long-term storage in the Data Lake.
    - **Data Lake tier**: Set **Retention** to a value between 30 days and 12 years. Selecting **Data Lake tier** stores data exclusively in the Data Lake. This option appears only when the workspace is onboarded to the Microsoft Sentinel data lake.
    - **Tier changes**: If necessary, you can change tiers at any time based on your cost management and data usage needs.

        Important

        Tier changes aren't available for all tables. For example, some tables must remain in the Analytics tier because Microsoft security services require the data in these tables for near-real-time analytics.

    For more information about retention and tier settings, see How data tiers and retention work.
4. Review warnings and messages. These messages help you understand important implications of changing table settings.

    Examples include:

    - Increased retention is likely to increase data cost.
    - Changing from the Analytics tier to the Data Lake tier causes features that rely on Analytics data to stop functioning, such as:
        - Alerting
        - Advanced hunting
        - Analytics rules
        - Custom detection rules
5. Select **Save** to apply the new settings.

## Stop duplicate ingestion for one Defender XDR table

When your workspace still ingests a supported Microsoft Defender XDR table into Log Analytics, you pay for the same data twice. After you update and validate the content that uses the table, stop streaming the table to Log Analytics. The data stays available in Advanced Hunting for its included retention period.

To stop streaming a table, you need permission to change table settings in the workspace, such as the **Log Analytics Contributor** role on the workspace.

Before you start, make sure that no analytics rules, workbooks, playbooks, summary rules, search jobs, or other content still need this table in Log Analytics. If a data collection rule (DCR) changes the table, see [Check data collection rules and transformations before you stop ingestion](transition-soc-optimization-recommendations#dcr-xdr-tables).

Important

- The option is available for supported Defender XDR tables with 90 days of included retention whose analytics retention is 90 days or less. Tables listed in Retention exceptions keep 30 days of included retention.
- There's no option to turn streaming back on. To stream the table to Log Analytics again, set its analytics retention to at least the number of days that the confirmation dialog shows. Ingestion and retention charges apply.

1. In the Microsoft Defender portal, go to **Setup & Configuration** &gt; **Data management** &gt; **Data & connectors**, and select the **Tables** tab. Select the table.
2. Select the **Retention** tab.
3. Under **Analytics tier**, check that **Duplicate streaming in Log Analytics** is **On**, and then select **Stop streaming to Log Analytics**.

    ![Screenshot of the AlertEvidence Retention tab with Duplicate streaming in Log Analytics set to On and the Stop streaming button.](media/manage-data-overview/stop-streaming-xdr-table.png)
4. Review the dialog, and then confirm.

You can also start from a **Lower Defender data costs** recommendation. In the **What to do** section, select **Open table settings**, and then select **Data retention settings**. Select **Stop streaming to Log Analytics**, review the dialog, and then confirm.

Streaming to Log Analytics stops for this table only. Retention in Microsoft Defender XDR is set to 90 days, and the data is available in Advanced Hunting for that period. All other tables stay as they are.

To stop all supported Defender XDR tables in the workspace at once instead, select **Configure workspace** on the **Tables** tab. Tables with analytics retention of more than 90 days don't change.

## Retention pricing

When you change a table's retention settings, you might see an estimated retention price. This price shows the cost of retaining 1 GB of ingested data for the full selected retention period.

The estimate includes the components described below, not your total data cost.

The components depend on the tier you ingest data into and the type of data, as described in the following sections. The examples use illustrative rates in US dollars (USD).

Data Lake storage is charged per GB per month, based on a uniform data compression rate of 6:1. For example, 600 GB of raw data is billed as 100 GB of compressed data. For each 1 GB of ingested data, storage charges therefore apply to 1/6 GB.

### Analytics tier

The estimate can include two components:

- **Extended analytics retention**: A charge for extending analytics retention, based on the type of data.
- **Data Lake storage**: A charge for keeping data in the data lake after its analytics retention period ends.

For example, 180 days of analytics retention and 270 days of total retention adds 90 days, or three months, of Data Lake storage charges. There's no separate Data Lake ingestion or processing charge.

#### Microsoft Defender XDR data

For supported Microsoft Defender XDR tables with 90 days of included retention, the minimum extended analytics retention period is 180 days. A per-GB charge covers the first 180 days. Analytics retention beyond 180 days is charged per GB per month.

**Example:** You retain data for 180 days in the Analytics tier and 270 days in total.

Assume an analytics retention charge of $1.20 per GB and a Data Lake storage rate of $0.026 per GB per month.

- Analytics retention for the first 180 days: $1.20 per GB.
- Data Lake storage for the remaining 90 days: 3 × 1/6 × $0.026 = $0.013 per GB.

The estimated retention price is $1.20 + $0.013 = **$1.213 per GB**.

**Example:** You retain data for 270 days in the Analytics tier, with the same total retention period.

Assume a charge of $1.20 per GB for the first 180 days and an analytics retention rate of $0.10 per GB per month beyond 180 days.

The additional 90 days cost 3 × $0.10 = $0.30 per GB. The estimated retention price is $1.20 + $0.30 = **$1.50 per GB**. There's no additional Data Lake storage charge because total retention equals analytics retention.

#### Additional Microsoft and non-Microsoft security data

Analytics retention beyond the included 90 days is charged per GB per month. The estimate shows the added retention cost. Existing Analytics tier ingestion charges are separate and aren't included.

**Example:** You retain data for 180 days in the Analytics tier and 270 days in total.

Assume an analytics retention rate of $0.10 per GB per month and a Data Lake storage rate of $0.026 per GB per month.

- Analytics retention beyond the included 90 days: 3 × $0.10 = $0.30 per GB.
- Data Lake storage for the remaining 90 days: 3 × 1/6 × $0.026 = $0.013 per GB.

The estimated added retention price is $0.30 + $0.013 = **$0.313 per GB**.

### Data Lake tier

When you ingest Microsoft Defender XDR data or additional Microsoft and non-Microsoft security data directly into the Data Lake tier, the estimate combines three components:

- **Ingestion**: A per-GB charge for ingesting the data.
- **Processing**: A per-GB charge for processing the ingested data.
- **Data Lake storage**: A charge per GB per month for the selected retention period.

**Example:** You ingest data directly into the Data Lake tier and retain it for 180 days, or six months.

Assume rates of $0.05 per GB for ingestion, $0.10 per GB for processing, and $0.026 per GB per month for storage.

- Ingestion: $0.05 per GB.
- Processing: $0.10 per GB.
- Data Lake storage for six months: 6 × 1/6 × $0.026 = $0.026 per GB.

The estimated retention price is $0.05 + $0.10 + $0.026 = **$0.176 per GB**.