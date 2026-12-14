---
title: Alert tuning in Microsoft Defender XDR - Microsoft Defender XDR | Microsoft Learn
description: Reduce alert noise in Microsoft Defender XDR with custom alert tuning rules and built-in alert tuning rules.
canonicalUrl: https://learn.microsoft.com/en-us/defender-xdr/alert-tuning
platformId: e441e435-da6e-a4a2-ca8e-624e48be8380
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
- m365initiative-m365-defender
- tier1
ms.custom:
- msecd-doc-authoring-1018
- admindeeplinkDEFENDER
ms.topic: how-to
ms.date: 2026-12-08T00:00:00Z
ai-usage: ai-assisted
document_id: d1e3296c-6cd0-274a-c49a-2b0394eaa89c
document_version_independent_id: d1e3296c-6cd0-274a-c49a-2b0394eaa89c
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-xdr/alert-tuning.md
site_name: Docs
depot_name: MSDN.defender-xdr
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: alert-tuning
moniker_range_name: ''
source_path: defender-xdr/alert-tuning.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-xdr/alert-tuning.md
---

# Alert tuning in Microsoft Defender XDR - Microsoft Defender XDR

You can create custom alert tuning rules or review built-in alert tuning rules that reduce reporting noise from common benign activity.

## Tune an alert

As a security operations center (SOC) analyst, one of the top issues is triaging the sheer number of alerts that are triggered daily. While wanting to focus only on high severity and high priority alerts, analysts are also required to triage and resolve lower priority alerts, which tend to be a manual process. Alert tuning (previously *alert suppression*) lets you hide or resolve alerts automatically when expected organizational behavior occurs and rule conditions are met. This streamlines your alert queue and saves triage time.

Alert tuning rules support conditions based on *evidence types* such as files, processes, scheduled tasks, and other types of evidence that trigger alerts. You can add **up to 200** conditions to each alert tuning rule. After creating an alert tuning rule, apply it to the selected alert or any alert type that meets the defined conditions to tune the alert.

Microsoft Defender XDR includes built-in alert tuning rules that help reduce reporting noise from common benign activity. These built-in rules suppress alerts without affecting other features like AIR investigations and email notifications. If the AIR investigation detects malicious or suspicious activity, Defender XDR reactivates the suppressed alert.

You can also create your own custom alert tuning rules to perform one of the following actions when specific conditions are met:

- **Hide alert**: Suppresses the alert and prevents incident creation. Hidden alerts remain in *AlertInfo* and *AlertEvidence* tables. The **Hide alert** action is only applicable for Defender for Endpoint alerts.
- **Resolve alert**: Automatically resolves the alert and related incidents. Matching alerts and their associated incidents are triggered with resolved status.
- **Set as behavior**: Converts matching signals into behaviors. They won’t appear in the alert queue or trigger incidents. Data remains in *BehaviorInfo* and *BehaviorEntities* tables for hunting. This action isn't supported for Defender for Cloud or Microsoft Defender for Office 365 alerts.

Caution

Use alert tuning with caution, for scenarios where known, internal business applications or security tests trigger expected activity.

### Create rule conditions to tune alerts

Create alert tuning rules from the Microsoft Defender XDR **Settings** area or from an alert details page. Select one of the following tabs to continue.

Note

**Detection-source selection, available in preview, lets you choose specific detection sources within each service source** for more precise alert tuning. When you select an entire service source, the rule applies to all detection sources under that service source, **including custom detections**.

# [Create a rule from the Settings page](#tab/settings)
To create an alert tuning rule from the Settings page, follow these steps:

1. In the Microsoft Defender portal, select **Settings &gt; Microsoft Defender XDR &gt; Alert tuning**.

    [![Screenshot of Alert tuning option in Microsoft Defender XDR's Settings page.](media/investigate-alerts/alert-tuning-settings.png)](media/investigate-alerts/alert-tuning-settings.png#lightbox)
2. Select **Add new rule** to tune a new alert, or select an existing rule row to make changes. Selecting the rule title opens a rule details page, where you can view a list of associated alerts, edit conditions, or turn the rule on and off.
3. In the **Tune alert** pane, under **Select service sources**, select the service sources and detection sources where you want the rule to apply. Only services where you have permissions are shown in the list. For example:

    [![Screenshot of the Service/Detection sources area with detection sources expanded in the Tune alert pane.](media/investigate-alerts/alert-tuning-select-service.png)](media/investigate-alerts/alert-tuning-select-service.png#lightbox)
4. In the **Conditions** area, add a condition for the alert's triggers. For example, if you want to prevent an alert from being triggered when a specific file is created, define a condition for the **File:Custom** trigger, and define the file details:

    [![Screenshot of the IOC menu in Tune an alert page.](media/investigate-alerts/alert-tuning-choose-ioc2.png)](media/investigate-alerts/alert-tuning-choose-ioc2.png#lightbox)

    - Listed triggers differ, depending on the service sources you selected. Triggers are all indicators of compromise (IOCs), such as files, processes, scheduled tasks, and other evidence types that might trigger an alert, including AntiMalware Scan Interface (AMSI) scripts, Windows Management Instrumentation (WMI) events, or scheduled tasks.
    - To set multiple rule conditions, select **Add filter** and use **AND**, **OR**, and grouping options to define the relationships between the multiple evidence types that trigger the alert. Further evidence properties are automatically populated as a new subgroup, where you can define your condition values. For wildcard support and case sensitivity, see Use wildcards in rule conditions.
5. In the **Action** area of the **Tune alert** pane, select the relevant action you want the rule to take. Choose from **Hide alert**, **Resolve alert**, or **Set as behavior**.
6. Enter a meaningful name for your alert and a comment to describe the alert, and then select **Save**.

# [Create a rule from the Alerts page](#tab/alerts)
To create an alert tuning rule from an alert details page, follow these steps:

1. In the Microsoft Defender portal, go to the **Alerts** page or an alert details page. If you're on the **Alerts** page, first select the alert you want to tune, and then select **Tune alert**. Depending on your screen resolution, you might need to select the ellipsis (**...**) to see the **Tune alert** option. For example:

    ![Screenshot of the Tune alert option from an alert details pane.](media/investigate-alerts/tune-alert-alert-details.png)

    The **Tune alert** pane opens on the side, where you can define conditions for the alert. For example:

    ![Screenshot of the Tune alert pane from the Alerts page.](media/investigate-alerts/tune-alert-pane-alert-details.png)
2. In the **Alert types** area, select to apply the alert tuning rule only to alerts of the selected type, or any alert type based on the same conditions. If you select **Any alert type based on certain conditions**, also select the service sources and detection sources where you want the rule to apply. Only services where you have permissions are shown in the list. For example:

    ![Screenshot of the Service/Detection sources area with detection sources expanded in the Tune alert pane.](media/investigate-alerts/alert-tuning-alert-details-service-sources.png)
3. In the **Conditions** area, add a condition for the alert's triggers. For example, if you want to prevent an alert from being triggered when a specific file is created, define a condition for the **File:Custom** trigger, and define the file details:

    ![Screenshot of the Conditions area in the Alert tuning pane.](media/investigate-alerts/alert-tuning-alert-details-conditions.png)

    - Listed triggers differ, depending on the service sources you selected. Triggers are all indicators of compromise (IOCs), such as files, processes, scheduled tasks, and other evidence types that might trigger an alert, including AntiMalware Scan Interface (AMSI) scripts, Windows Management Instrumentation (WMI) events, or scheduled tasks.
    - To set multiple rule conditions, select **Add filter** and use **AND**, **OR**, and grouping options to define the relationships between the multiple evidence types that trigger the alert. Further evidence properties are automatically populated as a new subgroup, where you can define your condition values. For wildcard support and case sensitivity, see Use wildcards in rule conditions.
4. In the **Action** area of the **Tune alert** pane, select the relevant action you want the rule to take. Choose from **Hide alert**, **Resolve alert**, or **Set as behavior**.
5. Enter a meaningful name for your alert and a comment to describe the alert.
6. Select **Save**

---

Note

When you create a tuning rule for only the selected alert type, the rule applies to that alert's type, not to all alerts with the same title. To tune all alerts with a specific title, create a rule on the **Alert tuning** page under **Settings** &gt; **Microsoft Defender XDR**, and use an **Alert title** condition.

After creating your alert tuning rule from an alert details page, in the **Successful rule creation** page that appears, add any of the alert-related IOCs as indicators to an *allow list* to prevent them from being blocked in the future. IOCs that are configured as part of the alert tuning rule are selected by default. For example:

1. Add a file to the **Select evidence (IOC) to allow** list. By default, the file that triggered the alert is already selected.
2. Define a scope for the **Select scope to apply to** value. By default, the scope that applies to your alert is selected.
3. Select **Save** to add the file to an allow list and prevent it from being blocked.

#### Use wildcards in rule conditions

Follow these best practices when you use wildcards in alert tuning rules:

- Use `*` with **Equals** or **Not equals** to match part of a value, for example, `prefix*` or `*suffix`. Only `*` is supported as a wildcard, and wildcard matching is case-sensitive.
- Wildcard support depends on the field. Supported fields include alert title, file name, folder path, URL, account domain, device name, process command line, additional fields, parent process, and registry properties.
- Fields such as account name, account UPN, alert severity, alert type, IP addresses, and file hashes don't support wildcards. For IP address ranges, use CIDR notation, such as `10.0.0.0/24`.
- To match text within a value, prefer **Contains** or **Does not contain** instead of using `*` with **Equals** or **Not equals**. These operators are case-insensitive and treat `*` as a literal character, not a wildcard.
- Except for folder paths, avoid ending wildcard patterns with `/` or `\` unless followed by `*`. Trailing slashes in folder paths are normalized automatically.

## Built-in alert tuning rules

Microsoft Defender includes built-in alert tuning rules that help reduce reporting noise from common benign activity. These built-in rules suppress alerts without affecting other features like AIR investigations and email notifications. If the AIR investigation detects malicious or suspicious activity, the new alert is reactivated.

To see the built-in alert tuning rules in the [Microsoft Defender portal](https://security.microsoft.com), go to **System** &gt; **Settings** &gt; **Microsoft Defender XDR** &gt; **Rules** section &gt; **Alert tuning** or directly on the **Alert tuning** page at https://security.microsoft.com/securitysettings/defender/alert_suppression.

Be sure to review these rules to understand how they might affect which alerts appear in the Microsoft Defender portal.

Important

Built-in alert tuning rules don't apply to alerts from [custom detection rules](/en-us/defender-xdr/custom-detections-overview) and [Custom TI](/en-us/defender-endpoint/indicators-overview).

Note

The [Microsoft Security Copilot Phishing Triage Agent](/en-us/defender-xdr/phishing-triage-agent) doesn't classify alerts suppressed by [alert tuning](/en-us/defender-xdr/investigate-alerts#tune-an-alert). Be sure to disable the **Auto-Resolve - Email reported by user as malware or phish** built-in alert tuning rule and any custom tuning rules that suppress this alert.

#### Disable a built-in alert tuning rule

To disable a built-in alert tuning rule, follow these steps:

1. On the **Alert tuning** page, select the built-in rule.
2. In the rule details pane, select **Disable**.

    [![Screenshot of a built-in alert tuning rule details pane with the Disable action.](/en-us/defender-xdr/media/built-in-alert-tuning-rules/disable-built-in-alert-tuning-rule.png)](/en-us/defender-xdr/media/built-in-alert-tuning-rules/disable-built-in-alert-tuning-rule.png#lightbox)