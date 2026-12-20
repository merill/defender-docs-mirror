---
title: Protect AI agents in real time using Microsoft Defender - Microsoft Defender XDR | Microsoft Learn
description: Learn how to block unsafe AI agent actions in real time and configure real-time protection rules in Microsoft Defender.
canonicalUrl: https://learn.microsoft.com/en-us/defender-xdr/security-for-ai/ai-agent-real-time-protection
platformId: 73fadc8f-aa21-1c5c-2ed6-d59cde94cfa5
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: j0shbregman
ms.author: joshbregman
breadcrumb_path: /defender-xdr/breadcrumb/toc.json
permissioned-type: public
feedback_system: Standard
feedback_product_url: https://techcommunity.microsoft.com/t5/microsoft-365-defender/bd-p/MicrosoftThreatProtection
ms.reviewer: itaicohen
ms.service: microsoft-defender
ms.update-cycle: 180-days
ms.date: 2026-07-01T00:00:00Z
audience: Admin
ms.topic: how-to
ai-usage: ai-assisted
document_id: 0153dfe6-e4fc-b51c-6bfe-cceb57a8af13
document_version_independent_id: 0153dfe6-e4fc-b51c-6bfe-cceb57a8af13
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-xdr/security-for-ai/ai-agent-real-time-protection.md
site_name: Docs
depot_name: MSDN.defender-xdr
schema: Conceptual
toc_rel: ../toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: security-for-ai/ai-agent-real-time-protection
moniker_range_name: ''
source_path: defender-xdr/security-for-ai/ai-agent-real-time-protection.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-xdr/security-for-ai/ai-agent-real-time-protection.md
---

# Protect AI agents in real time using Microsoft Defender - Microsoft Defender XDR

Deployed AI agents operate autonomously, invoking tools, accessing data, and taking actions in response to natural‑language input. Microsoft Defender provides real-time protection to prevent AI agents from performing unsafe actions during runtime, and lets you control that protection using policies and rules.

To detect, investigate, and hunt for AI agent threats after they occur, see [Detect and investigate threats to AI agents using Microsoft Defender](ai-agent-detection-protection).

Note

Real-time protection policies currently support Microsoft Foundry agents, Microsoft Copilot Studio agents, and Agent 365 Tooling Servers (WorkIQ and Custom MCP) only. Support for additional agent types is not yet available.

Important

\*\*Action required by December 23, 2026, to keep blocking enabled for Copilot Studio agents The existing Microsoft Defender real-time protection onboarding experience for Copilot Studio retires on December 23, 2026. Automatic tenant-level onboarding began rolling out in public preview on November 22, 2026, for supported Copilot Studio agents in tenants with Security for AI agents enabled. Existing blocking settings won't migrate automatically. To maintain blocking, complete the following steps before December 23, 2026:

1. Disable the existing onboarding under Settings &gt; Security for AI &gt; Get started &gt; Copilot Studio.
2. If you configured Microsoft Defender as a threat detection provider in the Power Platform admin center:

