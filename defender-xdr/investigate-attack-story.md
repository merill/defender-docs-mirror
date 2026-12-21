---
title: Investigate attacks with Attack story in Microsoft Defender - Microsoft Defender XDR | Microsoft Learn
description: Investigate Vulnerability Shielding cases with Attack story summaries, MITRE stages, an interactive graph and timeline, reasoning, assets, evidence, and response activities.
canonicalUrl: https://learn.microsoft.com/en-us/defender-xdr/investigate-attack-story
platformId: e671b3a5-cae5-ea7b-199c-0c5231f779f1
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: yaronyahav-ms
ms.author: yaronyahav
breadcrumb_path: /defender-xdr/breadcrumb/toc.json
permissioned-type: public
feedback_system: Standard
feedback_product_url: https://techcommunity.microsoft.com/t5/microsoft-365-defender/bd-p/MicrosoftThreatProtection
ms.service: defender-xdr
ms.topic: how-to
ms.date: 2026-12-21T00:00:00Z
ms.localizationpriority: medium
ms.collection:
- m365-security
- tier1
- usx-security
ai-usage: ai-generated
document_id: df34ab5b-ebbd-4807-f3ca-7825e0e6a3b2
document_version_independent_id: df34ab5b-ebbd-4807-f3ca-7825e0e6a3b2
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-xdr/investigate-attack-story.md
site_name: Docs
depot_name: MSDN.defender-xdr
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: investigate-attack-story
moniker_range_name: ''
source_path: defender-xdr/investigate-attack-story.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-xdr/investigate-attack-story.md
---

# Investigate attacks with Attack story in Microsoft Defender - Microsoft Defender XDR

Attack story in Microsoft Defender helps you understand an attack through an AI-generated summary, attack stages, an interactive graph and timeline, notable assets, and supporting evidence. Use the experience to investigate attacker activity, assess affected assets, and review Defender's response.

