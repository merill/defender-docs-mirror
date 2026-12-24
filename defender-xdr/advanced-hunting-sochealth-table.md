---
title: SOCHealth table in the advanced hunting schema - Microsoft Defender XDR | Microsoft Learn
description: Learn about the SOCHealth table in the advanced hunting schema, which holds health records for supported Microsoft Defender workloads, such as automation.
canonicalUrl: https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-sochealth-table
platformId: 51945b35-7495-7192-0a68-2c8b5a0ed3f2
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
ms.subservice: adv-hunting
ms.localizationpriority: medium
ms.collection:
- m365-security
- tier3
ms.custom:
- cx-ti
- cx-ah
ms.topic: reference
ms.date: 2026-12-23T00:00:00Z
ai-usage: ai-assisted
document_id: 463ea0b7-498b-9701-f710-6fd62b0f2425
document_version_independent_id: 463ea0b7-498b-9701-f710-6fd62b0f2425
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-xdr/advanced-hunting-sochealth-table.md
site_name: Docs
depot_name: MSDN.defender-xdr
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: advanced-hunting-sochealth-table
moniker_range_name: ''
source_path: defender-xdr/advanced-hunting-sochealth-table.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-xdr/advanced-hunting-sochealth-table.md
---

# SOCHealth table in the advanced hunting schema - Microsoft Defender XDR

The `SOCHealth` table in the [advanced hunting](advanced-hunting-overview) schema brings together health records from supported Microsoft Defender workloads. Your security operations center (SOC) can use these records to find failures and monitor them over time. Each record describes one observation about an operation: what ran, its outcome, and the reason for any failure. Supported workloads report to the same columns, so you can monitor them with the same queries. Currently, the table contains records for actions and playbooks that run in Microsoft Defender. For an overview, see [Monitor SOCHealth in the Microsoft Defender portal](sochealth-overview). For step-by-step guidance, see [Monitor automation health in Microsoft Defender](sochealth-monitor-automation).

Each row is one health observation, not necessarily a final result. A typical action produces a `Running` record followed by a final record, such as `Succeeded` or a failure reason. An action that needs approval also produces a `Pending` record first. All records of the same run share the same `OperationId`.

## SOCHealth table considerations

The `SOCHealth` table:

- Doesn't need to be turned on. Records start when the table is available for your tenant. Earlier activity isn't backfilled.
- Contains records from the workloads listed in Operation names. Currently, these are actions and playbooks that run as Microsoft Defender actions (`ResourceType` is `DefenderAction`). Use `ResourceType` to filter by workload.
- Doesn't include playbooks that run through the Microsoft Sentinel connector, for example from Microsoft Sentinel automation rules. To monitor those playbooks, use the [SentinelHealth table](/en-us/azure/sentinel/health-table-reference).
- Keeps data for 90 days. The [advanced hunting API](/en-us/graph/api/security-security-runhuntingquery) looks back 30 days by default; set its `Timespan` parameter to query older data.
- Is visible to every user who can run advanced hunting queries in the tenant. These users can see all `SOCHealth` records.
- Isn't available in US government clouds or sovereign clouds.
- Delivers records at least once. In rare cases, a record can be delayed or delivered twice with the same `RecordId`. Count runs with `dcount(OperationId)` rather than counting rows.
- Gives each record a `RecordId`. When you report a problem to Microsoft support, include the `RecordId` and `OperationId` of the affected records.

## Schema reference

Use this reference to construct queries that return information from this table. In the advanced hunting schema pane, find `SOCHealth` under **Health**.

For information on other tables in the advanced hunting schema, [see the advanced hunting reference](advanced-hunting-schema-tables).

Note

This table is in preview. Columns and values might change before general availability.

