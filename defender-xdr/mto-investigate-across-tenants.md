---
title: Situational Awareness across tenants - Microsoft Defender XDR | Microsoft Learn
description: Build situational awareness across tenants with Microsoft Defender and Microsoft Sentinel workbooks to compare threat activity, shared indicators, and incidents.
canonicalUrl: https://learn.microsoft.com/en-us/defender-xdr/mto-investigate-across-tenants
platformId: fda1a44c-ed95-fa2a-a320-0ca9e16725f6
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: YoniN-Mic
ms.author: yoninave
breadcrumb_path: /defender-xdr/breadcrumb/toc.json
permissioned-type: public
feedback_system: Standard
feedback_product_url: https://techcommunity.microsoft.com/t5/microsoft-365-defender/bd-p/MicrosoftThreatProtection
ms.service: defender-xdr
ms.topic: how-to
ms.date: 2026-12-21T00:00:00Z
ms.collection:
- m365-security
- highpri
- tier1
- usx-security
ai-usage: ai-generated
ms.custom: msecd-doc-authoring-1033
document_id: 5fba5a80-730c-b367-03ed-7f26f47f5890
document_version_independent_id: 5fba5a80-730c-b367-03ed-7f26f47f5890
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-xdr/mto-investigate-across-tenants.md
site_name: Docs
depot_name: MSDN.defender-xdr
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: mto-investigate-across-tenants
moniker_range_name: ''
source_path: defender-xdr/mto-investigate-across-tenants.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-xdr/mto-investigate-across-tenants.md
---

# Situational Awareness across tenants - Microsoft Defender XDR

Situational awareness across tenants gives security analysts a view of threat activity and incident trends across the organizations they manage. A suspicious domain or IP address found in one organization can also appear in others. Comparing activity across tenants helps you identify shared threats and decide where to investigate first.

Use the built-in Situational Awareness workbook in Microsoft Defender multitenant management to view tenant health, trends, and metrics. Extend your analysis with custom Microsoft Sentinel workbook queries that combine managed-workspace alerts and incidents with home-workspace threat intelligence.

This article shows how to select your tenant scope and organize a situational awareness dashboard with 20 custom query examples. The examples don't describe guaranteed views in the built-in workbook. Before you begin, review the prerequisites for tenant access, workspace permissions, and home-workspace threat intelligence.

## Prerequisites

- Access to Microsoft Sentinel in the Microsoft Defender portal.
- Access to more than one tenant through Microsoft Entra B2B. Granular delegated admin privileges (GDAP) don't support Microsoft Sentinel data. For setup requirements, see [Set up Microsoft Defender multitenant management](mto-requirements).
- At least **Microsoft Sentinel Reader** access to the workspaces you investigate. Custom workbook authoring also requires **Workbook Contributor** on the resource group containing the home workspace. See [Roles and permissions in Microsoft Sentinel](/en-us/azure/sentinel/roles).
- Threat intelligence data in your home tenant's primary workspace to use the built-in Situational Awareness workbook.
- For custom cross-workspace workbook queries, a home workspace in the managing tenant and Azure Lighthouse delegated access to the target Microsoft Sentinel workspaces. See [Manage Microsoft Sentinel workspaces at scale](/en-us/azure/lighthouse/how-to/manage-sentinel-workspaces).
- For custom threat-intelligence correlations, curated indicators in the home workspace's `ThreatIntelIndicators` table. Threat-actor correlations also use the `ThreatIntelObjects` table.

## Select the tenants to investigate

Start with the built-in Situational Awareness workbook to view health status, trends, and metrics for the tenants in scope.

