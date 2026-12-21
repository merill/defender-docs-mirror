---
title: Manage predictive shielding in Microsoft Defender - Microsoft Defender XDR | Microsoft Learn
description: Review predictive shielding details, enrich prediction data with Defender for Identity, track policy modifications with advanced hunting queries, and undo shielding actions in Microsoft Defender.
canonicalUrl: https://learn.microsoft.com/en-us/defender-xdr/shield-predict-threats-manage
platformId: dc5fda25-e80f-27b6-ef9c-b0538b0dc2eb
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: noa-cafri-microsoft
ms.author: noacafri
breadcrumb_path: /defender-xdr/breadcrumb/toc.json
permissioned-type: public
feedback_system: Standard
feedback_product_url: https://techcommunity.microsoft.com/t5/microsoft-365-defender/bd-p/MicrosoftThreatProtection
ms.service: defender-xdr
ms.localizationpriority: medium
ms.collection:
- m365-security
- tier1
- usx-security
- usx-security
ms.topic: how-to
ms.date: 2026-12-21T00:00:00Z
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1016
document_id: bb2d8cbf-3ccc-0fc4-bfbd-2e02ce1ff105
document_version_independent_id: bb2d8cbf-3ccc-0fc4-bfbd-2e02ce1ff105
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-xdr/shield-predict-threats-manage.md
site_name: Docs
depot_name: MSDN.defender-xdr
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: shield-predict-threats-manage
moniker_range_name: ''
source_path: defender-xdr/shield-predict-threats-manage.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-xdr/shield-predict-threats-manage.md
---

# Manage predictive shielding in Microsoft Defender - Microsoft Defender XDR

Important

Some information in this article relates to a prereleased product which may be substantially modified before it's commercially released. Microsoft makes no warranties, expressed or implied, with respect to the information provided here.

