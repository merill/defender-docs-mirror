---
title: Explore Risks to Sensitive Data - Microsoft Defender for Cloud | Microsoft Learn
description: Learn how to use attack paths and security explorer to identify exposed resources, prioritize security alerts, and export findings for remediation.
canonicalUrl: https://learn.microsoft.com/en-us/azure/defender-for-cloud/data-security-review-risks
platformId: c740d043-dc9b-0ffb-6d4b-b70898fdbab0
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
breadcrumb_path: /azure/breadcrumb/defender-for-cloud/toc.json
feedback_help_link_url: https://techcommunity.microsoft.com/t5/microsoft-defender-for-cloud/bd-p/MicrosoftDefenderCloud
feedback_help_link_type: ask-the-community
permissioned-type: public
feedback_product_url: ''
adobe-target: true
author: CESANU
ms.author: cesanu
ms.service: defender-for-cloud
ms.topic: how-to
ms.date: 2026-12-24T00:00:00Z
ms.custom: template-how-to-pattern, msecd-doc-authoring-1034
ai-usage: ai-assisted
document_id: b082e4f8-f307-976c-4b86-24d6f83d6d74
document_version_independent_id: b5460784-b462-ae1e-c3a5-779e441f4db9
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud/data-security-review-risks.md
site_name: Docs
depot_name: Learn.defender-for-cloud
schema: Conceptual
toc_rel: toc.json
feedback_system: None
asset_id: defender-for-cloud/data-security-review-risks
moniker_range_name: ''
source_path: defender-for-cloud/data-security-review-risks.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud/data-security-review-risks.md
---

# Explore Risks to Sensitive Data - Microsoft Defender for Cloud

You can investigate sensitive data risks in attack paths, Cloud Security Explorer, and related alerts in Microsoft Defender for Cloud. Learn how to identify exposed resources that contain sensitive data, prioritize security alerts, and export findings to share with data owners for remediation.

## Explore and review sensitive data risks

Microsoft Defender for Cloud provides several ways to explore sensitive data risks after you [discover resources with sensitive data](data-security-posture-enable):

