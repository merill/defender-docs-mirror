---
title: Monitor automation health in Microsoft Defender - Microsoft Defender XDR | Microsoft Learn
description: Monitor automation health in Microsoft Defender with the SOCHealth table. Find failed actions and playbooks, investigate causes, and set up failure alerts.
canonicalUrl: https://learn.microsoft.com/en-us/defender-xdr/sochealth-monitor-automation
platformId: 88cb83d8-a86b-2711-9fcb-588dbacb07a8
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
ms.topic: how-to
ms.date: 2026-12-23T00:00:00Z
ai-usage: ai-assisted
document_id: 63947894-3a2e-d15e-6942-bf13eb73d6cb
document_version_independent_id: 63947894-3a2e-d15e-6942-bf13eb73d6cb
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-xdr/sochealth-monitor-automation.md
site_name: Docs
depot_name: MSDN.defender-xdr
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: sochealth-monitor-automation
moniker_range_name: ''
source_path: defender-xdr/sochealth-monitor-automation.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-xdr/sochealth-monitor-automation.md
---

# Monitor automation health in Microsoft Defender - Microsoft Defender XDR

Note

The `SOCHealth` table is in preview. Its columns, values, and behavior might change before general availability.

Your security operations center (SOC) relies on automation rules, playbooks, and agents that run actions on your behalf. An action might fail, wait for an approval that never comes, or call an integration that rejects the request. Any of these can leave your response incomplete without anyone noticing.

Microsoft Defender records the health of these actions in the [SOCHealth](advanced-hunting-sochealth-table) table in advanced hunting. Use the table to answer three questions: what ran, whether it worked, and what needs your attention. For an overview of SOCHealth monitoring and the workloads it covers, see [Monitor SOCHealth in the Microsoft Defender portal](sochealth-overview).

For the full list of columns and values, see [SOCHealth table in the advanced hunting schema](advanced-hunting-sochealth-table). All queries in this article filter on `ResourceType == "DefenderAction"` so that they return only automation records, even when other workloads report to the table.

## Prerequisites

- Access to [advanced hunting](advanced-hunting-overview) in the Microsoft Defender portal. Every user who can run advanced hunting queries in the tenant can see all `SOCHealth` records.
- To create the alert rule in Get notified when automation fails, permission to manage [custom detection rules](custom-detection-rules). Use the least-privileged role that grants it.

No setup is needed: records start when the table is available for your tenant. Earlier activity isn't backfilled. `SOCHealth` isn't available in US government clouds or sovereign clouds.

## What's covered

`SOCHealth` contains health records for actions and playbooks that run as Microsoft Defender actions. A user, an automation rule, a detection rule, an agent, automatic attack disruption, or another action can start them. Covered actions and playbooks include:

- Case actions, such as updating a case or sending a case email.
- Built-in actions in integrated services, such as Microsoft Entra ID, AWS, Okta, and Azure Front Door.
- Generated playbooks.
- Azure Logic Apps playbooks that run as Microsoft Defender actions.
- **Generic API Call** actions that send HTTP requests through an [integration profile](siem-defender-configure-integration-profiles).

Playbooks that run through the Microsoft Sentinel connector, for example from Microsoft Sentinel automation rules, don't report to `SOCHealth`. To monitor those playbooks, see [Monitor the health of your automation rules and playbooks](/en-us/azure/sentinel/monitor-automation-health) in Microsoft Sentinel. To see both in one place, see Combine with Microsoft Sentinel health data.

Each record describes one observation about one run of an action. A record can show that an action started by an automation rule failed. It can't tell you whether the rule's conditions matched, why the rule didn't start an action, or whether the rule run as a whole succeeded.

## Check what ran

To check which actions and playbooks ran in the last 24 hours:

1. In the [Microsoft Defender portal](https://security.microsoft.com), open **Advanced hunting**.
2. In the schema pane, find `SOCHealth` under **Health**. If it isn't listed, check that the table is available for your tenant and that you can run advanced hunting queries.
3. Run the following query to see what your automation did in the last 24 hours:

    ```kusto
    SOCHealth
    | where TimeGenerated > ago(24h)
    | where ResourceType == "DefenderAction"
    | summarize Runs = dcount(OperationId) by ResourceKind, ResourceName, Status
    | order by Runs desc
    ```

Read the results as follows:

- `ResourceKind` and `ResourceName` tell you which action or playbook ran.
- `Status` gives the broad outcome: `Success`, `Failure`, or `Informational`. To see the specific code in `Reason` and its explanation in `Description`, use the query in Find failures and fix them.
- A typical run produces a `Running` record followed by a final record. All records of the same run share an `OperationId`, so count runs with `dcount(OperationId)`, not rows. A run reports `Running` before its final outcome, so the same run can appear in more than one `Status` group. Don't add the groups together. In rare cases, a record is delivered twice with the same `RecordId`.

An empty result means that no action reported in the time range. It doesn't mean that your automation is healthy. For example, an automation rule whose conditions never match doesn't produce records.

## Find failures and fix them

Run the following query to list failed runs, what started them, and the object they ran on:

```kusto
SOCHealth
| where TimeGenerated > ago(24h)
| where ResourceType == "DefenderAction"
| where Status == "Failure"
| project TimeGenerated, ResourceKind, ResourceName, Reason, Description,
    CallerType = tostring(AdditionalFields.Caller.Type),
    CallerName = tostring(AdditionalFields.Caller.Name),
    InputType = tostring(AdditionalFields.InputContext.ResourceType),
    InputId = tostring(AdditionalFields.InputContext.ResourceId),
    OperationId
| order by TimeGenerated desc
```

- `CallerType` and `CallerName` show what directly started the action, for example the automation rule (`AutomationRule`) or the agent (`Agent`). When `CallerType` is `Action`, another action, such as a playbook, started it.
- `InputType` and `InputId` show the object the action ran on, when available: an alert, incident, case, recommendation, or schedule.

Use `Reason` to decide what to do:

| Reason | What to do |
| --- | --- |
| `IntegrationNotFound`, `IntegrationUnauthorized`, `IntegrationForbidden` | Verify that the [integration profile](siem-defender-configure-integration-profiles) exists, its credentials are valid, and it has the required permissions. |
| `AuthenticationError` | Authentication or authorization was rejected. Check the identity and permissions that the action uses. |
| `PlaybookDisabled` | Turn the playbook on, or update the automation rule that calls it. |
| `InvalidInput`, `UnsupportedAction` | Check the input that the playbook or automation rule passed to the action. Verify that the action supports the object it ran on. |
| `Timeout`, `ExecutionTimeout`, `TooManyRetries`, `RateLimitExceeded` | Check the target system for completed or partial changes before you retry, because some actions change data. For rate limits, follow the target service's retry guidance. If timeouts, exhausted retries, or rate limits keep happening, reduce how often the automation runs or how much work each run does. |
| `ActionExecutionError`, `ActionProcessingError`, `GeneralError` | Read `Description`, then follow the run. |
| `Rejected`, `Expired` | The action didn't run. If it's still needed, request it again and make sure an approver responds. For how approvals work, see Find actions waiting for approval. |

For every `Status` and `Reason` value, see [Status and Reason values](advanced-hunting-sochealth-table#status-and-reason-values).

To find the automation rules whose actions fail most often, run:

```kusto
SOCHealth
| where TimeGenerated > ago(7d)
| where ResourceType == "DefenderAction"
| where Status == "Failure"
| where tostring(AdditionalFields.Caller.Type) == "AutomationRule"
| summarize FailedRuns = dcount(OperationId), Reasons = make_set(Reason)
    by RuleName = tostring(AdditionalFields.Caller.Name), RuleId = tostring(AdditionalFields.Caller.Id)
| order by FailedRuns desc
```

## Follow one run from start to end

Copy the `OperationId` of a run and run the following query to see every record of that run in order:

```kusto
SOCHealth
| where TimeGenerated > ago(30d)
| where ResourceType == "DefenderAction"
| where OperationId == "<OperationId>"
| project TimeGenerated, Status, Reason, Description, ResourceName, AdditionalFields
| order by TimeGenerated asc
```

To see what happened inside a playbook:

- **Generated playbook**: open the alert or case in `AdditionalFields.InputContext` and check its activity log. `AdditionalFields.CustomData.ExecutionMode` shows whether the run was a `Test` or `Production` run, when known. A missing value doesn't mean `Production`.
- **Azure Logic Apps playbook**: when available, the final record of a run that started includes `AdditionalFields.CustomData.WorkflowRunId`. Use it to open the same run in the Logic Apps run history and see the result of each step.

## Find actions waiting for approval

Some actions need an approval before they run. Such an action reports `Pending`, and its latest record stays `Pending` until someone approves or rejects it. After approval, it runs and reports its result. After rejection, it reports `Rejected`. A request that expires before anyone responds reports `Expired`, and the action doesn't run. If an agent's session is stopped, its open requests still show as `Pending` in `SOCHealth`.

Run the following query to list actions that are still waiting:

```kusto
SOCHealth
| where TimeGenerated > ago(30d)
| where ResourceType == "DefenderAction"
| summarize arg_max(TimeGenerated, Reason, ResourceName, ResourceKind, AdditionalFields) by OperationId
| where Reason == "Pending"
| project TimeGenerated, ResourceName, ResourceKind,
    CallerType = tostring(AdditionalFields.Caller.Type),
    CallerName = tostring(AdditionalFields.Caller.Name),
    InputType = tostring(AdditionalFields.InputContext.ResourceType),
    InputId = tostring(AdditionalFields.InputContext.ResourceId)
| order by TimeGenerated asc
```

Approve or reject the action where it was requested. When an agent requested the action (`CallerType` is `Agent`), respond in the [agent's session in Microsoft Perception](/en-us/security/agentic-security/agentic-security-supervise-work). Requests older than the query's time range don't appear. Widen the range if you expect older requests, up to the 90 days that `SOCHealth` keeps.

After a decision, the action's next records include `AdditionalFields.Approver.Id`, the directory object ID of the user who approved or rejected it, and `AdditionalFields.Approver.Name`, their display name, when available.

## Investigate Generic API Call failures

For a **Generic API Call** HTTP request in a playbook, check the record of the action rather than the record of the playbook. The action record's `ResourceKind` is `Core Actions`, and `AdditionalFields.CustomData` describes the call:

| Property | What it tells you |
| --- | --- |
| `Provider`, `IntegrationId` | The integration and connection used for the call. Treat `IntegrationId` as text, even when it looks like a number. |
| `BaseUrl`, `Method` | The scheme and host of the request URL, without the path or query string, and the HTTP method. |
| `StatusCode`, `ReasonPhrase` | The HTTP status and its standard reason phrase, such as `Not Found`, when available. If no HTTP status is available, `ReasonPhrase` shows the failure reason. |
| `ErrorMessage` | A standard error value from the response on a failed call, when available. Error text from the integration and the full response body aren't included. |

A failure that has no `StatusCode` can happen before the request is sent, so it doesn't prove that the target API received the request.

Run the following query to count failed calls by integration provider, HTTP status, and reason:

```kusto
SOCHealth
| where TimeGenerated > ago(7d)
| where ResourceType == "DefenderAction"
| where ResourceKind == "Core Actions" and Status == "Failure"
| summarize FailedCalls = dcount(OperationId), LastSeen = max(TimeGenerated)
    by Provider = tostring(AdditionalFields.CustomData.Provider),
       HttpStatus = toint(AdditionalFields.CustomData.StatusCode), Reason
| order by FailedCalls desc
```

## Get notified when automation fails

Create a [custom detection rule](custom-detection-rules) that raises an alert for each failed run, within the [custom detection limits](custom-detection-rules).

1. In advanced hunting, run the following query, and then select **Create detection rule**:

    ```kusto
    SOCHealth
    | where ingestion_time() > ago(4h)
    | where ResourceType == "DefenderAction"
    | where Status == "Failure"
    | summarize arg_max(TimeGenerated, *) by OperationId
    | project TimeGenerated, ResourceName, ResourceKind, Reason, Description,
        CallerType = tostring(AdditionalFields.Caller.Type),
        CallerName = tostring(AdditionalFields.Caller.Name),
        InputType = tostring(AdditionalFields.InputContext.ResourceType),
        InputId = tostring(AdditionalFields.InputContext.ResourceId),
        ResourceId, OperationId, RecordId
    ```

    The query returns one row for each failed run. The `ingestion_time()` filter limits each run to records that arrived in the last four hours, which matches the lookback of a rule that runs every hour. It also keeps the rule's first run, which otherwise checks the last 30 days, from going back through a month of failures.
2. In **General**, set **Frequency** to **Every hour**.
3. In **Alert settings**, replace the default alert title and description, which refer to columns that this query doesn't return. You can use up to three columns in each field. For example:

    - **Alert title**: `{{ResourceName}} failed: {{Reason}}`
    - **Description**: `{{Description}}`
4. Under **Custom details**, add `CallerType`, `CallerName`, `InputType`, `InputId`, and `OperationId` so that analysts see what started the run and what it ran on.
5. Under **Entity mapping**, remove any entity that the wizard suggests for `ResourceId`. `ResourceId` identifies an action or playbook definition, not an Azure resource or an OAuth application. The query doesn't return a device or user to map, so the rule has no impacted asset. The wizard shows a warning about the missing impacted asset; you can continue.
6. In **Incident settings**:

    - Consider selecting **Exclude from correlation**, so that automation failures aren't merged into attack incidents. If a failed action belongs to an investigation, follow it from the alert or case in `InputType` and `InputId`.
    - Turn on **Group related alerts, triggered by this custom detection rule, into incidents**. Select **Grouping all alerts triggered by this rule into a single incident**, and set the time frame, for example 24 hours. Alerts from this rule within the time frame are grouped into one incident, instead of one incident for each failed run.
7. Review the settings, and then create the rule.

## Track failures over time

To compare daily runs with failed runs over the last 14 days, run:

```kusto
SOCHealth
| where TimeGenerated > ago(14d)
| where ResourceType == "DefenderAction"
| summarize Runs = dcount(OperationId), FailedRuns = dcountif(OperationId, Status == "Failure")
    by bin(TimeGenerated, 1d)
| render timechart
```

## Combine with Microsoft Sentinel health data

If you also run playbooks through Microsoft Sentinel, [turn on Microsoft Sentinel health monitoring](/en-us/azure/sentinel/enable-monitoring) for your workspace. Then run this query to see failures from both sources in one result:

```kusto
union
    (SOCHealth
    | where TimeGenerated > ago(7d)
    | where ResourceType == "DefenderAction"
    | project TimeGenerated, Source = "SOCHealth", Name = ResourceName, Kind = ResourceKind, Status, Description),
    (SentinelHealth
    | where TimeGenerated > ago(7d)
    | where OperationName in ("Automation rule run", "Playbook was triggered")
    | project TimeGenerated, Source = "SentinelHealth", Name = SentinelResourceName, Kind = SentinelResourceKind, Status, Description)
| where Status in ("Failure", "Partial success")
| order by TimeGenerated desc
```

The two tables are separate and don't share records. For a comparison, see [SOCHealth and SentinelHealth](advanced-hunting-sochealth-table#sochealth-and-sentinelhealth).