Microsoft Defender uses predictive shielding (Preview) as a proactive defense strategy designed to anticipate and mitigate threats before they materialize. Learn [how predictive shielding works](shield-predict-threats#how-predictive-shielding-works) to dynamically infer risk, anticipate attacker progression, and harden your environment.

This article describes how to manage predictive shielding so that you can enrich your prediction data and understand how predictive shielding actions are applied in your environment.

## Review predictive shielding details and results

The incident details page in Microsoft Defender includes built-in predictive shielding details. Use the incident graph and activity information to assess the predictive shielding impact and status.

Tip

To enrich your predictive shielding data, we recommend that you use the Microsoft Defender for Identity sensor to improve security insights and expand coverage. For more information, see Enrich predictive shielding data.

### Review the incident information

In the **Incidents** page, filter by the **Predictive Shielding** tag to find incidents where predictive shielding is applied.

[![Screenshot of the incident list filtered by the Predictive Shielding tag.](media/shield-predict-threats-manage/shield-predict-threats-filter-incidents.png)](media/shield-predict-threats-manage/shield-predict-threats-filter-incidents.png#lightbox)

Note

While the incident and alert details show historical data from the inception of the incident, the **Activities** tab shows a snapshot of the current status. For more information, see [Track the action status in the Activities tab](autoad-results#track-the-action-status-in-the-activities-tab-preview).

You can then select the relevant incident, and review the incident graph to get the entire [attack story](investigate-incidents#attack-story) and assess the predictive shielding impact and status.

[![Screenshot of predictive shielding data shown in the incident graph, attack story, and disruption summary card.](media/shield-predict-threats-manage/shield-predict-threats-attack-story.png)](media/shield-predict-threats-manage/shield-predict-threats-attack-story.png#lightbox)

You can also review the alert, and disruption information for predictive shielding details and results:

- In the alert details, view the **Predictive shielding** label and the specific threat type identified (for example, ransomware). If you subscribe to incident email notifications, these tags also appear in the emails.

    ![Screenshot of the alert details with the Predictive Shielding label.](media/shield-predict-threats-manage/shield-predict-threats-alert-details.png)
- In the [disruption summary](autoad-results#review-the-attack-disruption-summary-card), view the number of predictive shielding policies invoked as part of this incident, and the number of hardened devices across all policies.

    ![Screenshot of the disruption summary card showing predictive shielding details.](media/shield-predict-threats-manage/shield-predict-threats-disruption-summary.png)

### Review the activity information

On the incident details page, select the **Activities** tab and filter by the **Response** category to get a live snapshot of the activities where predictive shielding actions are applied:

- Review the **Type** column to see the actions triggered by predictive shielding.

    In this example, the **Contain User**, **GPO Hardening**, and **SafeBoot Hardening** actions are applied as part of predictive shielding. Learn more about [predictive shielding actions](shield-predict-threats#predictive-shielding-actions).

    [![Screenshot of the Activities tab filtered by Response category, showing predictive shielding actions.](media/shield-predict-threats-manage/shield-predict-threats-view-activities.png)](media/shield-predict-threats-manage/shield-predict-threats-view-activities.png#lightbox)
- Select the **Triggering alert** column to open the alert details pane, and review the alert that led to the predictive shielding action. For more information, see Review the triggering alert information.
- Review the **Policy status** column to see which hardening policies are currently applied.

Note

The **Performed by** column indicates **Attack Disruption** both for attack disruption and predictive shielding actions. To understand which specific actions apply to predictive shielding, see the [Predictive shielding actions](shield-predict-threats#predictive-shielding-actions).

- Select a specific action to open the activity details pane, which describes the activity, and shows the number of devices where the relevant policy is currently applied.

    ![Screenshot of the activity details pane showing the number of devices hardened by a predictive shielding action.](media/shield-predict-threats-manage/shield-predict-threats-view-activity-details.png)

Tip

While the **Activities** tab displays actions that are specific to the current incident, the Action center displays all activites. To track predictive shielding actions in the Action center, see [Use the Action center](m365d-action-center).

### Review the triggering alert information

To investigate the alert that triggered a specific predictive shielding action, select the triggering alert for the action you are investigating, either from the incident details pane or from the activity page.

[![Screenshot of the alert details pane showing relevant alert data.](media/shield-predict-threats-manage/shield-predict-threats-view-triggering-alert.png)](media/shield-predict-threats-manage/shield-predict-threats-view-triggering-alert.png#lightbox)

In the triggering alert details pane, you can review:

- Which assets are at risk.
- The triggering malicious activity from the **Alert chain**.
- The exposure data used to calculate this risk.

## Enrich predictive shielding data

We recommend that you use the Microsoft Defender for Identity sensor to improve security insights and expand coverage. Using the Defender for Identity sensor adds metadata like usernames, Active Directory details, and group memberships to alerts, making them more actionable.

To add the Defender for Identity sensor, see [Deploy Microsoft Defender for Identity](/en-us/defender-for-identity/deploy/deploy-defender-identity).

### Enriched data example

This example scenario shows how enriched data enhances predictive shielding:

- Both Microsoft Defender for Endpoint and Microsoft Defender for Identity are enabled in the environment.
- An attacker gained a foothold on a jump box and conducted malicious activities that led to compromising a workstation named WSA.
- The enriched data reveals suspicious PowerShell activities on WSA, **indicating the attacker's intent to perform remote credential harvesting on another workstation, WSB**.
- This enrichment adds predictive data on the incident, and indicates intent for further compromise.

![Screenshot of enriched predictive shielding data in an incident, showing user and Active Directory details.](media/shield-predict-threats-manage/shield-predict-threats-enriched-data.png)

## Track policy modifications in advanced hunting

Use [advanced hunting](advanced-hunting-overview) to investigate policy changes and blocked activity on a device.

### Investigate Remote Registry Hardening

To find out whether [Remote Registry Hardening](/en-us/defender-endpoint/respond-machine-alerts#remote-registry-hardening) prevented a remote registry save, look for `RemoteRegistryRpcBlocked` with `ReportType` set to `Prevented`. The `RemoteRegistryHardeningPolicyApplied` and `RemoteRegistryHardeningPolicyRemoved` events report policy changes, not blocked attempts.

For these three events, `PolicyName` is `RemoteRegistryHardening`.

| ActionType | Description |
| --- | --- |
| `RemoteRegistryRpcBlocked` | A remote registry save operation was prevented on the protected device (`ReportType` = `Prevented`). |
| `RemoteRegistryHardeningPolicyApplied` | The device applied the policy (`ReportType` = `PolicyUpdated`, `IsPolicyOn` = `true`). |
| `RemoteRegistryHardeningPolicyRemoved` | The device removed the policy (`ReportType` = `PolicyUpdated`, `IsPolicyOn` = `false`). |

The following query shows all three events in time order. Replace `YOUR_DEVICE_ID` with the Defender device ID of the protected device.

```kusto
let affectedDevice = "YOUR_DEVICE_ID";
DisruptionAndResponseEvents
| where Timestamp > ago(7d) and DeviceId == affectedDevice
| where PolicyName == "RemoteRegistryHardening"
| where (ReportType == "Prevented" and ActionType == "RemoteRegistryRpcBlocked")
    or (ReportType == "PolicyUpdated" and ActionType in ("RemoteRegistryHardeningPolicyApplied", "RemoteRegistryHardeningPolicyRemoved"))
| project Timestamp, DeviceName, ActionType, ReportType, IsPolicyOn
| order by Timestamp asc
```

### Track enabled predictive shielding hardening policies

To find devices in a domain whose latest reported policy state was enabled in the last seven days, replace `YOUR_DOMAIN`. The example uses Remote Registry Hardening. To investigate a different policy, change `selectedPolicy`.

```kusto
let selectedPolicy = "RemoteRegistryHardening";
let selectedDomain = "YOUR_DOMAIN";
DisruptionAndResponseEvents
| where Timestamp > ago(7d) and ReportType == "PolicyUpdated"
| where PolicyName == selectedPolicy and DomainName =~ selectedDomain
| summarize arg_max(Timestamp, IsPolicyOn, DeviceName) by DeviceId
| where IsPolicyOn
```

### Track policy modification events in the environment

To see when policies were applied or removed, query `PolicyUpdated` events and inspect `IsPolicyOn`. The examples below select GPO, Safeboot, and Remote Registry hardening.

```kusto
let selectedPolicies = dynamic(["GpoPrevention", "SafebootPrevention", "RemoteRegistryHardening"]);
DisruptionAndResponseEvents
| where Timestamp > ago(7d) and PolicyName in (selectedPolicies)
| where ReportType == "PolicyUpdated"
| project Timestamp, DeviceId, DeviceName, PolicyName, ActionType, IsPolicyOn
| order by Timestamp desc
```

### Track blocked events related to predictive shielding hardening policies

To see reported enforcement rather than policy changes, use the same policy names and filter on `ReportType`. `Prevented` means the operation was stopped before execution; `Blocked` means an active connection or session was stopped. For field definitions, see [DisruptionAndResponseEvents](advanced-hunting-disruptionandresponseevents-table).

```kusto
let selectedPolicies = dynamic(["GpoPrevention", "SafebootPrevention", "RemoteRegistryHardening"]);
DisruptionAndResponseEvents
| where Timestamp > ago(7d) and PolicyName in (selectedPolicies)
| where ReportType in ("Prevented", "Blocked")
| project Timestamp, DeviceId, DeviceName, PolicyName, ActionType, ReportType
| order by Timestamp desc
```

## Undo actions triggered by predictive shielding

You can undo an action that was applied as part of predictive shielding.

To undo an action, do one of the following:

- In the **Activity** tab of the incident, select the specific action you want to undo.
- [Undo an action from the Action center](m365d-autoir-actions#undo-completed-actions).