- **Attack paths**: When sensitive data discovery is enabled in the Defender Cloud Security Posture Management (CSPM) plan, you can use attack paths to discover risk of data breaches. For more information, see [Data security posture management in Defender CSPM](concept-data-security-posture#data-security-posture-management-in-defender-cspm).
- **Security Explorer**: When sensitive data discovery is enabled in the Defender CSPM plan, you can use Cloud Security Explorer to find sensitive data insights. For more information, see [Data security posture management in Defender CSPM](concept-data-security-posture#data-security-posture-management-in-defender-cspm).
- **Security alerts**: When sensitive data discovery is enabled in the Defender for Storage plan, you can prioritize and explore ongoing threats to sensitive data stores by applying sensitivity filters in Security Alerts settings.

## Explore risks through attack paths

View predefined attack paths to discover data breach risks, and get remediation recommendations, as follows:

1. In Defender for Cloud, open **Attack path analysis**.
2. Filter by **Risk Factors**, and select **Sensitive data** to filter the data-related attack paths.

    [![Screenshot that shows attack paths for data risk.](media/data-security-review-risks/attack-paths.png)](media/data-security-review-risks/attack-paths.png#lightbox)
3. Review the data attack paths.
4. To view sensitive information detected in data resources, select the resource name, then **Insights**. Expand the **Contain sensitive data** insight.
5. For risk mitigation steps, open **Active Recommendations**.

Other examples of attack paths for sensitive data include:

- Internet exposed Azure Storage container with sensitive data is publicly accessible
- Managed database with excessive internet exposure and sensitive data allows basic (local user/password) authentication
- VM has high severity vulnerabilities and read permission to a data store with sensitive data
- Internet exposed AWS S3 Bucket with sensitive data is publicly accessible
- Private AWS S3 bucket that replicates data to the internet is exposed and publicly accessible
- RDS snapshot is publicly available to all AWS accounts

## Explore risks with Cloud Security Explorer

Explore data risks and exposure in cloud security graph insights by using a query template or by defining a manual query.

1. In Defender for Cloud, open **Cloud Security Explorer**.
2. Build your own query or select one of the sensitive data query templates, select **Open query**, and modify it as needed. Here's an example:

    [![Screenshot that shows an Insights data query.](media/data-security-review-risks/query.png)](media/data-security-review-risks/query.png#lightbox)

### Use query templates

Instead of creating your own query, you can use predefined query templates. Several sensitive data query templates are available. For example:

- Internet exposed storage containers with sensitive data that allow public access
- Internet exposed S3 buckets with sensitive data that allow public access

When you open a predefined query, it's populated automatically. You can change it as needed. For example, here are the prepopulated fields for *Internet exposed storage containers with sensitive data that allow public access*.

[![Screenshot that shows an Insights data query template.](media/data-security-review-risks/query-template.png)](media/data-security-review-risks/query-template.png#lightbox)

## Explore sensitive data security alerts

When you enable sensitive data discovery in the Defender for Storage plan, you can prioritize and focus on alerts that affect resources with sensitive data. For more information, see [Monitor data security alerts in Defender for Storage](defender-for-storage-data-sensitivity).

For platform as a service (PaaS) databases and Amazon S3 buckets, findings are reported to Azure Resource Graph (ARG). You can filter and sort by sensitivity labels and sensitive information types in the Defender for **Cloud Inventory**, **Alert**, and **Recommendation** panes.

## Export findings

It's common for the security administrator, who reviews sensitive data findings in attack paths or the security explorer, to lack direct access to the data stores. Therefore, they need to share the findings with the data owners, who can then conduct further investigation.

To share findings with data owners, use the **Export** option in the **Contains sensitive data** insight.

[![Screenshot of how to export insights.](media/data-security-review-risks/export-findings.png)](media/data-security-review-risks/export-findings.png#lightbox)

The CSV file produced includes:

- **Sample name**. Depending on the resource type, this value can be a database column, file name, or container name.
- **Sensitivity label**. The highest ranking label found on this resource, which is the same value for all rows.
- **Contained in**. Sample full path: file path or column full name.
- **Sensitive info types**. Discovered info types per sample. If more than one info type was detected, a new row is added for each info type. This approach is to allow an easier filtering experience.

Note

**Download CSV report** in the Cloud Security Explorer page exports all insights retrieved by the query in raw format (json).

## Query sensitive data discovery findings with advanced hunting

Use [advanced hunting](/en-us/defender-xdr/advanced-hunting-overview) in the Microsoft Defender portal to explore Defender data with Kusto Query Language (KQL). The following query shows which sensitive information types scans detected in samples across Azure, AWS, and GCP.

The query combines two tables in the exposure graph:

- [`ExposureGraphEdges`](/en-us/defender-xdr/advanced-hunting-exposuregraphedges-table) describes relationships between entities. The query filters for `dataSensitivityScan` relationships and reads sample details from `EdgeProperties.rawData.reportInfo`.
- [`ExposureGraphNodes`](/en-us/defender-xdr/advanced-hunting-exposuregraphnodes-table) describes entities and their properties. The query matches each scan's `TargetNodeId` to a `NodeId` and uses `EntityIds` to identify the cloud resource.

1. In the [Microsoft Defender portal](https://security.microsoft.com), go to **Hunting** &gt; **Advanced hunting**.
2. In advanced mode, paste the following query into the query editor:

    ```kusto
    let Scans = ExposureGraphEdges
        | where SourceNodeLabel == "dataSensitivityScan";
    // Pick the best native resource ID for each scanned node (any cloud)
    let ResIds = ExposureGraphNodes
        | where NodeId in ((Scans | distinct TargetNodeId))
        | mv-expand E = EntityIds
        | extend IdType = tostring(E.type), RawId = tostring(E.id)
        | extend CandId = iff(RawId contains "cloudresource=", extract(@'cloudresource=([^;]+)', 1, RawId), RawId)
        | where CandId startswith "arn:" or CandId startswith "//" or CandId startswith "/subscriptions/"
        | extend Priority = case(
            CandId contains "/providers/microsoft.security/securityconnectors/", 9,   // connector-only IDs = last resort
            IdType in ("AwsResourceName", "GcpFullResourceName", "AzureResourceId"), 1, // native ID of the resource itself
            2)                                                                          // parent of a nested object
        | summarize arg_min(Priority, CandId) by TargetNodeId = NodeId;
    Scans
    | join kind=leftouter ResIds on TargetNodeId
    | extend ResourceId = CandId
    | extend Cloud = case(ResourceId startswith "arn:", "AWS",
                          ResourceId startswith "//", "GCP",
                          ResourceId startswith "/subscriptions/", "Azure", "Unknown")
    | extend AwsResource = extract(@'^arn:[^:]*:[^:]*:[^:]*:[^:]*:(.+)$', 1, ResourceId)
    | extend ResourceName = case(
            Cloud == "AWS",   extract(@'([^:/]+)/?$', 1, AwsResource),
            Cloud == "GCP",   extract(@'([^/]+)/?$', 1, ResourceId),
            Cloud == "Azure", extract(@'/providers/[^/]+/[^/]+/([^/]+)', 1, ResourceId), ""),
             ResourceKind = case(
            Cloud == "AWS",   strcat(extract(@'^arn:[^:]*:([^:]+):', 1, ResourceId),
                                     iff(AwsResource matches regex @'^[^:/]+[:/]', strcat("/", extract(@'^([^:/]+)[:/]', 1, AwsResource)), "")),
            Cloud == "GCP",   strcat(extract(@'^//([^./]+)', 1, ResourceId), "/", extract(@'/([^/]+)/[^/]+/?$', 1, ResourceId)),
            Cloud == "Azure", extract(@'/providers/([^/]+/[^/]+)', 1, ResourceId),
            TargetNodeLabel)
    | extend ResourceName = iff(isempty(ResourceName), TargetNodeName, ResourceName)
    | extend RI = EdgeProperties.rawData.reportInfo
    | extend RI = iff(gettype(RI) == "string", parse_json(tostring(RI)), RI)
    | mv-expand Sample = RI.samples
    | mv-expand InfoType = Sample.classificationNames to typeof(string)
    | project Cloud,
        ['Resource name'] = ResourceName,
        ['Sample name'] = TargetNodeName,
        ['Sensitivity label'] = iff(isnotempty(tostring(Sample.labelName)), tostring(Sample.labelName), tostring(RI.effectiveSensitivityLabel)),
        ['Contained in'] = tostring(Sample.path),
        ['Sensitive info types'] = InfoType,
        ResourceKind, SampleType = TargetNodeLabel,
        LastScan = todatetime(RI.lastScanTimeUtc), ResourceId
    | order by Cloud asc, ['Resource name'] asc, ['Sample name'] asc
    ```
3. Select **Run query**.
4. Review **Resource name** and **Contained in** to locate each sample. Check **Sensitivity label** and **Sensitive info types** to see how the scan classified it. If a sample contains multiple sensitive information types, the results show a separate row for each type.

Note

To export the query results as a CSV file, on the **Results** tab, select **Export** &gt; **Download to CSV**.