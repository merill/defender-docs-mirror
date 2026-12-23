---
title: Protect AI assets from emerging threats and vulnerabilities using Microsoft Defender - Microsoft Defender XDR | Microsoft Learn
description: Learn how Microsoft Defender secures AI workloads across their lifecycle - from build and configuration to runtime - and supports organizations in managing AI security risks.
canonicalUrl: https://learn.microsoft.com/en-us/defender-xdr/security-for-ai/defender-security-for-ai
platformId: ce35dcc1-febb-bec8-cbb5-9b8d1bf4dd42
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: shragar
ms.author: shragar
breadcrumb_path: /defender-xdr/breadcrumb/toc.json
permissioned-type: public
feedback_system: Standard
feedback_product_url: https://techcommunity.microsoft.com/t5/microsoft-365-defender/bd-p/MicrosoftThreatProtection
ms.reviewer: itaicohen
ms.service: microsoft-defender
ms.update-cycle: 180-days
ms.date: 2026-12-16T00:00:00Z
audience: Admin
ms.topic: concept-article
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1015
document_id: 484a4579-07f3-536b-ce88-fa14f7805df0
document_version_independent_id: 484a4579-07f3-536b-ce88-fa14f7805df0
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-xdr/security-for-ai/defender-security-for-ai.md
site_name: Docs
depot_name: MSDN.defender-xdr
schema: Conceptual
toc_rel: ../toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: security-for-ai/defender-security-for-ai
moniker_range_name: ''
source_path: defender-xdr/security-for-ai/defender-security-for-ai.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-xdr/security-for-ai/defender-security-for-ai.md
---

# Protect AI assets from emerging threats and vulnerabilities using Microsoft Defender - Microsoft Defender XDR

Adopting artificial intelligence (AI) introduces new security threats and vulnerabilities beyond the risks posed by traditional applications. AI exposes new attack surfaces across AI agents and applications, the AI models they use, plugins to these assets, and generative AI prompts and responses.

By embedding security into the fabric of AI development and operations, Microsoft lets you build AI responsibly and adopt AI with confidence, at scale. As part of Microsoft’s comprehensive approach to AI security, Microsoft Defender helps you discover AI assets and detect, block, and investigate AI‑specific threats during development, configuration, and runtime execution.

This article provides an overview of the Microsoft Defender capabilities that help secure AI assets against vulnerabilities and emerging threats.

Most AI security discussions focus on attacks that target agents directly, such as prompt injection. However, attackers can also exploit the trusted identities and delegated relationships that agents depend on. Microsoft Defender helps protect both the agent execution path and the identity path that can be used to weaponize trusted agent workflows.

## The AI threat landscape

AI security threats span the full AI lifecycle, from build‑time and configuration risks - such as misconfigurations and insecure dependencies - to runtime threats affecting AI agents and applications.

Key security risks to your AI assets include:

- **Model and supply-chain risks** - The models your AI assets depend on are high-value targets. A single compromised dependency in a model's supply chain can turn every agent and application that relies on it into an attack vector for exfiltrating credentials, installing backdoors, and spreading vulnerabilities across your infrastructure.
- **Agent misconfiguration and over-privilege** - Agents with excessive permissions or improperly configured tool authentication can enable unauthorized access to sensitive resources.
- **Runtime abuse and misuse** - Agents or applications can perform unsafe actions at execution time due to malicious inputs, unexpected reasoning paths, or compromised dependencies.
- **Prompt- and content-based attacks** - Beyond malicious inputs, more subtle tactics, such as zero-click attacks using hidden instructions embedded in emails or retrieved content, can manipulate agent behavior, cause data leakage, or trigger unintended actions.
- **Trusted identity compromise and delegated abuse** - Attackers can compromise a user identity and misuse delegated permissions to drive trusted agent workflows, resulting in malicious actions that appear legitimate.

Addressing these risks requires security controls that span discovery, posture management, detection, and runtime protection.

## Secure AI assets across the AI lifecycle using Microsoft Defender

Microsoft Defender helps security teams address AI risks across the AI lifecycle by providing visibility into AI assets, assessing their security posture, detecting and blocking AI‑specific threats, and providing the signals and context needed to investigate threats - from build time through the AI application and agent lifecycle, including runtime.