1. Sign in to [Microsoft Defender multitenant management](https://mto.security.microsoft.com).
2. Select **Microsoft Sentinel** &gt; **Workbooks**, and select the button on the **Situational Awareness** card.
3. Use the tenant selector in the upper-right corner to select the tenants to include. To select specific workspaces, select **Edit selection**.
4. Include your home tenant, confirm that its primary workspace has threat intelligence data, and select **Apply**.
5. Use the global filters and subtabs to review the health status and threat insights for the selected scope. Identify tenants or time periods that need further investigation.

The built-in workbook uses threat intelligence only from the home tenant. You can't change this setting. You also can't create or edit workbooks from the multitenant **Workbooks** page. For details, see [Use workbooks in multitenant management](mto-workbooks).

## Build a custom situational awareness dashboard

Organize a custom workbook into three groups: threat-intelligence health and matches, cross-tenant indicator correlations, and incident operations. Use these groups to move from an overview of tenant activity to the indicators or incidents that need attention.

1. Create the workbook in the managing tenant's home workspace. For workbook authoring instructions, see [Visualize collected data with workbooks in Microsoft Sentinel](/en-us/azure/sentinel/monitor-your-data).
2. Define a workspace mapping for each target workspace and for the home workspace. Use the Kusto Query Language (KQL) `workspace()` function to reference the `SecurityAlert` and `SecurityIncident` tables.
3. Combine the workspace queries with an explicit `union`. Tag each workspace branch with the source tenant's `TenantId` and `TenantName` so that the results retain their tenant context.
4. Add parameters for the investigation time range, time grain, top-N limit, alert severity, and threat type. Use an explicit positive time grain, such as one or two hours, for time-series views.
5. For threat-intelligence views, load active, unexpired indicators from `ThreatIntelIndicators` in the home workspace and match their observable values to entities extracted from alerts.
6. Arrange the workbook into threat-intelligence views, cross-tenant indicator correlations, and incident operations views. Keep tenant information in the results so that you can identify the affected organizations.

For query syntax and cross-workspace constraints, see [Query data across Log Analytics workspaces](/en-us/azure/azure-monitor/logs/cross-workspace-query).

### Prepare the example queries

The examples use one target workspace and one home workspace. Add a mapping and a union branch for each additional workspace you include. The following mappings give the alert and incident tables short names:

```kql
// Workspace mappings: one per tenant you protect, plus the home tenant
let SecurityAlert1 =
    workspace("/subscriptions/<target-sub-id>/resourceGroups/targetTenantRG1/providers/Microsoft.OperationalInsights/workspaces/targetTenantWS1").SecurityAlert;
let SecurityAlert0 =
    workspace("/subscriptions/<home-sub-id>/resourceGroups/homeTenantRG/providers/Microsoft.OperationalInsights/workspaces/homeTenantWS").SecurityAlert;
let SecurityIncident1 =
    workspace("/subscriptions/<target-sub-id>/resourceGroups/targetTenantRG1/providers/Microsoft.OperationalInsights/workspaces/targetTenantWS1").SecurityIncident;
let SecurityIncident0 =
    workspace("/subscriptions/<home-sub-id>/resourceGroups/homeTenantRG/providers/Microsoft.OperationalInsights/workspaces/homeTenantWS").SecurityIncident;
let ThreatIntelObjects =
    workspace("/subscriptions/<home-sub-id>/resourceGroups/homeTenantRG/providers/Microsoft.OperationalInsights/workspaces/homeTenantWS").ThreatIntelObjects;
```

Before using the examples:

- Supply the workspace resource IDs, tenant IDs, and tenant names for your environment.
- Define `StartTime` and `EndTime` for the reporting period, `TimeGrain` for time charts, `TopLimitation` for ranked results, and `BinSize` for duration metrics.
- Define the severity filter. The examples use `let allSeverities = '*' in~ ('*');` and `'*'` as workbook parameter placeholders.
- For indicator examples, extract values from alert entities into an `IOC` column. For threat-intelligence matching, define `MTI` as the active, unexpired home-workspace indicators, with `IndicatorId` and `TI_Entity` columns.

The query excerpts contain placeholders and abbreviated branches. They aren't standalone, copy-and-run queries. Complete the shared definitions and any branches represented by comments before execution. The incident excerpts show one tenant branch; combine equivalent branches for the other workspaces to compare tenants.

### Load active threat intelligence

The threat-intelligence examples use active, unexpired indicators from the home workspace. This shared definition retains the observable value, source, confidence, threat types, and identifiers:

```kql
// Active threat intelligence from the home workspace
let ActiveTI = materialize(
    workspace("/subscriptions/<home-sub-id>/resourceGroups/homeTenantRG/providers/Microsoft.OperationalInsights/workspaces/homeTenantWS").ThreatIntelIndicators
    | where TimeGenerated > ago(12d)
    | where IsActive and ValidUntil > now()
    | extend ParsedData = parse_json(Data), TI_Entity = tostring(ObservableValue), ConfidenceScore = Confidence
    | extend
        IndicatorType = ParsedData.indicator_types,
        InternalId = tolower(tostring(ParsedData.id)),
        SourceSystem = tostring(ParsedData.name),
        IndicatorId = tostring(ParsedData.id)
);
```

The 12-day window is an example filter, not a platform requirement. Use the following matchable threat-intelligence set for examples that don't define their own `MTI`:

```kql
let allThreats = '*' in~ ('*');      // replace '*' with a workbook parameter
let allSeverities = '*' in~ ('*');
let MTI = materialize(
    ActiveTI
    | extend ThreatTypes = iff(allThreats, IndicatorType, set_intersect(IndicatorType, dynamic(['*'])))
    | where array_length(ThreatTypes) > 0
    | summarize hint.strategy=shuffle by IndicatorId, TI_Entity
);
```

Examples 4 and 7 supply alternative `MTI` definitions. Example 6 requires `InternalId` to be retained as well as `IndicatorId` and `TI_Entity`; the default summary doesn't retain `InternalId`.

### Extract indicators from alerts

The indicator examples abbreviate this extraction block with comments. Insert the block into each alert branch, using that branch's workspace mapping. The block produces one row per observable value in the `IOC` column:

```kql
// IOC extraction block (runs inside every tenant branch)
SecurityAlert1
| where TimeGenerated between (StartTime .. EndTime)
| where Entities has '"Type":"ip"'
    or (Entities has '"Type":"dns"' and Entities has "DomainName")
    or Entities has '"Type":"url"'
    or (Entities has '"Type":"mailbox"' and Entities has "MailboxPrimaryAddress")
    or (Entities has '"Type":"filehash"' and Entities has "Value")
| where allSeverities or AlertSeverity in~ ('*')
| extend Entity = parse_json(Entities)
| mv-expand Entity
| extend ParsedEntity = parse_json(Entity)
| extend
    IP = ParsedEntity.Address,
    Domain = tolower(tostring(ParsedEntity.DomainName)),
    Url = tolower(tostring(ParsedEntity.Url)),
    Mailbox = tolower(tostring(ParsedEntity.MailboxPrimaryAddress)),
    FileHash = ParsedEntity.Value
| extend IOC = pack_array(IP, Domain, Url, Mailbox, FileHash)
| mv-expand IOC
| where isnotempty(IOC)
| extend IOC = tostring(IOC)
```

Examples 1 and 5 specify a 30-day lookback and daily grouping instead of the extraction block's selected-period filter. Apply the changes indicated in their comments when assembling those queries.

## Investigate shared indicators

Correlate observable values from alerts to identify activity affecting more than one tenant. You can investigate shared indicators even when they aren't present in your curated threat intelligence.

1. Select the investigation time range and the tenants to compare in your custom workbook.
2. Extract observable values from the `SecurityAlert` table's `Entities` field for each workspace. Use these entity types and value properties:

    | Entity | Entity type | Value property |
    | --- | --- | --- |
    | IP address | `ip` | `Address` |
    | Domain | `dns` | `DomainName` |
    | URL | `url` | `Url` |
    | Mailbox | `mailbox` | `MailboxPrimaryAddress` |
    | File hash | `filehash` | `Value` |

    Convert domains, URLs, and mailbox addresses to lowercase, and remove empty values.
3. Count indicator occurrences by observable value and tenant. Combine the tenant results and retain values that appear in at least two distinct tenants.
4. Display the shared indicators in a grid or matrix with the affected tenants and occurrence counts. Prioritize the indicators that warrant further investigation across organizations.
5. Compare shared indicators with the home workspace's threat intelligence. Review matches for threat type, source, confidence, and, where available, associated threat actors. Review shared indicators without matches as candidates for further threat-intelligence analysis.
6. Compare indicator activity over time to understand when it appeared in each tenant. If you use a first-spotted view, interpret it relative to the query's lookback period, not as the indicator's first occurrence in all historical data.
7. Continue investigating the related alerts and incidents in the affected tenants. See [View and manage incidents and alerts](mto-incidents-alerts) or [Run cross-tenant advanced hunting queries](mto-advanced-hunting#run-cross-tenant-queries).

A shared indicator is a starting point for investigation, not proof of a coordinated campaign. Also, indicator occurrence counts aren't distinct alert counts: an alert with several matching entities can contribute more than one occurrence.

### Example 1: Tenant group alerts health

Compare each tenant's threat-intelligence-matched activity with its recent baseline. The query counts matching indicator occurrences by day and compares the selected-period total with the earlier daily average:

```kql
let StartTime = startofday(ago(7d));
let EndTime = now();
let Threshold = 10;
let all = materialize(
    union hint.spread=20 isfuzzy=true hint.concurrency=16
    (
        // IOC extraction block over SecurityAlert1, with TimeGenerated > ago(30d)
        // and: | extend Day = startofday(TimeGenerated)
        | summarize hint.strategy=shuffle Alerts = count() by IOC, Day
        | join kind=leftsemi hint.remote=local hint.strategy=shuffle (MTI) on $left.IOC == $right.TI_Entity
        | summarize Counter = sum(Alerts) by Day
        | extend TenantId = "<target-tenant-id>", TenantName = "targetTenantName1"
    ),
    ( /* same branch for SecurityAlert0, tagged with the home tenant */ )
    | summarize DailyCount = sum(Counter) by Day, TenantId, TenantName
);
let start = startofday(StartTime);
let end = endofday(EndTime);
let dayAvg = materialize(all | where Day between (start .. end) | summarize DailyCount = sum(DailyCount) by TenantId, TenantName);
let avgAll = materialize(all | where Day < start | summarize AvgMonth = avg(DailyCount) by TenantId);
let halfThreshold = Threshold / 2.0;
avgAll
| join kind=inner dayAvg on TenantId
| extend HighImpactAlerts = iff(DailyCount > AvgMonth * Threshold / 100.0, 0,
                            iff(DailyCount < AvgMonth * halfThreshold / 100.0, 2, 1))
| project TenantName, HighImpactAlerts, BaselineAvg = AvgMonth, TimeRangeAvg = DailyCount
```

Display a tile or honeycomb per tenant with a text status as well as color. `HighImpactAlerts` is `0` above the configured threshold, `1` between thresholds, and `2` below half the threshold.

Despite its name, `TimeRangeAvg` is a selected-period total, not a daily average. The formula compares that total with a percentage of the daily baseline; don't interpret it as a percentage increase over the baseline. Days without matches are excluded, and tenants need both baseline data and selected-period matches to appear.

### Example 2: Top alerts by tenant

Use this view to identify tenants with the most activity matching your home workspace's threat intelligence.

For each tenant, extract alert indicators, count occurrences by indicator, and retain indicators matching `MTI`. Tag the results with tenant information. The query then combines the branches and ranks tenants:

```kql
let TopLimitation = 250;
union hint.spread=20 isfuzzy=true hint.concurrency=16
(
    // IOC extraction block over SecurityAlert1
    | summarize hint.strategy=shuffle Alerts = count() by IOC
    | top 500000 by Alerts
    | join kind=leftsemi hint.remote=local hint.strategy=shuffle (MTI) on $left.IOC == $right.TI_Entity
    | extend TenantId = "<target-tenant-id>", TenantName = "targetTenantName1"
),
( /* same branch for SecurityAlert0 */ )
| summarize Alerts = sum(Alerts) by TenantId, TenantName
| order by Alerts desc
| take TopLimitation
```

Display the results as a bar chart by tenant. A high count identifies a tenant to examine, but it measures matching indicator occurrences, not distinct alerts. One alert can contribute several occurrences.

### Example 3: Alerts with IOC over time

Track each threat-intelligence-matched indicator over time. Each branch builds a time series and retains indicators that match `MTI`:

```kql
let TimeGrain = 2h;
union hint.spread=20 isfuzzy=true hint.concurrency=16
(
    // IOC extraction block over SecurityAlert1
    | make-series TotalAlerts = count() default=0 on TimeGenerated from StartTime to EndTime step TimeGrain by IOC
    | join kind=leftsemi hint.remote=local hint.strategy=shuffle (MTI) on $left.IOC == $right.TI_Entity
    | extend TenantId = "<target-tenant-id>", TenantName = "targetTenantName1"
),
( /* same branch for SecurityAlert0 */ )
```

Display a time chart split by indicator and filtered by tenant. Set `TimeGrain` to a positive interval. This query builds series before matching, so it also processes indicators that the join later discards.

### Example 4: Top IOCs

Rank indicators across tenants and show their threat-intelligence source, threat types, confidence, and IP country information. This example uses an enriched `MTI` definition:

```kql
let MTI = materialize(
    ActiveTI
    | extend ThreatTypes1 = iff(allThreats, IndicatorType, set_intersect(IndicatorType, dynamic(['*'])))
    | where array_length(ThreatTypes1) > 0
    | summarize ThreatTypes = make_set(ThreatTypes1) by IndicatorId, TI_Entity, SourceSystem, ConfidenceScore
);
union hint.spread=20 isfuzzy=true hint.concurrency=16
(
    // IOC extraction block over SecurityAlert1
    | summarize Alerts = count() by IOC
    | top 500000 by Alerts
    | join kind=inner hint.remote=local hint.strategy=shuffle (MTI) on $left.IOC == $right.TI_Entity
),
( /* same branch for SecurityAlert0 */ )
| summarize Alerts = sum(Alerts) by IOC, SourceSystem, tostring(ThreatTypes), ConfidenceScore
| order by Alerts desc, IOC asc
| take TopLimitation
| extend CountryJson = parse_json(geo_info_from_ip_address(IOC))
| extend CountryCode = iff(isempty(CountryJson), "N/A", CountryJson.country)
| project IOC, Alerts, ThreatTypes, SourceSystem, CountryCode, ConfidenceScore
```

Display a grid of indicators and their intelligence. The aggregation doesn't identify affected tenants; pair it with Example 9 for tenant context. Different intelligence sources can produce multiple rows for one indicator. Non-IP indicators return `N/A` for country.

### Example 5: IOCs first spotted

Find matched indicators seen in the selected period but not elsewhere in the 30-day lookback. The query separates the reporting period from the comparison data:

```kql
let all = materialize(union hint.spread=20 isfuzzy=true hint.concurrency=16
(
    // IOC extraction block over SecurityAlert1, with TimeGenerated > ago(30d)
    // and: | extend Day = startofday(TimeGenerated)
    | summarize DailyCount = count() by IOC, Day
    | join kind=leftsemi hint.remote=local hint.strategy=shuffle (MTI) on $left.IOC == $right.TI_Entity
    | extend TenantId = "<target-tenant-id>", TenantName = "targetTenantName1"
),
( /* same branch for SecurityAlert0 */ ));
let start = startofday(StartTime);
let end = endofday(EndTime);
let rangeOccurence = materialize(all | where Day between (start .. end));
let allResults = materialize(all
    | where Day < start or Day > end
    | join kind=rightanti rangeOccurence on IOC
    | summarize Total = sum(DailyCount) by IOC, TenantId, TenantName);
allResults
| summarize OverallTotal = sum(Total) by IOC
| sort by OverallTotal desc
| take TopLimitation
| join kind=rightsemi allResults on IOC
```

Display a grid of newly observed indicators or a stacked bar by tenant. "First spotted" means absent from the comparison data, not absent from all historical records. The query expands the selected period to whole days.

### Example 6: Top threat actors

Use home-workspace threat intelligence to associate matched indicators with threat actors. Before using this excerpt, retain `InternalId` in `MTI` as required by the comment:

```kql
let actors = ThreatIntelObjects
    | where StixType == 'threat-actor'
    | extend Data1 = parse_json(Data)
    | extend Actor = tostring(Data1.name), InternalId = tolower(tostring(Data1.id));
let relationships = ThreatIntelObjects
    | where StixType == 'relationship'
    | extend Data1 = parse_json(Data)
    | where (Data1.source_ref startswith_cs "indicator" and Data1.target_ref startswith_cs "threat-actor")
         or (Data1.target_ref startswith_cs "indicator" and Data1.source_ref startswith_cs "threat-actor")
    | extend
        Indicator = tolower(tostring(iff(Data1.source_ref startswith_cs "indicator", Data1.source_ref, Data1.target_ref))),
        ActorId = tolower(tostring(iff(Data1.source_ref startswith_cs "threat-actor", Data1.source_ref, Data1.target_ref)));
let actorsWithIndicators = MTI     // MTI summarized by InternalId, IndicatorId, TI_Entity
    | join kind=inner relationships on $left.InternalId == $right.Indicator
    | join kind=inner actors on $left.ActorId == $right.InternalId
    | project Indicator, ActorId, Actor, TI_Entity;
let allResults = materialize(union hint.spread=20 isfuzzy=true hint.concurrency=16
(
    // IOC extraction block over SecurityAlert1
    | summarize Alerts = count() by IOC
    | join kind=inner hint.remote=local hint.strategy=shuffle (actorsWithIndicators) on $left.IOC == $right.TI_Entity
    | extend TenantId = "<target-tenant-id>", TenantName = "targetTenantName1"
),
( /* same branch for SecurityAlert0 */ )
| summarize Hits = sum(Alerts) by Actor, TenantId, TenantName);
allResults
| summarize TotalHits = sum(Hits) by Actor
| order by TotalHits desc
| take TopLimitation
| join kind=rightsemi allResults on Actor
```

Display a stacked bar of actors by tenant. Both threat-intelligence tables are required. Multiple relationships between an indicator and an actor can count the same hits more than once.

### Example 7: Top threat types

Compare activity associated with threat types, such as phishing or command and control. This query expands indicator types and ranks their matched occurrences:

```kql
let MTI = materialize(
    ActiveTI
    | extend ThreatTypes = iff(allThreats, IndicatorType, set_intersect(IndicatorType, dynamic(['*'])))
    | where array_length(ThreatTypes) > 0
    | mv-expand ThreatType = IndicatorType
    | summarize by IndicatorId, TI_Entity, tostring(ThreatType)
);
let allResults = materialize(union hint.spread=20 isfuzzy=true hint.concurrency=16
(
    // IOC extraction block over SecurityAlert1
    | summarize Alerts = count() by IOC
    | join kind=inner hint.remote=local hint.strategy=shuffle (MTI) on $left.IOC == $right.TI_Entity
    | extend TenantId = "<target-tenant-id>", TenantName = "targetTenantName1"
),
( /* same branch for SecurityAlert0 */ )
| summarize Threats = sum(Alerts) by ThreatType, TenantId, TenantName);
allResults
| summarize TotalThreats = sum(Threats) by ThreatType
| order by TotalThreats desc
| take TopLimitation
| join kind=rightsemi allResults on ThreatType
```

Display a pie or bar chart with a tenant filter. The query filters on selected threat types but expands all of each retained indicator's types. An indicator selected through one type can therefore contribute to other types too.

### Example 8: Threat types list

Populate a workbook threat-type dropdown from active home-workspace intelligence:

```kql
ActiveTI
| mv-expand ThreatType = IndicatorType
| distinct tostring(ThreatType)
| take TopLimitation
```

This query reads only the home workspace. Results aren't explicitly sorted and are limited by `TopLimitation`.

### Example 9: Coordinated campaign by IOC

Use this view as an early-warning signal for activity affecting multiple organizations. It doesn't require a threat-intelligence match.

The query counts indicator occurrences in each tenant, then uses a self-join to retain indicators found in different tenants:

```kusto
let tenantsIOC = materialize(union hint.spread=20 isfuzzy=true hint.concurrency=16
(
    // IOC extraction block over SecurityAlert1
    | summarize Alerts = count() by IOC
    | top 500000 by Alerts
    | extend TenantId = "<target-tenant-id>", TenantName = "targetTenantName1"
),
( /* same branch for SecurityAlert0 */ ));
let repeatIOC = materialize(tenantsIOC
    | join kind=inner tenantsIOC on IOC
    | where TenantId != TenantId1
    | distinct IOC);
let allResults = materialize(tenantsIOC
    | join kind=leftsemi repeatIOC on IOC
    | summarize Total = sum(Alerts) by IOC, TenantId, TenantName);
allResults
| summarize TotalAlerts = sum(Total) by IOC
| order by TotalAlerts desc
| take TopLimitation
| join kind=rightsemi allResults on IOC
```

Display shared indicators against affected tenants in a grid or matrix. Investigate the related alerts in those tenants and compare the indicators with your curated threat intelligence. A shared indicator that isn't in the intelligence dataset is a candidate for further analysis, not proof of a coordinated campaign.

### Example 10: Alert IOCs over time

View indicator activity without restricting it to threat-intelligence matches. Unlike Example 3, this query doesn't join to `MTI`:

```kql
union hint.spread=20 isfuzzy=true hint.concurrency=16
(
    // IOC extraction block over SecurityAlert1
    | make-series TotalAlerts = count() default=0 on TimeGenerated from StartTime to EndTime step TimeGrain by IOC
    | extend TenantId = "<target-tenant-id>", TenantName = "targetTenantName1"
),
( /* same branch for SecurityAlert0 */ )
```

Set `TimeGrain` explicitly. The result can be large because all extracted indicators are included. Use tenant filters or result limits in the workbook to control the view.

### Choose additional threat-intelligence views

Use these custom workbook views to answer different investigation questions:

| View | Investigation question |
| --- | --- |
| Tenant activity compared with a baseline | Which tenants have changes in matched indicator activity? |
| Top matched activity by tenant | Which tenants have the most threat-intelligence matches? |
| Matched indicators over time | When did matched activity increase or decrease? |
| Top indicators | Which indicators have the most matches, and what intelligence describes them? |
| First-spotted indicators | Which indicators weren't observed in the comparison period? |
| Threat actors and threat types | Which actors or threat categories are associated with matched indicators? |

Check how each query calculates its results. A baseline that excludes days without matches doesn't represent all days. Threat-actor correlations can count an indicator more than once when multiple relationships connect it to an actor.

## Compare incident activity across tenants

Use custom workbook queries against `SecurityIncident` to compare incident volume, severity, classification, and response times. These views complement indicator-level investigation.

1. Select the tenants, time range, and severity filters for the comparison.
2. Retain the latest available snapshot of each incident within each workspace by using `arg_max(TimeGenerated, *)` grouped by `IncidentNumber`. Add the source tenant information before combining workspace results.
3. Choose the incident views that answer your investigation question:

    | View | What to compare |
    | --- | --- |
    | Incident creation and high-severity incidents over time | Changes in incident volume and severity by tenant |
    | Open incidents and duration distribution | Outstanding incidents and how long they've remained open |
    | Incidents ranked by alert count | Incidents with the most associated alerts |
    | Resolution duration and longest time to resolve | Response times for closed incidents |
    | Closed incidents by classification | Classification patterns across tenants |
    | Acknowledgment time | Time between incident creation and its first modification |
    | Incidents by MITRE ATT&CK tactic | Tactics represented in the incident data |
4. Check the reporting period and calculation before comparing tenants. A creation-time filter excludes older incidents from an open-incident view. Resolution metrics use closed incidents; an open incident has no completed resolution duration.
5. Review incidents behind unusual volumes, classifications, or response times. Continue the investigation in the affected tenant, using [Manage cases across multiple tenants](mto-manage-cases) or the incident and alert pages.

Treat first modification as a query-based acknowledgment measure, not a verified acknowledgment event. An incident can also contribute to more than one tactic, so tactic counts aren't a count of distinct incidents.

### Example 11: Incident creation over time

Use this view to see how many incidents each tenant generates and when.

The query filters incidents by creation time, retains their latest snapshots, applies the severity filter, and groups incident creation into time intervals:

```kql
SecurityIncident1
| where CreatedTime between (StartTime .. EndTime)
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| where allSeverities or Severity in~ ('*')
| summarize TotalIncident = count() by bin(CreatedTime, TimeGrain)
| extend TenantId = "<target-tenant-id>", TenantName = "targetTenantName1"
```

After combining tenant branches, display a time chart split by `TenantName`. Compare changes in incident volume across the same reporting period and time grain to identify tenants that need attention.

### Example 12: Open incidents

Count incidents created in the reporting period that aren't closed:

```kql
SecurityIncident1
| where CreatedTime between (StartTime .. EndTime)
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| where allSeverities or Severity in~ ('*')
| where Status != 'Closed'
| count
| extend TenantId = "<target-tenant-id>", TenantName = "targetTenantName1"
```

This isn't a complete backlog count. Older incidents are excluded even when still open.

### Example 13: Open incident duration distribution

Group incident durations into hourly bins to identify tenants with aging incidents:

```kql
let BinSize = 1h;
SecurityIncident1
| where CreatedTime between (StartTime .. EndTime)
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| where allSeverities or Severity in~ ('*')
| extend LastModifiedTime = iff(Status != 'Closed', now(), LastModifiedTime)
| extend OpenTime = LastModifiedTime - CreatedTime
| extend BinTime = round(OpenTime / BinSize)
| summarize AmountPerHour = count() by BinTime
| order by BinTime desc
| extend TenantId = "<target-tenant-id>", TenantName = "targetTenantName1"
```

Display a histogram. Despite the example's name, the query includes closed incidents: open incidents are measured until now, and closed incidents until their last modification. Durations are rounded to the nearest bin.

### Example 14: Top incidents by alert count

Identify incidents with the most associated alerts. The excerpt ranks incidents within a tenant and indicates the additional global ranking after the workspace union:

```kql
SecurityIncident1
| where CreatedTime between (StartTime .. EndTime)
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| where allSeverities or Severity in~ ('*')
| extend AlertsCount = parse_json(AdditionalData).alertsCount
| project Title, IncidentName, IncidentNumber, AlertsCount, CreatedTime
| order by tolong(AlertsCount) desc
| take TopLimitation
| extend TenantId = "<target-tenant-id>", TenantName = "targetTenantName1"
// after the union: | order by tolong(AlertsCount) desc | take TopLimitation
```

Apply the final sort and limit described in the comment after combining tenant branches. Without that step, the results remain per-tenant rankings.

### Example 15: Average mean time to resolve

Compare average resolution durations for incidents closed during the reporting period:

```kql
SecurityIncident1
| where ClosedTime between (StartTime .. EndTime)
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| where allSeverities or Severity in~ ('*')
| where Status == 'Closed'
| extend BinTime = round((ClosedTime - CreatedTime) / BinSize)
| summarize Average = avg(BinTime)
| extend TenantId = "<target-tenant-id>", TenantName = "targetTenantName1"
```

Define `BinSize` before using this query. It rounds each duration before averaging, so the result has less precision than an average of raw durations. The reporting period is based on closure time.

### Example 16: Longest time to resolve

Rank incidents within each tenant by resolution time in minutes:

```kql
SecurityIncident1
| where CreatedTime between (StartTime .. EndTime)
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| where allSeverities or Severity in~ ('*')
| extend Minutes = round((ClosedTime - CreatedTime) / 1m)
| sort by Minutes desc
| take TopLimitation
| project Title, IncidentName, IncidentNumber, Minutes, CreatedTime
| extend TenantId = "<target-tenant-id>", TenantName = "targetTenantName1"
```

The reporting period is based on creation time. Open incidents have no completed resolution duration. The limit applies per tenant; a global ranking needs a final sort and limit after the union.

### Example 17: Closed incidents by classification

Use this view to compare true positive, benign positive, false positive, and undetermined classifications.

The query selects incidents closed in the reporting period and counts their classifications:

```kql
SecurityIncident1
| where ClosedTime between (StartTime .. EndTime)
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| where allSeverities or Severity in~ ('*')
| where Status == 'Closed'
| summarize count() by Classification
| sort by Classification desc
| take TopLimitation
| extend TenantId = "<target-tenant-id>", TenantName = "targetTenantName1"
```

Keep the tenant information when comparing classifications across organizations. A high false-positive rate can identify a tenant whose detections need tuning. For a combined classification view, aggregate by `Classification` after the workspace union.

### Example 18: Average mean time to acknowledge

Review the example's first-action metric, with care: the supplied query measures every incident that isn't closed until now, even when it was already acknowledged:

```kql
SecurityIncident1
| where CreatedTime between (StartTime .. EndTime)
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| where allSeverities or Severity in~ ('*')
| extend FirstModifiedTime = iff(Status != 'Closed', now(), FirstModifiedTime)
| extend BinTime = round((FirstModifiedTime - CreatedTime) / BinSize)
| summarize Average = avg(BinTime)
| extend TenantId = "<target-tenant-id>", TenantName = "targetTenantName1"
```

Define `BinSize` before execution. Don't treat this result as a strict acknowledgment-time measurement. That calculation needs the actual `FirstModifiedTime`, using the current time only when the value is empty.

### Example 19: Incidents by MITRE ATT&CK tactic

Compare the tactics represented in each tenant's incidents:

```kql
SecurityIncident1
| where CreatedTime between (StartTime .. EndTime)
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| where allSeverities or Severity in~ ('*')
| extend Tactics = parse_json(AdditionalData).tactics
| mv-expand Tactic = Tactics
| summarize TacticsCount = count() by tostring(Tactic)
| order by TacticsCount desc
| take TopLimitation
| extend TenantId = "<target-tenant-id>", TenantName = "targetTenantName1"
```

An incident counts once for each listed tactic. For a combined view across tenants, aggregate by tactic after the workspace union.

### Example 20: High severity incidents over time

Track high-severity incident creation by tenant and reporting interval:

```kql
SecurityIncident1
| where CreatedTime between (StartTime .. EndTime)
| summarize arg_max(TimeGenerated, *) by IncidentNumber
| where Severity == 'High'
| extend TenantId = "<target-tenant-id>"
| make-series TotalIncident = count() default=0 on CreatedTime from StartTime to EndTime step TimeGrain by TenantId
| extend TenantName = "targetTenantName1"
```

Display a time chart per tenant, with an explicit positive `TimeGrain`. This view selects high severity directly rather than using the shared severity parameter.

## Interpret query scope and limits

Custom cross-workspace results depend on the selected workspaces, delegated access, filters, and available records. Keep these considerations in mind:

- Use `materialize()` for query results referenced more than once, such as the matchable threat-intelligence set.
- `isfuzzy=true` applies to union source resolution, not every execution failure. In cross-workspace queries, a missing workspace causes the query to fail. Review query warnings before treating results as complete coverage. See the [union operator](/en-us/kusto/query/union-operator).
- Apply per-tenant result limits to control large intermediate result sets. Those limits can omit indicators or incidents from a comparison.
- Split large tenant populations into groups when cross-workspace query limits require it.
- Keep home-workspace threat intelligence and target-workspace alerts distinct. The intelligence describes indicators; the alerts show their occurrences in the tenants you investigate.