---
title: Discover AI agents and assess security posture using Microsoft Defender - Microsoft Defender XDR | Microsoft Learn
description: Learn how to discover AI agents, review their risk and security posture, and access recommendations, incidents, alerts, and Advanced Hunting in Microsoft Defender.
canonicalUrl: https://learn.microsoft.com/en-us/defender-xdr/security-for-ai/ai-agent-inventory
platformId: 231aba6c-37d3-042b-fe60-27f0581557e9
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: noa-cafri-microsoft
ms.author: noacafri
breadcrumb_path: /defender-xdr/breadcrumb/toc.json
permissioned-type: public
feedback_system: Standard
feedback_product_url: https://techcommunity.microsoft.com/t5/microsoft-365-defender/bd-p/MicrosoftThreatProtection
ms.service: microsoft-defender
ms.reviewer: itaicohen
ms.topic: how-to
ms.date: 2026-12-01T00:00:00Z
ms.custom: msecd-doc-authoring-1032
audience: Admin
ai-usage: ai-assisted
document_id: ccd22ac7-a931-e7fb-973f-6fdd1a8ca283
document_version_independent_id: ccd22ac7-a931-e7fb-973f-6fdd1a8ca283
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-xdr/security-for-ai/ai-agent-inventory.md
site_name: Docs
depot_name: MSDN.defender-xdr
schema: Conceptual
toc_rel: ../toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: security-for-ai/ai-agent-inventory
moniker_range_name: ''
source_path: defender-xdr/security-for-ai/ai-agent-inventory.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-xdr/security-for-ai/ai-agent-inventory.md
---

# Discover AI agents and assess security posture using Microsoft Defender - Microsoft Defender XDR

Microsoft Defender provides a centralized inventory of AI agents in your organization and assesses their security posture.

The inventory includes:

- Agents built with Microsoft Copilot Studio, Microsoft Foundry, Microsoft 365, and [supported non-Microsoft platforms](/en-us/microsoft-agent-365/admin/agent-registry).
- [Local AI agents](/en-us/defender-endpoint/local-agent-discovery-overview) discovered on endpoint devices.

Use the **AI Agents** page in the Microsoft Defender portal to review agent configuration, risk levels, risk indicators, recommendations, alerts, tools, identities, and related security context. You can also query agent inventory and configuration data by using Advanced Hunting.

## Prerequisites