- Go to Security &gt; Threat detection &gt; Additional threat detection and protection for Copilot Studio agents.
- Select the configured environment or environment group.
- Clear the Endpoint link (\*\*https://mcsaiagents.security.core.microsoft/v1/protection) and the Azure Entra App ID registered for Defender.
- Select Save and repeat for each configured environment or environment group.

1. Re-create and enable your blocking rules as described in \*\*Configure real-time protection rules on this page. After retirement, real-time protection is managed exclusively through the new real-time protection rules. Agents not covered by an enabled blocking rule operate in audit mode, generating security alerts without blocking actions.

## Prerequisites

- Enable security for AI agents, including the Microsoft 365 app connector. See [Enable security for AI agents using Microsoft Defender](get-started-defender-security-for-ai).
- Local agents are onboarded separately from cloud agents. To protect local AI agents that run on endpoints, set up [AI agent runtime protection in Microsoft Defender for Endpoint](/en-us/defender-endpoint/configure-ai-agent-runtime-protection). Microsoft Defender for Endpoint must run in active mode.

## How real-time protection works

Real-time protection inspects AI agent activity throughout the agentic loop and blocks risky actions before they execute. Coverage depends on the agent type:

- **Agent 365 Tooling Servers (GA)**: Defender integrates with [Work IQ MCP](/en-us/microsoft-agent-365/tooling-servers-overview) to evaluate tool invocations and responses, including invocations of customer MCP tools [onboarded to Agent 365](/en-us/microsoft-365/admin/manage/manage-tools-for-agent).
- **Foundry agents (Preview):** Protection evaluates user requests, agent responses, tool invocations and responses.
- **Copilot Studio agents (Preview)**: Protection currently evaluates tool invocations only.

Note

Real-time protection for Copilot Studio agents is supported only for agents built using the standard agent harness.

There are two types of real-time protection rules:

- **Default rule**: Audits all agents, generating security alerts without blocking actions. This gives you visibility into threats before you enforce blocking.
- **Custom rules**: Block matching actions before they execute and log them as behaviors in the `BehaviorInfo` table, enabling security teams to investigate threats, build custom detections, run hunting queries, and automate responses.

Note

Block events from Microsoft Prompt Shields for Foundry, Copilot Studio and Microsoft Copilot Agent Builder are also recorded as behaviors.

## Supported threat scenarios for real-time protection

Real-time protection inspects agent interactions for threats. When you enable a blocking rule for a threat scenario, interactions that match that scenario are blocked at the intervention point where the threat is detected.

#### Malicious content propagation

Malicious content propagation occurs when an agent receives, generates, or passes along content identified as malicious. For example, an attacker might include a malicious URL in a user request or tool response, which the agent could then share with a user or pass to another tool.

**When blocking is enabled:** Interactions containing detected malicious content are blocked. Depending on where detection occurs, this prevents a user request from reaching the model, a model response from being delivered, a tool request from executing, or a tool response from being passed back to the model.

#### Secret exfiltration

Secret exfiltration occurs when an agent interaction exposes or attempts to transfer secrets, such as API keys, credentials, or access tokens. For example, an agent might retrieve a secret from a connected data source and include it in a response or pass it as an argument to a tool.

**When blocking is enabled:** Interactions identified as secret exfiltration are blocked. This can stop a user request containing an exfiltration attempt, prevent a model response from disclosing a secret, stop a tool call that would transmit a secret, or prevent a tool response containing detected secret exfiltration from reaching the model.

#### Evasion techniques

Evasion techniques attempt to conceal malicious instructions or content to bypass security controls. For example, an attacker might encode or obfuscate content so that its intent is harder to detect.

**When blocking is enabled:** Interactions containing detected evasion techniques are blocked. Protection applies to user requests, model responses, tool requests, and tool responses, preventing the detected content from proceeding through the interaction.

#### Unsafe email domain

An unsafe email domain scenario occurs when an agent attempts to send an email to a recipient whose domain is identified as unsafe or untrusted. For example, an attacker might instruct an agent to send information to an email address on an untrusted domain.

**When blocking is enabled:** A tool call identified as sending email to an unsafe domain is blocked before the tool executes. This scenario is evaluated only at the tool request intervention point. An email address appearing in a user request, model response, or tool response does not, by itself, trigger blocking for this scenario.

## Configure real-time protection rules

To view and manage rules, go to **Settings** &gt; **Security for AI** &gt; **Policies & rules** &gt; **Real-time protection**. A built-in **Default** rule audits all agents. You can create custom rules to block specific detection types and scope them to specific agents.

[![Screenshot of the Real-time protection page in the Microsoft Defender portal showing the list of rules with status, type, action, and scope columns.](media/ai-agent-real-time-protection/real-time-protection-rules-list.png)](media/ai-agent-real-time-protection/real-time-protection-rules-list.png#lightbox)

### Create a real-time protection rule

To create a blocking rule:

1. Sign in to the [Microsoft Defender portal](https://security.microsoft.com).
2. Go to **Settings** &gt; **Security for AI** &gt; **Policies & rules** &gt; **Real-time protection**.
3. Select **Create rule**.
4. On the **Rule details** step, set the rule **Status**, enter a **Rule name** and **Rule description**, then select **Next**.

    [![Screenshot of the Create rule wizard Rule details step with the status toggle, rule name, and rule description fields.](media/ai-agent-real-time-protection/create-rule-details.png)](media/ai-agent-real-time-protection/create-rule-details.png#lightbox)
5. Configure the rule scope and detection types:

    - **Scope**: Choose whether the rule applies to **All** agents or to specific agents.
    - **Exclude**: To exempt specific agents from the rule, choose the agents to exclude. You can filter the list by platform and publish status. Only agents with a Microsoft Entra agent ID appear in the list.

        [![Screenshot of the Choose agents to exclude pane with a platform filter and a list of agents that have an Entra agent ID.](media/ai-agent-real-time-protection/create-rule-exclude-agents.png)](media/ai-agent-real-time-protection/create-rule-exclude-agents.png#lightbox)
    - **Detection types**: Select the threat scenarios that the rule applies to, then select **Apply**.

        [![Screenshot of the detection types dropdown showing Secret exfiltration, Malicious content propagation, Evasion techniques, and Unsafe email domain.](media/ai-agent-real-time-protection/create-rule-detection-types.png)](media/ai-agent-real-time-protection/create-rule-detection-types.png#lightbox)
6. Select **Next**.
7. Confirm the rule name, description, action, scope, detection rules, and status, then select **Create**.

    [![Screenshot of the Review and create step summarizing the rule name, description, action, scope, detection rules, and status.](media/ai-agent-real-time-protection/create-rule-review.png)](media/ai-agent-real-time-protection/create-rule-review.png#lightbox)

### Manage existing rules

On the **Real-time protection** page, select a rule to open its details pane, where you can review the rule configuration and select **Edit rule** to change it. Use **Enable**, **Disable**, and **Delete** in the toolbar to manage rules.

[![Screenshot of the Real-time protection page with a rule selected and the details pane showing the action, scope, and detection rules.](media/ai-agent-real-time-protection/real-time-protection-rule-details.png)](media/ai-agent-real-time-protection/real-time-protection-rule-details.png#lightbox)

## Control prompt evidence in alerts

By default, Microsoft Defender includes prompt snippets exchanged between the user and the agent as evidence in each alert.

Note

For local Windows agents, the device-level setting enables or disables the collection of prompt evidence when AI agent runtime protection is configured. See [Configure prompt evidence collection](/en-us/defender-endpoint/configure-ai-agent-runtime-protection#configure-prompt-evidence-collection).

To configure this setting, go to **Settings** &gt; **Security for AI** &gt; **Prompt evidence collection**, then toggle **Enabled** on or off.

When enabled, the snippets include only the portions of user prompts or agent responses identified as suspicious and relevant to security classification. Sensitive data and secrets are redacted; however, customer conversations might still be sensitive in nature. The evidence is available in the Defender portal as part of each alert.

[![Screenshot of the Prompt evidence collection page with the Enabled toggle and a description of how prompt snippets are surfaced in alerts.](media/ai-agent-real-time-protection/prompt-evidence-collection.png)](media/ai-agent-real-time-protection/prompt-evidence-collection.png#lightbox)