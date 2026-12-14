---
title: Understand AI agent risk in Microsoft Defender - Microsoft Defender XDR | Microsoft Learn
description: Learn how to interpret AI agent risk, exposure, blast radius, and security recommendations in Microsoft Defender to prioritize security review.
canonicalUrl: https://learn.microsoft.com/en-us/defender-xdr/security-for-ai/ai-agent-risk-assessment
platformId: 3c35c4c3-f22a-d94a-ceb0-c45a8032ee6a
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
ms.topic: concept-article
ms.date: 2026-12-10T00:00:00Z
ms.custom: msecd-doc-authoring-1032
audience: Admin
ai-usage: ai-assisted
document_id: 62d4b65b-7b6c-7ea3-dd4b-12ae810c1c92
document_version_independent_id: 62d4b65b-7b6c-7ea3-dd4b-12ae810c1c92
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-xdr/security-for-ai/ai-agent-risk-assessment.md
site_name: Docs
depot_name: MSDN.defender-xdr
schema: Conceptual
toc_rel: ../toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: security-for-ai/ai-agent-risk-assessment
moniker_range_name: ''
source_path: defender-xdr/security-for-ai/ai-agent-risk-assessment.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-xdr/security-for-ai/ai-agent-risk-assessment.md
---

# Understand AI agent risk in Microsoft Defender - Microsoft Defender XDR

AI agent risk in Microsoft Defender helps security administrators prioritize agents for investigation and security improvements. Review overall risk together with runtime risk, exposure, and blast radius to understand the security conditions associated with an agent.

The inventory includes cloud agents registered with Microsoft Agent 365 and local agents discovered on endpoint devices. Discovery doesn't mean that every risk dimension is supported for an agent. Dynamic agent risk is in preview. For licensing and roles in Microsoft Entra ID Protection, see [Risky agents in Microsoft Entra ID Protection](/en-us/entra/id-protection/concept-risky-agents).

For Defender onboarding and permissions, see [Enable security for AI agents using Microsoft Defender](get-started-defender-security-for-ai).

## Agent inventory risk view

The **AI Agents** inventory provides a list of agents and their risk information so that you can compare agents and prioritize investigation. On the **Cloud agents** tab, the **Dynamic agent risk** column displays each agent's overall risk level. Sort this column to show higher-risk agents first.

The **Dynamic agent risk**, **Runtime level**, **Exposure level**, and **Blast radius level** filters help you focus the list. The **Recommendations**, **Exposure indicators**, and **Blast radius indicators** columns provide additional context for each agent.