[![Diagram of AI lifecycle risks, highlighting usage, agent misbehavior, data leaks, and model threats.](media/defender-security-for-ai/defender-secure-ai-lifecycle.png)](media/defender-security-for-ai/defender-secure-ai-lifecycle.png#lightbox)

The following sections describe how Microsoft Defender applies these capabilities to:

- **AI agents**, where configuration, permissions, and runtime behavior - including tool usage and agent decision‑making - introduce exposure.
- **AI applications and infrastructure**, including models, platforms, services, and integrations, where supply-chain risks, configuration, and deployment weaknesses can create broader attack paths.

## Protect AI agents using Microsoft Defender

AI agents introduce unique security risks because of their ability to reason, invoke tools, access data, and take autonomous actions on connected systems. Securing agents at scale requires centralized visibility, security posture and risk management, runtime protection, and advanced investigation capabilities to detect the root cause of an attack.

[Microsoft Agent 365](/en-us/microsoft-agent-365/overview) provides an enterprise control plane for managing and governing AI agents in your organization. When you enable an Agent 365 license, Microsoft Defender integrates with Agent 365 to secure all managed agents, including [local AI agents on supported endpoints](/en-us/defender-endpoint/local-agent-discovery-overview). The integration provides discovery, posture management, real-time protection, and investigation. Threat detection uses observability data from Microsoft Copilot Studio, Microsoft Foundry, Microsoft Copilot Agent Builder, and agents integrated through the Microsoft Agent 365 SDK.

Microsoft Defender extends AI agent protection with detections for identity-based attack patterns in trusted agent workflows. These detections correlate identity, authorization, and resource signals to help security teams investigate and disrupt attacks involving trusted agents. For more information, see [Protect AI agents from trusted-identity attacks](protect-ai-agents-from-trusted-identity-attacks).

To get started, see [Enable security for AI agents using Microsoft Defender](get-started-defender-security-for-ai).

| Capability | Description | Learn more |
| --- | --- | --- |
| **AI agent discovery** | Discover all agents onboarded to Agent 365, including [local AI agents on supported endpoints](/en-us/defender-endpoint/discover-local-ai-agents) and non-Microsoft agents built using the [Microsoft Agent 365 SDK](/en-us/microsoft-agent-365/developer/). View agent details using Kusto Query Language (KQL) queries in Advanced Hunting in Microsoft Defender, or the AI Assets page in the Defender portal. | [Discover AI agents and assess security posture using Microsoft Defender](/en-us/defender-xdr/security-for-ai/ai-agent-inventory) |
| **Agent security posture management** | Use Advanced Hunting in Microsoft Defender, which provides prebuilt queries to help you identify misconfigurations, risky agent settings, and excessive permissions. | [Discover AI agents and assess security posture using Microsoft Defender](/en-us/defender-xdr/security-for-ai/ai-agent-inventory) |
| **Real-time protection** | Real-time protection evaluates tool invocations and responses against security policies when Agent 365 agents use Work IQ MCP and customer MCP tools onboarded to Agent 365. The default rule audits activity, while custom rules can block matching actions before they execute. Audited and blocked activity is recorded as behaviors in the `BehaviorInfo` table for hunting and automation. | [Protect AI agents in real time using Microsoft Defender](/en-us/defender-xdr/security-for-ai/ai-agent-real-time-protection) |
| **Threat detection, investigation, and hunting** | Near-real-time detections analyze Agent 365 observability data for threats such as indirect prompt injection, evasion techniques, malicious content propagation, secret leakage, large language model (LLM) reconnaissance, and suspicious IP access. Microsoft Defender correlates alerts into incidents, and advanced hunting lets analysts query agent activity with other security data. | [Detect and investigate threats to AI agents using Microsoft Defender](/en-us/defender-xdr/security-for-ai/ai-agent-detection-protection) |
| **Identity compromise detection in trusted agent workflows** | Detects identity-based attack patterns in trusted agent workflows by correlating communication, identity, authorization, and resource signals to support high-confidence SOC investigation and disruption. | [Protect AI agents from trusted-identity attacks](protect-ai-agents-from-trusted-identity-attacks) |

## Integration with Microsoft Entra Agent ID

Note

Integration with Microsoft Entra Agent ID for discovered local agents is in preview.

[Microsoft Entra Agent ID](/en-us/entra/agent-id/what-is-microsoft-entra-agent-id) gives AI agents an identity. Defender links discovered agents to this identity. This link brings agents into a shared framework for risk and governance.

For the additional Windows, antivirus, and licensing requirements for discovered agents, see [Microsoft Entra Agent ID for discovered agents (preview)](/en-us/defender-endpoint/discover-local-ai-agents#microsoft-entra-agent-id-for-discovered-agents-preview).

### Agent discovery and identity

When Defender discovers a supported local agent, it creates the agent's identity in Microsoft Entra Agent ID. The identity links the agent to its user and device. It gives Defender and Entra a common way to refer to the agent.

Agent ID tagging links an agent's activity to its identity. An agent can support discovery without tagging. For example, Defender discovers supported VS Code extensions, but those extensions don't support Agent ID tagging.

For details, see [Local AI agent discovery](/en-us/defender-endpoint/local-agent-discovery-overview) and the [AI agent support matrix](/en-us/defender-endpoint/ai-agent-support-matrix#ai-agent-discovery-support).

### Agent risk and governance

The shared identity connects the agent to risk and governance tools. Defender assesses risk using agent settings, device and user context, and active alerts. Use this context to review risk and decide which controls the agent needs. For details, see [AI agent posture risk in Microsoft Defender](ai-agent-risk-assessment).

Defender runtime signals help assess [dynamic agent risk](/en-us/entra/id-protection/concept-risky-agents). These include detections of malicious prompts and risky actions. This applies to supported local agents on Windows. Microsoft Entra Conditional Access can evaluate this risk. A policy can then block access through a high-risk assistive agent.

These policies target the human user, not an agent user account. Existing user policies still apply.

For setup steps, see [Secure assistive agents with Conditional Access (preview)](/en-us/entra/identity/conditional-access/policy-assistive-agents).

### Coverage and access controls

An identity alone doesn't turn on tagging or enforce a policy. Assistive-agent policies need a supported sign-in flow. The flow must pass the agent's identity to Entra. Not every agent or request meets this requirement.

Keep existing user access policies in place. Test new policies in report-only mode before you enforce them. Blocking a new token request doesn't guarantee that existing tokens or sessions end at once.

License needs also differ for discovery, posture risk, and access controls. See [Discovery licenses](/en-us/defender-endpoint/discover-local-ai-agents#licensing) and [Policy prerequisites](/en-us/entra/identity/conditional-access/policy-assistive-agents#prerequisites).

## Protect AI infrastructure using Microsoft Defender

It’s critical to protect the generative AI models, services, and infrastructure that AI applications and agents depend on. Compromised models, insecure configurations, or exposed dependencies can introduce supply‑chain risks that affect multiple AI workloads.

For information on enabling threat protection for AI infrastructure, see [Enable threat protection for AI services](/en-us/azure/defender-for-cloud/ai-onboarding).

This table lists the Microsoft Defender capabilities that help secure generative AI models and applications:

| Capability | Description | Learn more |
| --- | --- | --- |
| **AI infrastructure discovery** | A unified view of your organization's AI infrastructure, including deployed models, services, and related AI resources. | [AI security posture management](/en-us/azure/defender-for-cloud/ai-security-posture) |
| **AI infrastructure security posture management** | Identify vulnerabilities and misconfigurations across AI artifacts, including models, dependencies, code repositories, and container images.  Use built‑in security recommendations and attack‑path analysis to prioritize remediation.  Continuously assess AI models for security risks such as malware, unsafe operators, serialization vulnerabilities, and exposed secrets throughout the AI lifecycle. | [AI security posture management](/en-us/azure/defender-for-cloud/ai-security-posture) |
| **Threat detection** | Detect threats targeting generative AI applications built with Microsoft Foundry, including suspicious prompt activity and abnormal execution behavior, with contextual signals surfaced in security alerts. | [Alerts for AI services](/en-us/azure/defender-for-cloud/alerts-ai-workloads) |
| **Threat investigation and hunting** | Microsoft Defender incident correlation and Advanced Hunting capabilities help defenders understand the full context and blast radius of AI infrastructure threats. | [Investigate incidents and alerts in the Microsoft Defender portal](/en-us/defender-xdr/incidents-overview) |