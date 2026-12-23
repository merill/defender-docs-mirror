---
title: Local AI agent discovery with Microsoft Defender for Endpoint - Microsoft Defender for Endpoint | Microsoft Learn
description: Learn how Microsoft Defender discovers local AI agents and MCP servers configured on your devices through inventory and investigation capabilities.
canonicalUrl: https://learn.microsoft.com/en-us/defender-endpoint/local-agent-discovery-overview
platformId: 5fbe46e6-1635-6e3d-c6d8-da353b0d5708
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: noa-cafri-microsoft
ms.author: noacafri
breadcrumb_path: /defender-endpoint/breadcrumb/toc.json
feedback_system: Standard
permissioned-type: public
feedback_product_url: https://techcommunity.microsoft.com/t5/security-compliance-and-identity/ct-p/MicrosoftSecurityandCompliance
ms.service: defender-endpoint
ms.topic: overview
ms.custom: msecd-doc-authoring-1030
ms.date: 2026-11-02T00:00:00Z
ai-usage: ai-assisted
document_id: d76258bb-b8c4-0e21-0c6a-94d5623ec4e6
document_version_independent_id: d76258bb-b8c4-0e21-0c6a-94d5623ec4e6
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-endpoint/local-agent-discovery-overview.md
site_name: Docs
depot_name: Learn.defender-endpoint
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: local-agent-discovery-overview
moniker_range_name: ''
source_path: defender-endpoint/local-agent-discovery-overview.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-endpoint/local-agent-discovery-overview.md
---

# Local AI agent discovery with Microsoft Defender for Endpoint - Microsoft Defender for Endpoint

Local AI agents run with user-level permissions and can access files, tools, and services on the devices where they operate. Without visibility into which agents are running and what they can reach, security teams can't assess exposure, enforce governance, or respond to agent-related incidents.

Microsoft Defender discovers local AI agents and their configured MCP servers on onboarded devices. It surfaces these agents in the Microsoft Defender portal. This gives security teams a centralized view of AI agents present in the organization.

Local AI agent discovery is available in preview on Linux and Windows Subsystem for Linux (WSL).

For how discovery connects supported agents to identity, risk, and governance, see [Integration with Microsoft Entra Agent ID](/en-us/defender-xdr/security-for-ai/defender-security-for-ai#integration-with-microsoft-entra-agent-id).

[![Screenshot showing the local AI agents inventory in the Microsoft Defender portal with discovered agents listed.](media/local-agent-discovery-overview/discovery-overview.png)](media/local-agent-discovery-overview/discovery-overview.png#lightbox)

Learn how local AI agent discovery works, review coverage for agents and MCP server configurations, and view discovered agents in the Microsoft Defender portal.

Tip

Defender also provides **AI agent runtime protection** for local agents. When enabled, runtime protection monitors activity in the agentic loop and blocks malicious instructions before the agent can act on them. For more information, see [AI agent runtime protection](ai-agent-runtime-protection-overview).

## Local AI agent discovery on endpoints

Discovery depends on the agent type. For process-based discovery, Defender identifies an agent when it observes the agent's process running. The user doesn't need to submit a prompt or have permission to use the agent's service. An inventory entry isn't proof of active use or successful access to an AI service.

On Windows and macOS, the onboarded Defender for Endpoint client also periodically collects installed VS Code extension data on the endpoint. The client must be running and reporting. Agent inventory discovery through this collection doesn't require antivirus active mode or the extension to run. See the entries marked with footnote 1 and their preview status in the [support matrix](ai-agent-support-matrix#ai-agent-discovery-support).

On Windows and macOS, MCP server configuration discovery requires antivirus active mode and real-time protection.

On Linux, local AI agent discovery works automatically on supported devices onboarded to Microsoft Defender for Endpoint. No additional feature enablement or configuration is required. MCP server configuration discovery requires devices to be in the Insiders-Slow update channel.

For details and requirements, see the [local AI agent discovery prerequisites](discover-local-ai-agents#prerequisites).

Local AI agent discovery isn't a complete inventory of installed software. It provides security context for agents that Defender observes on endpoints, including the device and account associated with the agent. To review known software installed on devices, use [Software inventory in Microsoft Defender Vulnerability Management](/en-us/defender-vulnerability-management/tvm-software-inventory).

When Defender identifies a local AI agent, the agent is displayed as a discoverable asset in the Microsoft Defender portal with visibility into:

- **Local AI agent inventory**: A centralized view of discovered local AI agents with device and user associations and discovery metadata.
- **Exposure map**: Visual relationships between local AI agents, devices, identities, and the resources those identities can access, to help assess potential impact.
- **Advanced hunting**: Hunting for discovery data using Kusto Query Language (KQL) to investigate local AI agents and the resources they can access based on the permissions of the user running them.

## Supported local AI agents and MCP server configurations

Defender discovers local AI agents on Windows and macOS endpoints, and in preview on Linux and Windows Subsystem for Linux (WSL). This includes supported command-line agents, desktop applications, agentic IDEs, VS Code extensions, and Claw-based agent implementations.

Microsoft Defender can also discover local and remote MCP server configurations associated with these agents.

For coverage by agent, operating system, and MCP server configuration, see [Microsoft Defender for Endpoint AI agent support matrix](ai-agent-support-matrix).

Defender associates discovered MCP server configurations with the agent. The available configuration details can include the server name, type, endpoint, and the command used to start a local MCP server. An agent can have multiple configured MCP servers. To query these details, see [Review the MCP servers and tools that local AI agents use](discover-local-ai-agents#review-the-mcp-servers-and-tools-that-local-ai-agents-use).

To learn how to discover and view local AI agents, see [Discover local AI agents](discover-local-ai-agents).

## Broader AI security capabilities

Microsoft Defender's discovery capabilities are part of a comprehensive AI security approach. Microsoft Defender provides other capabilities in your organization's AI ecosystem:

- **Discover cloud and platform agents**: Find agents built with Microsoft Copilot Studio, Microsoft Foundry, Amazon Web Services (AWS) Bedrock, and Google Cloud Platform (GCP) Vertex AI.
- **Detect and investigate threats**: Correlate alerts and investigate suspicious agent behavior in your security infrastructure.

For details on these capabilities and how to apply them, see [Protect AI assets from emerging threats and vulnerabilities using Microsoft Defender](/en-us/defender-xdr/security-for-ai/defender-security-for-ai).