| Column name | Data type | Description |
| --- | --- | --- |
| `TimeGenerated` | `datetime` | Date and time of the observation in Coordinated Universal Time (UTC), when it happened rather than when the record arrived |
| `OperationName` | `string` | Type of operation that the record reports on, for example `Action execution` |
| `Status` | `string` | Broad outcome: `Success`, `Failure`, or `Informational`. Use this column for filters and alerts. For more information, see Status and Reason values |
| `Reason` | `string` | Short code that explains the status, for example `Running`, `Succeeded`, or `ActionExecutionError`. For more information, see Status and Reason values |
| `Description` | `string` | Human-readable explanation of the observation. Read it for context; use `Status` and `Reason` for filtering |
| `ResourceId` | `string` | Identifier of the action or playbook definition that ran. It identifies the definition, not a single run, so it stays the same for every run. For more information, see Resource values |
| `ResourceName` | `string` | Display name of the resource, when available. Names can change over time, so use `ResourceId` to correlate records |
| `ResourceType` | `string` | Class of resource that `ResourceId` refers to, for example `DefenderAction` |
| `ResourceKind` | `string` | The type of action that ran. Playbooks show `Generated Playbook` or `LogicApps`, and Generic API Call actions show `Core Actions`. All other actions show the name of the action provider, for example `MicrosoftOutlook` or `MicrosoftEntra`. To see the values in your environment, run `SOCHealth \| summarize count() by ResourceKind` |
| `OperationId` | `string` | Identifier of one run. All records of the same run share it. Use it to follow a run from start to end. It identifies a run within one workload, so don't join records from different workloads on this column alone |
| `RecordId` | `string` | Unique identifier of this record. A record that's delivered again keeps the same `RecordId` |
| `WorkspaceId` | `string` | Identifier of the associated Microsoft Sentinel workspace, when applicable. Empty for `DefenderAction` records |
| `AdditionalFields` | `dynamic` | Details specific to the action or playbook, in JSON format. For more information, see AdditionalFields properties |
| `TenantId` | `string` | Tenant attribution in multitenant views. Usually empty in a single tenant |
| `SourceSystem` | `string` | Source metadata. Usually empty for `SOCHealth` records |
| `Type` | `string` | Name of the table: `SOCHealth` |

### Operation names

Each supported workload reports its own `ResourceType` and `OperationName` values.

| ResourceType | OperationName | Status values |
| --- | --- | --- |
| `DefenderAction` | `Action execution` | `Informational`, `Success`, `Failure` |

### Status and Reason values

| Status | Reason | Meaning | What to do |
| --- | --- | --- | --- |
| `Informational` | `Pending` | The action is waiting for approval | Approve or reject the action where it was requested. Use `AdditionalFields.Caller` and `AdditionalFields.InputContext` to find it. Actions requested by an agent (`Caller.Type` is `Agent`) wait for approval in that [agent's session in Microsoft Perception](/en-us/security/agentic-security/agentic-security-supervise-work). The action stays `Pending` until someone approves or rejects it, or until the request expires. If the agent's session is stopped, the request still shows as `Pending` in `SOCHealth` |
| `Informational` | `Running` | The action started running. This isn't a final result | No action needed. Look for the final record with the same `OperationId` |
| `Informational` | `Unknown` | The outcome couldn't be determined | Check the activity log of the incident or case the action ran on (`AdditionalFields.InputContext`), and the result in the system the action ran on |
| `Success` | `Succeeded` | The action completed as intended | No action needed |
| `Failure` | `Rejected` | An approver rejected the action | Review the approver's decision. `AdditionalFields.Approver.Id` shows who rejected it |
| `Failure` | `Expired` | The request expired before anyone approved or rejected it, so the action didn't run | Request the action again, and make sure an approver reviews it in time. For an action requested by an agent, review the [agent's session in Microsoft Perception](/en-us/security/agentic-security/agentic-security-supervise-work) |
| `Failure` | `GeneralError` | The action failed and no more specific reason is available | Read `Description` for details. Check the target system for completed or partial changes before you run the action again |
| `Failure` | `InvalidInput`, `UnsupportedAction` | The action couldn't run with the input it received, or the action isn't supported | Check the input that the playbook or automation rule passed to the action. Verify that the action supports the object it ran on |
| `Failure` | `ActionExecutionError`, `ActionProcessingError` | The action failed while running or while being processed | Read `Description` for details. For a generated playbook, open the activity log of the alert or case in `AdditionalFields.InputContext`. For an Azure Logic Apps playbook, use `AdditionalFields.CustomData.WorkflowRunId`, when available, to open the run in Logic Apps |
| `Failure` | `Timeout`, `ExecutionTimeout`, `TooManyRetries`, `RateLimitExceeded` | The action didn't finish in time, ran out of retries, or hit a rate limit | Check the target system for completed or partial changes before you retry, because some actions change data. For rate limits, follow the target service's retry guidance. If timeouts, exhausted retries, or rate limits keep happening, reduce how often the automation runs or how much work each run does. |
| `Failure` | `PlaybookDisabled` | The playbook is turned off, so it didn't run | Turn the playbook on, or update the automation rule that calls it |
| `Failure` | `AuthenticationError` | The service the action calls rejected its authentication or authorization | Check the identity and permissions that the action uses |
| `Failure` | `IntegrationNotFound`, `IntegrationUnauthorized`, `IntegrationForbidden` | The connection to a third-party integration is missing or was refused | Verify that the [integration profile](siem-defender-configure-integration-profiles) exists, its credentials are valid, and it has the required permissions |
| `Failure` | `Aws...` and `Okta...` codes | A specific error returned by an AWS or Okta integration, for example `AwsServiceFailureException` or `OktaUserNotFound` | Check the target object and the integration's permissions in AWS or Okta |

