---
title: SOCHealth in Microsoft Defender (preview) - Microsoft Defender XDR | Microsoft Learn
description: Learn how SOCHealth monitoring in Microsoft Defender reports workload failures, and how the SOCHealth table differs from Microsoft Sentinel health monitoring.
canonicalUrl: https://learn.microsoft.com/en-us/defender-xdr/sochealth-overview
platformId: 2387e5f4-7de6-c668-fb9d-40c6d6b979ae
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: yohasson
ms.author: yohasson
breadcrumb_path: /defender-xdr/breadcrumb/toc.json
permissioned-type: public
feedback_system: Standard
feedback_product_url: https://techcommunity.microsoft.com/t5/microsoft-365-defender/bd-p/MicrosoftThreatProtection
ms.service: defender-xdr
ms.localizationpriority: medium
ms.collection:
- m365-security
- tier3
ms.topic: concept-article
ms.date: 2026-12-21T00:00:00Z
ai-usage: ai-assisted
document_id: 664f8fc0-6c2d-9d3a-2419-b595d90023fa
document_version_independent_id: 664f8fc0-6c2d-9d3a-2419-b595d90023fa
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-xdr/sochealth-overview.md
site_name: Docs
depot_name: MSDN.defender-xdr
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: sochealth-overview
moniker_range_name: ''
source_path: defender-xdr/sochealth-overview.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-xdr/sochealth-overview.md
---

# SOCHealth in Microsoft Defender (preview) - Microsoft Defender XDR

Note

SOCHealth monitoring, including the `SOCHealth` table, is in preview. Features, columns, and values might change before general availability.

Your security operations center (SOC) depends on background processes. These include the actions that your automation rules, playbooks, and agents take on your behalf. When one of them fails, your response can be incomplete without anyone noticing. SOCHealth monitoring helps you find these failures. Learn which workloads it covers, how the health data is stored, and how to use it.

Microsoft Defender records the health of supported workloads in one place, the [SOCHealth](advanced-hunting-sochealth-table) table in advanced hunting. Each record describes one observation about an operation: what ran, its outcome, and the reason for any failure. All supported workloads report to the same columns, so you can monitor them with the same queries and the same alerts.

## What's monitored

The following table lists the workloads that currently report to `SOCHealth`.

| Workload | What's recorded | Learn more |
| --- | --- | --- |
| Automation | Actions and playbooks that run as Microsoft Defender actions. A user, an automation rule, a detection rule, an agent, automatic attack disruption, or another action can start them. Covered actions include case actions and actions in integrated services such as Microsoft Entra ID and AWS. They also include generated playbooks, Azure Logic Apps playbooks that run as Microsoft Defender actions, and **Generic API Call** actions. | [Monitor automation health in Microsoft Defender](sochealth-monitor-automation) |

Each workload reports its own `ResourceType` value, for example `DefenderAction` for automation. Filter on `ResourceType` to query one workload. For the list of values, see [Operation names](advanced-hunting-sochealth-table#operation-names).

## How health data is stored

Health data is collected in the `SOCHealth` table in advanced hunting:

- **Nothing to turn on.** Records start when the table is available for your tenant. Earlier activity isn't backfilled.
- **Tenant-wide.** The table covers your whole tenant, not a single workspace. Every user who can run advanced hunting queries in the tenant can see all `SOCHealth` records.
- **Kept for 90 days.**
- **One run, several records.** A typical operation produces a `Running` record followed by a final record. The final record shows the outcome in `Status` and the specific code, such as `Succeeded` or a failure reason, in `Reason`. All records of the same run share the same `OperationId`.

`SOCHealth` isn't available in US government clouds or sovereign clouds. For all columns, values, and considerations, see [SOCHealth table in the advanced hunting schema](advanced-hunting-sochealth-table).

## Use the health data

Use SOCHealth data to investigate runs, get alerts about failures, and combine it with Microsoft Sentinel health data.

- **Query it.** Run queries on `SOCHealth` in [advanced hunting](advanced-hunting-overview) to see what ran, find failures, and follow a single run from start to end. For ready-to-use queries, see [Sample queries](advanced-hunting-sochealth-table#sample-queries).
- **Get notified.** Create a [custom detection rule](custom-detection-rules) on the table to raise an alert when something fails. Creating the rule requires permission to manage custom detections, in addition to advanced hunting access. For a ready-to-use rule, see [Get notified when automation fails](sochealth-monitor-automation#get-notified-when-automation-fails).
- **Combine it with Microsoft Sentinel health data.** If you also use Microsoft Sentinel health monitoring, combine both tables in one query. For an example, see [Combine with Microsoft Sentinel health data](sochealth-monitor-automation#combine-with-microsoft-sentinel-health-data).

## SOCHealth and Microsoft Sentinel health

Microsoft Sentinel has its own [health monitoring](/en-us/azure/sentinel/health-audit), which writes to the `SentinelHealth` table in your Log Analytics workspace. The two tables are separate: `SOCHealth` doesn't include `SentinelHealth` data, and Microsoft Sentinel health monitoring isn't affected by `SOCHealth`.

Use the following table to find where the health of each resource is reported.

| To monitor | Use |
| --- | --- |
| Actions and playbooks that run as Microsoft Defender actions, including those started by automation rules in the Defender portal, agents, and automatic attack disruption | `SOCHealth` |
| Playbooks that run through the Microsoft Sentinel connector, for example from Microsoft Sentinel automation rules. `SentinelHealth` shows whether the playbook was triggered; for the result of each step, also use Azure Logic Apps diagnostics | [SentinelHealth for automation](/en-us/azure/sentinel/monitor-automation-health) |
| Microsoft Sentinel data connectors | [SentinelHealth for data connectors](/en-us/azure/sentinel/monitor-data-connector-health) |
| Microsoft Sentinel analytics rules | [SentinelHealth for analytics rules](/en-us/azure/sentinel/monitor-analytics-rule-integrity) |

For a column-by-column comparison, see [SOCHealth and SentinelHealth](advanced-hunting-sochealth-table#sochealth-and-sentinelhealth). For Microsoft Sentinel health monitoring, see [Auditing and health monitoring in Microsoft Sentinel](/en-us/azure/sentinel/health-audit).