[![Screenshot of the cloud-agent inventory showing overall risk, exposure, blast radius, and security indicators.](media/ai-agent-risk-assessment/agent-inventory-risk-levels.png)](media/ai-agent-risk-assessment/agent-inventory-risk-levels.png#lightbox)

Agent names, identifiers, and summary counts in this screenshot are illustrative.

Review the agent's available risk dimensions and supporting indicators before choosing an action. For navigation and investigation steps, see [Review AI agent risk and security posture](ai-agent-inventory#review-ai-agent-risk-and-security-posture).

## Overall agent risk

Dynamic agent risk continuously assesses an agent's exposure, blast radius, and runtime activity using signals from Microsoft Defender, Microsoft Purview, and Microsoft Entra ID, and combines them into one overall risk level. You can view this report in the Microsoft Entra admin center, Microsoft Defender, Microsoft Purview, and Microsoft Agent 365. Each dimension answers a different question about the agent's risk:

| Dimension | What it assesses |
| --- | --- |
| Exposure risk | How susceptible the agent is to attack, based on its configuration, authentication requirements, instructions, and guardrails. Findings appear as exposure indicators, each with a recommendation for how to fix it. |
| Blast radius | The potential impact if the agent is compromised, based on the identities, tools, data, connected systems, and agents it can reach, and the device it runs on for local agents. |
| Runtime risk | Security alerts and detections associated with the agent's activity. |

Think of a house. Exposure risk is an unlocked door. Blast radius is what's inside. Runtime risk is someone trying the handle.

For supported agent types, Dynamic agent risk combines these three dimensions into an overall level of low, medium, or high.

Exposure risk looks at the agent's configuration, such as who can use it, whether it requires authentication, and how autonomously it acts. When a configuration condition is confirmed, it becomes an exposure indicator that helps explain the risk level. For example, an agent that runs on a trigger and uses tools that make decisions on its behalf is flagged as running with high autonomy. Each indicator is weighted by the inherent risk of its condition, and the indicators add up to a starting point, so no single indicator sets the level.

Exposure also produces recommendations, such as adding human approval for impactful actions. Each recommendation has its own level, is attached to the indicators it addresses, and adds weight when those conditions combine into a risky pattern. Fixing an indicator removes its whole contribution, while fixing only another part of a combination removes just the extra weight.

Blast radius maps what an attacker could reach if the agent were compromised, including its identities, tools, data, resources, and connected agents, and for a local agent, the device it runs on. It also uses indicators, such as an agent running on a device that Microsoft Defender for Endpoint identifies as critical.

Runtime risk reflects potentially malicious activity, based on alerts and detections from across the three products. It provides evidence of possible exploitation of a weakness identified through exposure assessment, which adds confidence and urgency to an investigation. It can also reveal exposure and blast radius that configuration alone doesn't show, so runtime data feeds back into those dimensions.

An alert counts more when it lines up with a weakness the agent already has. Repeats of the same alert don't stack, and detections that have proven more reliable carry more weight. Blast radius then determines the potential impact. Risk signals help prioritize investigation; they aren't definitive proof of compromise.

Risk follows an agent through its lifecycle. When an agent is created, Dynamic agent risk evaluates its configuration and access to establish exposure risk and blast radius, and it recalculates them as the agent changes. Configuration and access changes are picked up a few times a day. A newly created agent might still be under assessment and not yet appear in every report.

Once the agent is active, Microsoft Defender, Microsoft Purview, and Microsoft Entra ID Protection monitor it for runtime risk where supported. As overall risk changes, any enabled risk-based Conditional Access policy evaluates the new level and can block agents that reach its threshold. Reaching high overall risk requires medium or high runtime risk, or an administrator's confirmation of compromise. Exposure and blast radius alone cap an agent at medium, which lets you fix a risky setup before anyone attacks it and keeps these agents from being blocked by policies that target high risk.

Review agents in priority order, starting with high-risk agents. Microsoft Defender, Microsoft Entra, Microsoft Purview, and Microsoft Agent 365 show the available risk dimensions for supported agent types, so you can start in the portal you work in.

Runtime risk calls for investigation in Microsoft Defender XDR or Microsoft Entra ID Protection. Exposure risk calls for working through the agent's recommendations with its owner. Blast radius calls for removing access, tools, and connections the agent doesn't need. In the Microsoft Entra admin center, administrators can confirm compromise, disable the agent, dismiss the risk, or confirm that the agent is safe.

Over time, an alert's effect on risk fades, and alerts that have been resolved fade faster than open ones, depending on how they are classified. If nothing new happens, the agent settles back to the level that its setup and reach justify. An alert from weeks ago doesn't keep an agent at high risk indefinitely. If the weakness behind it remains, exposure risk keeps the agent on your review list, and if the activity returns, the level rises again within minutes.

Dynamic agent risk assessment is supported for the following:

| **Agent type** | **What risk is assessed** |
| --- | --- |
| Agents that act under their own identity (e.g., agents built with Microsoft Foundry or Copilot Studio) | ✅ Overall risk✅ Exposure risk✅ Runtime risk✅ Blast radius |
| Local agents running on Windows devices | For each instance of the agent:✅ Overall risk✅ Exposure risk✅ Runtime risk✅ Blast radius |
| Agents that act on behalf of a user (e.g., agents built with Agent Builder in Microsoft 365 Copilot, SharePoint agents, and agents built with Microsoft 365 Agents Toolkit) | ❌ Overall risk✅ Exposure risk❌ Runtime risk✅ Blast radius |
| Cloud agents running outside of the Microsoft cloud | Not supported |
| Local agents running on non-Windows devices | ❌ Overall risk✅ Exposure risk❌ Runtime risk✅ Blast radius |

In Microsoft Defender, review **Dynamic agent risk** alongside **Runtime level**, **Exposure level**, and **Blast radius level**. The shared definition and coverage are also available in [How dynamic agent risk works](/en-us/entra/id-protection/concept-risky-agents#how-dynamic-agent-risk-works).

Not every alert associated with an agent contributes to dynamic agent risk. Use the contributing signals shown in the risk experience rather than assuming that every visible alert changes the overall value.

[![Screenshot of Travel Planning Assistant showing High runtime risk, Medium exposure, and Low blast radius.](media/ai-agent-risk-assessment/agent-dynamic-risk-summary.png)](media/ai-agent-risk-assessment/agent-dynamic-risk-summary.png#lightbox)

### When dynamic agent risk isn't available

An overall **N/A** value means that dynamic agent risk isn't applicable to the agent. Exposure and blast-radius values might still be available. Review those values separately; they don't provide an overall dynamic agent risk level.

For assessment coverage by agent type, see [How dynamic agent risk works](/en-us/entra/id-protection/concept-risky-agents#how-dynamic-agent-risk-works) in Microsoft Entra ID Protection.

An unavailable runtime assessment isn't the same as a supported assessment with no contributing risk signals. **None** and **N/A** have different meanings, as described in Risk levels and assessment status.

## Exposure level

Exposure indicators provide context about conditions such as the agent's configuration, instructions, and accessibility. Configuration issues identified by security recommendations can also contribute to exposure.

For example, **Weak Instructions** indicates that an agent's instructions don't contain sufficient guidance to help ensure safe and predictable behavior.

A high exposure level is a reason to review the agent's configuration, active exposure indicators, and security recommendations. Use each recommendation's description and evidence to decide which configuration changes are appropriate. Exposure alone doesn't establish that the agent is compromised.

## Blast radius

The agent's permissions, tools, connected systems, and accessible data provide context for its blast radius.

Review which systems and data the agent can access and whether its permissions allow it to read information, modify records, or perform other operations. For local agents, also consider the device and the access rights and privileges of the user running the agent.

For example, **Privileged Business System Access** indicates write access to key business systems. Access that an agent needs for its intended purpose can still be relevant to the potential impact of compromise.

Blast radius describes potential impact, not damage that has already occurred.

## Local-agent risk

Microsoft Defender considers device and user context when assessing local agents. Local agents often run with broad permissions on the device and can execute under the user's identity, inheriting the user's access rights and privileges.

The **Local agents** inventory shows available risk levels and device-related and user-related indicators. For example, indicators can identify an agent running on a high-risk device or being used by a risky user.

[![Screenshot of the local-agent inventory showing risk levels and device-related and user-related indicators.](media/ai-agent-risk-assessment/local-agent-inventory-risk-levels.png)](media/ai-agent-risk-assessment/local-agent-inventory-risk-levels.png#lightbox)

Device names, device identifiers, accounts, domains, and summary counts in this screenshot are illustrative.

The available indicators, evidence, and recommendations depend on the agent type and available security information. For discovery requirements, see [Discover local AI agents in Microsoft Defender for Endpoint](/en-us/defender-endpoint/discover-local-ai-agents).

## Risk levels and assessment status

An agent's risk level helps you prioritize review. Assessment status provides context about whether Microsoft Defender has enough information to evaluate the agent.

| Risk level | Description |
| --- | --- |
| **High** | Prioritize the assessed risk for investigation and mitigation. |
| **Medium** | Review the assessed risk and address the contributing conditions. |
| **Low** | Review lower-priority risk in the context of the agent's purpose and access. |
| **None** | The assessment found no contributing risk for that field. This value doesn't guarantee that the agent is safe. |
| **N/A** | The risk assessment isn't applicable to that agent or dimension. Don't interpret this value as an absence of risk. |

These field values apply to overall risk, runtime, exposure, and blast radius where each assessment is supported. Assessment availability depends on the agent's supported capabilities and available security information. For details, see When dynamic agent risk isn't available.

## Risk indicators

A risk indicator represents a security condition associated with an agent. Exposure and blast-radius indicators can be based on configuration, tools, access, settings, and endpoint and user context.

An indicator isn't always something that can be remediated. It might reflect the agent's intended purpose or design. For example, an agent might require access to critical business systems to perform its function.

Note

Not all risk indicators apply to all agent platforms. Microsoft Defender assesses an indicator only when the required platform support and data are available.

Use indicators to understand the conditions associated with exposure and blast radius. For examples and recommendation mappings, see [AI agent risk indicators and recommendations](ai-agent-risk-indicators-recommendations).

## Security recommendations

Security recommendations identify actionable changes that can reduce an agent's exposure or address an unsafe configuration. Review the **Security recommendations** tab for available actions.

A recommendation can show related risk indicators to help explain the condition it addresses. For example, **Configure detailed operational instructions for a published AI agent** is associated with **Published Agent** and **Weak Instructions**.

An agent's risk level and its available recommendations answer different questions. A high-risk agent might have no recommendations when none of its active indicators match an available recommendation. A lower-risk agent might receive a recommendation when Microsoft Defender identifies an actionable configuration issue.

Review the recommendation's description, evidence, and remediation guidance before making a change. For examples, see [AI agent risk indicators and recommendations](ai-agent-risk-indicators-recommendations).