---
title: AI agent risk indicators in Microsoft Defender - Microsoft Defender XDR | Microsoft Learn
description: Review AI agent risk indicators and security recommendations in Microsoft Defender, and use supporting evidence to choose security improvements.
canonicalUrl: https://learn.microsoft.com/en-us/defender-xdr/security-for-ai/ai-agent-risk-indicators-recommendations
platformId: 74a2949c-51a5-7cec-75de-0f878560c700
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: nakashon
ms.author: asnakash
breadcrumb_path: /defender-xdr/breadcrumb/toc.json
permissioned-type: public
feedback_system: Standard
feedback_product_url: https://techcommunity.microsoft.com/t5/microsoft-365-defender/bd-p/MicrosoftThreatProtection
ms.service: microsoft-defender
ms.reviewer: itaicohen
ms.topic: concept-article
ms.date: 2026-12-02T00:00:00Z
ms.custom: msecd-doc-authoring-1032
audience: Admin
ai-usage: ai-generated
document_id: 75a61645-7d4d-917e-2619-f179c3048717
document_version_independent_id: 75a61645-7d4d-917e-2619-f179c3048717
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-xdr/security-for-ai/ai-agent-risk-indicators-recommendations.md
site_name: Docs
depot_name: MSDN.defender-xdr
schema: Conceptual
toc_rel: ../toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: security-for-ai/ai-agent-risk-indicators-recommendations
moniker_range_name: ''
source_path: defender-xdr/security-for-ai/ai-agent-risk-indicators-recommendations.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-xdr/security-for-ai/ai-agent-risk-indicators-recommendations.md
---

# AI agent risk indicators in Microsoft Defender - Microsoft Defender XDR

Risk indicators describe security conditions associated with an AI agent. Security administrators can use indicators and security recommendations in Microsoft Defender to identify and prioritize actionable security improvements.

Use the indicator's context together with the recommendation's description and evidence. Not every indicator represents a configuration error, and not every agent with active indicators has an available recommendation.

## Indicator examples

The following examples show how indicators provide context for exposure and blast radius. They aren't a complete list.

| Indicator | Description | Risk context |
| --- | --- | --- |
| **Weak Instructions** | The agent's instructions lack sufficient operational guidance for safe, predictable behavior. Review the instructions in the context of its capabilities and tools. | Exposure. |
| **Published Agent** | The agent is published and available for use. Its accessibility and authentication requirements provide context for reviewing exposure. | Exposure. |
| **Privileged Business System Access** | The agent has write access to key business systems. Its actions can modify business data or trigger business workflows. | Blast radius. |
| **Running on a Critical Device** | The agent runs on a device identified as critical. The device's criticality provides context for the potential impact of compromise. | Blast radius. |
| **Running on a High-Risk Device** | The agent runs on a device with a high risk level. Review the device risk when investigating the agent's exposure. | Exposure. |
| **Used by a risky user** | The agent is used by a user identified as risky. The associated user's risk provides context for investigating the agent. | Exposure. |

Review an indicator's supporting context before deciding whether it requires a change. Access needed for an agent's intended purpose can still affect the potential impact of compromise.

Note

Microsoft Defender assesses an indicator only when the required platform support and data are available. An indicator that's not shown doesn't establish that the associated condition is absent.

## Recommendation details and evidence

Select a recommendation to understand the condition Microsoft Defender identified and the available corrective action. The recommendation has three tabs:

- **Overview**: The description, severity, related risk indicators, and supporting evidence.
- **Remediation steps**: Guidance for the corrective action.
- **Exposed assets**: The agents affected by the recommendation.

The **Related evidence** section helps explain why the recommendation applies. In the following example, **Use human-in-the-loop control for a high-autonomy AI agent with privileged business system access** identifies a privileged business-system Model Context Protocol (MCP) server as evidence.

The **Related risk indicators** section identifies the security conditions associated with the recommendation. Review the description, related indicators, and evidence together before following the remediation guidance.

[![Screenshot of a human-in-the-loop recommendation showing related indicators and Dynamics 365 Sales MCP server evidence.](media/ai-agent-risk-assessment/agent-recommendation-details-evidence.png)](media/ai-agent-risk-assessment/agent-recommendation-details-evidence.png#lightbox)

## Recommendation examples

The following recommendations illustrate available security improvements and their related indicators. Availability depends on the agent platform and the security information available.

| Recommendation | Description | Related risk indicators |
| --- | --- | --- |
| **Restrict the allowed MCP tools for an AI agent exposed to indirect prompt injection** | Instructions embedded in untrusted content can influence an agent's actions. Restricting its allowed MCP tools limits the actions those instructions can trigger. | Indirect Prompt Injection Exposure. |
| **Configure detailed operational instructions for a published AI agent** | Incomplete instructions can leave a published agent's expected behavior unclear. Define operational guidance based on its intended capabilities, knowledge sources, and tools. | Published Agent; Weak Instructions. |
| **Reduce data exfiltration risk for a high-autonomy AI agent** | An agent that acts without human oversight can expose data through unintended actions. Review its data access and tools to reduce the risk of unauthorized disclosure. | Data Exfiltration Exposure; High Autonomy. |
| **Use human-in-the-loop control for a high-autonomy AI agent with privileged business system access** | Privileged access can let an autonomous agent modify records or trigger business workflows. Human review of sensitive operations helps reduce unintended changes and unauthorized activity. | High Autonomy; Privileged Business System Access. |

[![Screenshot of three security recommendations with severity, related risk indicators, and exposed asset counts.](media/ai-agent-risk-assessment/agent-risk-recommendations.png)](media/ai-agent-risk-assessment/agent-risk-recommendations.png#lightbox)

Three recommendations are shown from a longer list. The agent name is illustrative; the selected recommendations and their indicator mappings are unchanged.