Attack story is available in public preview for cases involving [Vulnerability Shielding](/en-us/defender-endpoint/respond-machine-alerts#application-attack-path-shielding---predictive-shielding). During an attack, this protection helps restrict an attacker's access to vulnerable assets as part of [predictive shielding](shield-predict-threats).

The new experience is distinct from the existing incident graph. For the existing investigation experience, see [Investigate incident cases](investigate-incident-cases).

Important

Some information in this article relates to a prereleased product which may be substantially modified before it's commercially released. Microsoft makes no warranties, expressed or implied, with respect to the information provided here.

## Prerequisites

To use Attack story, you need:

- Access to the Attack story experience in your tenant.
- A case involving Vulnerability Shielding.
- Permissions to manage every incident investigated by the story, including related incidents.

If you don't have the required permissions for any incident investigated by the story, the story isn't displayed. For information about configuring access, see [Microsoft Defender role-based access control](manage-rbac).

## Open an attack story

To start investigating a Vulnerability Shielding case:

1. Sign in to the [Microsoft Defender portal](https://security.microsoft.com).
2. Select **Cases** &gt; **Incident**.
3. Open a case involving Vulnerability Shielding.
4. In the case navigation, select **Artifacts** &gt; **Attack story**.
5. Review the generation timestamp before relying on the story.

    [![Screenshot of the Attack story generation timestamp and View attack story reasoning control in light theme.](media/investigate-attack-story/attack-story-generation-status.png)](media/investigate-attack-story/attack-story-generation-status.png#lightbox)

The screenshots show a demonstration case in light mode.

Stories are generated automatically and updated as new related activity arrives. You don't need to enter a prompt. You can't manually generate, regenerate, or edit a story.

If the case has changed since the story was generated, an out-of-date notice appears. Select **View activities** in the notice to investigate newer activity that might not yet be reflected in the story. Changing the graph view doesn't regenerate the story.

## Review the attack

Start with the summary, then investigate the stages, entities, and evidence relevant to your investigation.

| Part of the experience | How to use it |
| --- | --- |
| Attack summary | Review the narrative, root cause, impact, and potential risk. |
| Attack stages | Follow stage summaries organized by MITRE ATT&CK tactic and inspect related alerts. |
| Graph and timeline | Explore selected entities, their connections, and the sequence of alerts and response actions. |
| Attack story reasoning | Where available, review investigation findings, data-table references, and supporting sources. |
| Notable assets | Review asset involvement, described roles, protection states, and related alerts. |
| Notable evidence | Review selected artifacts, verdicts, remediation status, and impacted assets. |
| Notable activities | Review recorded response actions and inspect their current action or policy details. |

The story provides a focused investigation view rather than every event or artifact in the case. You can continue through the case's other investigation surfaces or the existing incident graph when you need additional context.

### Read the attack summary

Use **Attack Summary** to distinguish reported activity from potential risk.

1. Read **Summary** for the attack narrative and Defender's response.
2. Review **Root cause** for the available explanation of how the attack began. An unestablished initial access mechanism is a limitation of the available evidence, not proof that no initial access occurred.
3. Compare **Impact**, which describes the reported effect on affected assets, with **Potential risk**, which describes what the attacker might have been able to do.
4. Select an asset link to open its entity panel and inspect the supporting context.

    [![Screenshot of Attack Summary with Summary, Root cause, Impact, Potential risk, and MITRE ATT&amp;CK tactics.](media/investigate-attack-story/attack-story-summary.png)](media/investigate-attack-story/attack-story-summary.png#lightbox)

Verify important conclusions against the underlying alerts and events. The AI-generated narrative isn't an independent confirmation of compromise or successful exploitation.

### Follow attack stages

Use **Attack story by MITRE** to review the attack by tactic.

1. Review the stage summaries relevant to your investigation.
2. Review the related alerts and asset references shown on each stage card.
3. Select the related alerts to investigate the evidence behind the stage summary.

    [![Screenshot of a Persistence stage card with its narrative, five related alerts, and one asset.](media/investigate-attack-story/attack-story-stages.png)](media/investigate-attack-story/attack-story-stages.png#lightbox)

A stage summary helps you decide where to investigate next. It doesn't replace the underlying evidence or establish that the story includes every attack stage.

### Explore the graph and timeline

Use the **Attack graph** with its timeline to relate selected entities and connections to alerts and protective actions.

1. Read the node, edge, and path legends. In the **Path** legend, solid lines represent observed activity and dashed lines represent potential activity.
2. Use **Full screen**, **Layout**, **Layers**, **Zoom to fit**, and the zoom controls to inspect the displayed graph.
3. Review the timeline's alert and action cards in time order. Scroll the event-card strip horizontally to see later entries, including Shielding actions.
4. Select a relevant card to inspect its details. For example, a shielding action card opens the associated policy details.

    [![Screenshot of the Attack graph and timeline with Application Exposure Shielding applied and Application Attack Path Shielding applied cards fully visible.](media/investigate-attack-story/attack-story-graph-timeline.png)](media/investigate-attack-story/attack-story-graph-timeline.png#lightbox)

Important

A potential path doesn't establish that an attacker used it. Absence from the selected graph doesn't establish that an activity didn't occur.

Read the status shown on each action card, not only its title. In this example, **Application Exposure Shielding applied** has a **Skipped** status, while **Application Attack Path Shielding applied** has a **Completed** status.

### Inspect a shielding edge

Hover over the shielding connection in the attack graph to review the protection and its context. The hover card shows:

- **What was blocked?** identifies the source device, protected device, and process affected by the restriction.
- **Why was it blocked?** explains why the target received preventive protection.
- **Action timeline** shows the associated action, time, trigger type, and execution status.

[![Screenshot of a shielding-edge hover card showing What was blocked, Why was it blocked, and the completed protection action.](media/investigate-attack-story/attack-story-shielding-edge-hover.png)](media/investigate-attack-story/attack-story-shielding-edge-hover.png#lightbox)

In this example, the explanation says the target was reachable from the compromised source and had vulnerabilities affecting the process. It also states that no attack on the target was observed. Don't interpret the preventive shielding connection as proof that the target was exploited.

### Inspect a shielding action hover

Hover over the **Application Attack Path Shielding** event on the timeline to see the protected device, compromised source device, targeted process, and action time. The tooltip explains the connection restricted by the shielding action without opening the policy details.

[![Screenshot of an Application Attack Path Shielding timeline tooltip identifying the protected device, blocked source device, target process, and action time.](media/investigate-attack-story/attack-story-shielding-hover.png)](media/investigate-attack-story/attack-story-shielding-hover.png#lightbox)

The tooltip doesn't, by itself, establish that an exploitation attempt occurred. Select the event to review execution status and policy details before assessing the current protection.

## View attack story reasoning

Where available, use **View attack story reasoning** to inspect how investigation findings inform the story and the activity selected for the graph.

1. Next to the **Attack story** heading, select **View attack story reasoning**.
2. In **Attack story reasoning report**, check the generation timestamp and AI accuracy notice.
3. Expand **About** to review the explanation of automatic generation and investigation context.
4. Under **Attack story reasoning**, expand a finding to review its **Results** and **Data tables used**.
5. Select **Show more sources** to expand the supporting source references. Review the relevant alerts, assets, or evidence when verifying the finding.

    [![Screenshot of a populated Attack story reasoning report with an expanded finding, results, data tables used, and three supporting sources in light theme.](media/investigate-attack-story/attack-story-reasoning-report.png)](media/investigate-attack-story/attack-story-reasoning-report.png#lightbox)

The investigation can use related alerts, assets, and evidence beyond those currently included in the case. Don't assume that every investigated artifact is selected for the story, graph, or notable-evidence table.

A finding that no activity was observed applies to the telemetry and time window reviewed. It isn't proof that the activity could not have occurred.

If the report isn't available or doesn't include investigation steps, continue through the case's alerts, assets, evidence, and activities. Verify important conclusions against those records before making a response decision.

## Review notable assets

Use **Notable assets in the attack** to understand each selected asset's involvement.

1. Review **Protection state**, **Role in the Attack**, and the related alerts.
2. Select an asset to open its entity panel.
3. Review its related alerts to verify the described role.
4. Continue to **Artifacts** &gt; **Assets** for the broader case asset list when needed.

    [![Screenshot of the notable-assets table showing Potentially Compromised and Shielded states with asset roles and related alerts.](media/investigate-attack-story/attack-story-notable-assets.png)](media/investigate-attack-story/attack-story-notable-assets.png#lightbox)

Distinguish the device involved in suspicious activity from the device that received preventive protection. A shielded device isn't thereby proven compromised. Review the current protection records rather than relying only on the historical story.

## Review notable evidence

Use **Notable evidence in the attack** to inspect selected artifacts supporting the story.

1. Review each artifact's **Type**, **Remediation status**, **Verdict**, **Impacted assets**, and related **Alerts**.
2. Select **View more** when additional rows are available.
3. Review the associated alerts and impacted assets to investigate the artifact in context.
4. Continue to **Artifacts** &gt; **Evidence** or **Artifacts** &gt; **Alerts** when you need information beyond the selected table.

    [![Screenshot of the notable-evidence table with file, URL, and IP evidence and their investigation fields.](media/investigate-attack-story/attack-story-notable-evidence.png)](media/investigate-attack-story/attack-story-notable-evidence.png#lightbox)

An **Unknown** verdict or an empty field isn't a benign verdict or confirmation of completed remediation.

## Understand Vulnerability Shielding in the story

Vulnerability Shielding can protect a vulnerable asset that an attacker could potentially reach and exploit. The protected asset can be different from the device where the attack was detected.

For the attack-time protection mechanism, see [Application Attack Path Shielding](/en-us/defender-endpoint/respond-machine-alerts#application-attack-path-shielding---predictive-shielding). This action blocks communication from a compromised device to a specific vulnerable process on a network-reachable target, while leaving other connections unaffected. For the broader prediction and protection model, see [How predictive shielding works](shield-predict-threats#how-predictive-shielding-works).

When reviewing the story, distinguish between observed attacker activity and preventive protection:

- **Observed activity** is supported by the underlying alerts and events.
- **A potentially exposed or shielded asset** doesn't, by itself, establish that the attacker successfully exploited that asset.
- **A shielding action** doesn't, by itself, establish that malicious traffic was blocked or that the underlying vulnerability was remediated.

Review the associated alerts and protection actions to understand what Defender detected and what protection it applied.

### Review response activities

Use **Notable Activities** to review actions taken to contain or remediate the attack.

1. Review the action title, target, performer, and **Activity status**.
2. Distinguish completed actions from skipped actions. Review any available outcome explanation; don't infer the reason when it isn't provided.
3. Select **View all activities** to review the wider activity record.
4. Select a relevant activity or its timeline card to open the associated details.

    [![Screenshot of shielding activity records showing Completed for Application Attack Path Shielding and Skipped for Application Exposure Shielding.](media/investigate-attack-story/attack-story-notable-activities.png)](media/investigate-attack-story/attack-story-notable-activities.png#lightbox)

### Confirm the current policy status

A **Completed** activity status records execution of an action. It doesn't establish that the associated shielding policy is still active.

1. Open a shielding action's details from the timeline or activity record.
2. Under **Policy details**, review **Triggered on**, **Expires on**, and **Execution status**.
3. Review the related alert and enforcement scope for context.
4. Distinguish the historical action outcome from the policy's current lifetime before deciding what to do next.

    [![Screenshot of shielding policy details showing the trigger time, expiration time, and Completed execution status.](media/investigate-attack-story/attack-story-policy-status.png)](media/investigate-attack-story/attack-story-policy-status.png#lightbox)

In this example, the action completed and the panel shows when the policy expires. For policy management procedures, see [Manage predictive shielding](shield-predict-threats-manage).

## Verify AI-generated information

Attack story uses AI to generate summaries and asset descriptions and to select relevant graph elements and evidence. Underlying graph connections are derived from Defender alerts and events. Alert details, protection states, and response-action records come from Defender.

AI-generated content can be incomplete or inaccurate. Missing telemetry or unavailable source details can also limit the story. Before making a response decision:

1. Check the generation timestamp and any out-of-date notice.
2. Review newer activity separately when it hasn't yet been reflected in the story.
3. Verify important claims against the supporting evidence.
4. Confirm current action and policy status rather than relying only on the historical story.

Attack story supports investigation; it doesn't itself perform containment or remediation actions. AI-generated content is currently available in English only.

## Investigate when a story isn't available

If you can't view an attack story:

1. Confirm that the case involves Vulnerability Shielding.
2. Confirm that you have the required permissions for every incident investigated by the story.
3. Check whether story generation is delayed or unavailable.

Continue investigating through the case's alerts, assets, evidence, activities, and existing incident graph. For these workflows, see [Investigate incident cases](investigate-incident-cases).