### Resource values

`ResourceId` and `ResourceName` depend on the type of action that ran:

| ResourceKind | ResourceId | ResourceName |
| --- | --- | --- |
| `Generated Playbook` | Playbook identifier, a globally unique identifier (GUID) | Playbook name |
| `LogicApps` | Azure resource ID of the Logic Apps workflow, in lowercase | Workflow name |
| `Core Actions` | `core:generic-api-call` | `Generic API Call` |
| Other actions | Action definition identifier in the format `<provider>:<action>`, in lowercase, for example `casemanagement:updatecase` | Action name, for example `UpdateCase` |

Some Logic Apps records, mainly from earlier in the preview, show `logicapps:runlogicappsplaybook` as `ResourceId` and `RunLogicAppsPlaybook` as `ResourceName`. On these records, `ResourceId` and `ResourceName` identify the action that ran the playbook, not the workflow, and `ActionOwnership` is `System`.

Tip

For a Logic Apps playbook run that started, the final record can include `AdditionalFields.CustomData.WorkflowRunId`. Use it to open the same run in the Logic Apps run history and see the result of each step.

### AdditionalFields properties

`AdditionalFields` holds a JSON object with details about the action. Access a nested value with dot notation, for example `tostring(AdditionalFields.Caller.Type)`. A property appears only when it applies and a value is available.

| Property | Data type | Description |
| --- | --- | --- |
| `ActionOwnership` | `string` | Who owns the definition: `Customer` for a customer playbook, `System` for a platform action. `Caller` describes who started the run |
| `Caller.Type` | `string` | What directly started the action: `Action`, `User`, `AutomationRule`, `Agent`, `Detection Rule`, `AttackDisruption`, `MDI` (Microsoft Defender for Identity), or `System`. `System` can also mean that no more specific caller was identified |
| `Caller.Id` | `string` | Identifier of the direct caller, when applicable: a user or agent object ID, or a rule or action definition ID. Not reported for `System`, `AttackDisruption`, and `MDI` |
| `Caller.Name` | `string` | Display name of the direct caller, when available |
| `InputContext.ResourceType` | `string` | Type of object the action ran on: `Alert`, `Incident`, `Case`, `Recommendation`, or `Schedule` |
| `InputContext.ResourceId` | `string` | Identifier of that object. Read it together with `InputContext.ResourceType` |
| `Approver.Id` | `string` | Directory object ID of the user who approved or rejected the action. Present on the records written after the decision, for example `Running`, `Succeeded`, `Rejected`, or a failure. Doesn't identify a reviewer who hasn't decided yet |
| `Approver.Name` | `string` | Display name of the user who approved or rejected the action, when available |
| `CustomData.ExecutionMode` | `string` | `Generated Playbook` only: `Test` or `Production`, when known |
| `CustomData.WorkflowRunId` | `string` | `LogicApps` only: identifier of the Logic Apps workflow run, on the final record of a run that started |
| `CustomData.IntegrationId` | `string` | Generic API Call only: identifier of the connection used for the call |
| `CustomData.Provider` | `string` | Generic API Call only: display name of the integration |
| `CustomData.BaseUrl` | `string` | Generic API Call only: scheme and host of the request URL |
| `CustomData.Method` | `string` | Generic API Call only: `GET`, `POST`, `PUT`, `DELETE`, or `PATCH` |
| `CustomData.StatusCode` | `int` | Generic API Call only: HTTP status code, when available |
| `CustomData.ReasonPhrase` | `string` | Generic API Call only: standard HTTP reason phrase, such as `Not Found`, when available. If no HTTP status is available, the failure reason |
| `CustomData.ErrorMessage` | `string` | Generic API Call only: standard error value from the response on a failed call, such as `Not Found`, when available. Error text from the integration and the full response body aren't included |