- For cloud agents, enable security for AI agents, including the Microsoft 365 connector. See [Enable security for AI agents using Microsoft Defender](get-started-defender-security-for-ai).
- To discover local AI agents that run on endpoints, meet the [local AI agent discovery prerequisites](/en-us/defender-endpoint/discover-local-ai-agents#prerequisites). Local agents are onboarded separately, and discovery doesn't require you to enable AI agent runtime protection.

## Review AI agent risk and security posture

Review an agent's overall risk together with its exposure, blast radius, risk indicators, and available security recommendations.

The available risk indicators, recommendations, tabs, and supporting evidence depend on the agent type and the security information available for that agent.

To review the risk and security posture of AI agents:

1. Sign in to the [Microsoft Defender portal](https://security.microsoft.com/).
2. In the left navigation pane, select **Assets** &gt; **AI agents**.
3. Select the **Cloud agents** tab.

    The inventory includes the following risk-related columns:

    - **Dynamic agent risk**: The overall risk level displayed for the agent.
    - **Exposure level** and **Blast radius level**: The available assessments of likelihood of compromise and potential impact.
    - **Exposure indicators**: Security conditions associated with the agent's likelihood of compromise.
    - **Blast radius indicators**: Security conditions associated with the potential impact if the agent is compromised.
    - **Recommendations**: The number and severity of active security recommendations for the agent.
    - **Alerts**: The number and severity of active alerts associated with the agent.

    [![Screenshot of the cloud-agent inventory showing overall risk, exposure, blast radius, and security indicators.](media/ai-agent-risk-assessment/agent-inventory-risk-levels.png)](media/ai-agent-risk-assessment/agent-inventory-risk-levels.png#lightbox)

    Agent names, identifiers, and summary counts in this screenshot are illustrative.
4. Sort the **Dynamic agent risk** column in descending order to review higher-risk agents first.
5. Use the filter bar to narrow the inventory by **Dynamic agent risk**, **Runtime level**, **Exposure level**, or **Blast radius level**. You can also filter by **Agent name**, **Platform**, or **Status**.
6. Select an agent's risk value to review its runtime, exposure, and blast-radius levels.

    Don't interpret **N/A** as an absence of risk or calculate a fallback overall value from exposure and blast radius. See [When dynamic agent risk isn't available](ai-agent-risk-assessment#when-dynamic-agent-risk-isnt-available).
7. Select **Customize columns** to add, remove, or reorder columns in the inventory.
8. Select an agent to open its details pane.

    The pane displays the risk and configuration information available for the selected agent.
9. Select **Open Agent page** to review more information about the agent.

    The **Overview** tab shows the security and configuration information available for the agent, which can include:

    - Overall risk, runtime, exposure, and blast-radius levels, with associated indicators.
    - Agent configuration details.
    - Identity and authentication information.
    - Endpoint and user context, when available.
    - Attack-surface relationships.
    - Active alerts.
    - Security recommendations.
    - Tools.
    - Model Context Protocol (MCP) servers.
10. Review any additional tabs available for the agent:

    - Select **Security recommendations** to review posture recommendations associated with the agent. Select a recommendation to review its description and supporting evidence on the **Overview** tab, corrective actions on the **Remediation steps** tab, and affected agents on the **Exposed assets** tab.
    - Select **Incidents and alerts** to review security incidents and alerts associated with the agent. Select an incident to open its details pane, or select **Open incident page** for the full investigation experience.

    The available tabs depend on the agent platform and the security information associated with the agent.

For details about overall agent risk, exposure, and blast radius, see [Understand AI agent risk in Microsoft Defender](ai-agent-risk-assessment). For indicator examples and related recommendations, see [AI agent risk indicators and recommendations](ai-agent-risk-indicators-recommendations).

For more information about investigating agent threats, see [Detect and investigate threats to AI agents using Microsoft Defender](ai-agent-detection-protection).

For investigation and response actions in Microsoft Entra ID Protection, see [Investigate agent risk](/en-us/entra/id-protection/concept-risky-agents#investigate-risk).

## Discover and assess AI agents using Advanced Hunting

The [AgentsInfo table](/en-us/defender-xdr/advanced-hunting-agentsinfo-table) in Advanced Hunting provides an inventory of AI agents and their security-relevant properties.

Use the table to:

- Discover AI agents in your environment.
- Review available agent properties, such as authentication, access control, tools, knowledge sources, orchestration settings, endpoint context, and user context.
- Correlate agent inventory information with other security data.

Note

The `AgentsInfo` table replaces the previous `AIAgentsInfo` table as part of the Microsoft Agent 365 transition. For more information, see [Transition Microsoft Copilot Studio and Microsoft Foundry agent security capabilities to Microsoft Agent 365](transition-agent-security-to-agent-365).

To query agent inventory data:

1. Sign in to the [Microsoft Defender portal](https://security.microsoft.com/).
2. Select **Investigation & response** &gt; **Hunting** &gt; **Advanced hunting**.
3. Query the `AgentsInfo` table.

    To use the prebuilt queries maintained by Microsoft, select the **Queries** tab, and then select **AI Agents**. For more information, see [Sample queries](/en-us/defender-xdr/advanced-hunting-agentsinfo-table).

    To return the latest record for each agent, run the following query:

    ```kusto
    AgentsInfo
    | summarize arg_max(Timestamp, *) by AgentId
    | where LifecycleStatus != "Deleted"
    ```

[![Screenshot of Advanced Hunting in Microsoft Defender showing an AgentsInfo query and agent inventory results.](media/ai-agent-inventory/advanced-hunting-ai-agents-query.png)](media/ai-agent-inventory/advanced-hunting-ai-agents-query.png#lightbox)

Important

The `AgentsInfo` table stores multiple snapshots of each agent over time. Use `arg_max(Timestamp, *)` to return the latest state of each agent. For more information, see [arg_max() aggregation function](/en-us/kusto/query/arg-max-aggregation-function).

For more information:

- To query local agents discovered on endpoint devices, see [Discover local AI agents in Microsoft Defender for Endpoint](/en-us/defender-endpoint/discover-local-ai-agents).
- For information about Advanced Hunting, see [Proactively hunt for threats with Advanced Hunting in Microsoft Defender](/en-us/defender-xdr/advanced-hunting-overview).

## Feature availability for GCC customers

Microsoft Defender security for AI capabilities differ between GCC and the commercial offering. The following table lists availability for AI agent discovery and security posture capabilities in GCC.

| Capability | GCC |
| --- | --- |
| **Agent discovery and inventory** | Supported |
| **Agent risk assessment** | Not supported |
| **Security recommendations** | Not supported |
| **Attack surface graph** | Not supported |

For general government environment requirements, see [Microsoft Defender XDR for US Government](../usgov).