## Sample queries

A record can occasionally be delivered more than once, so the queries that count runs count distinct `OperationId` values rather than rows. The queries filter on `ResourceType` so that they return only action records, even when other workloads report to the table.

### Find failed runs and why they failed

List failure records from the last 24 hours with their reason, what started them, and the object they ran on.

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

### Summarize outcomes by type of action

Count runs by type of action, status, and reason over the last seven days. A run can appear in more than one group because it reports the reason `Running` before its final outcome.

```kusto
SOCHealth
| where TimeGenerated > ago(7d)
| where ResourceType == "DefenderAction"
| summarize Runs = dcount(OperationId) by ResourceKind, Status, Reason
| order by Runs desc
```

### Count runs by their latest state

Count runs by their latest recorded status and reason in the last 24 hours.

```kusto
SOCHealth
| where TimeGenerated > ago(24h)
| where ResourceType == "DefenderAction"
| summarize arg_max(TimeGenerated, Status, Reason, ResourceName, ResourceKind) by OperationId
| summarize Runs = count() by Status, Reason
```

### Follow one run from start to end

Replace `<OperationId>` with the identifier of a run to see all its records in order.

```kusto
SOCHealth
| where TimeGenerated > ago(30d)
| where ResourceType == "DefenderAction"
| where OperationId == "<OperationId>"
| project TimeGenerated, Status, Reason, Description, ResourceName, AdditionalFields
| order by TimeGenerated asc
```

### Find failures by automation rule

Find the automation rules whose actions failed most often in the last seven days.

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

### Find Generic API Call failures by integration

Count failed Generic API Call runs from the last seven days by integration provider, HTTP status, and reason.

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

### Find actions waiting for approval

List runs whose latest record in the last 30 days is `Pending`.

```kusto
SOCHealth
| where TimeGenerated > ago(30d)
| where ResourceType == "DefenderAction"
| summarize arg_max(TimeGenerated, Reason, ResourceName, ResourceKind) by OperationId
| where Reason == "Pending"
| order by TimeGenerated asc
```

### Show the daily health trend

Chart runs and failed runs per day over the last 14 days.

```kusto
SOCHealth
| where TimeGenerated > ago(14d)
| where ResourceType == "DefenderAction"
| summarize Runs = dcount(OperationId), FailedRuns = dcountif(OperationId, Status == "Failure")
    by bin(TimeGenerated, 1d)
| render timechart
```

To get notified about failures, create a custom detection rule on the table. For a ready-to-use rule, see [Get notified when automation fails](sochealth-monitor-automation#get-notified-when-automation-fails).

## SOCHealth and SentinelHealth

`SOCHealth` and the Microsoft Sentinel [SentinelHealth](/en-us/azure/sentinel/health-table-reference) table are separate tables. `SentinelHealth` keeps working as before, and `SOCHealth` doesn't include its data. To see both in one result, combine them with a `union` query.

| Area | SentinelHealth | SOCHealth |
| --- | --- | --- |
| What it covers | Microsoft Sentinel data connectors, analytics rules, automation rules, and playbooks run through Microsoft Sentinel | Health of supported Microsoft Defender workloads. Currently, actions and playbooks that run as Microsoft Defender actions |
| Where the data is | Your Log Analytics workspace | Microsoft Defender, queried in advanced hunting |
| How to turn it on | Turn on health monitoring for each workspace | Nothing to turn on |
| Scope | One workspace | One tenant |
| Resource columns | `SentinelResourceId`, `SentinelResourceName`, `SentinelResourceType`, `SentinelResourceKind` | `ResourceId`, `ResourceName`, `ResourceType`, `ResourceKind` |
| Details column | `ExtendedProperties` | `AdditionalFields` |
| Linking records of one run | No shared run identifier. Automation rule records list the `RunId` of each triggered playbook in `ExtendedProperties` | `OperationId` |
| Retention | Your workspace retention settings | 90 days |