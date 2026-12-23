---
title: Microsoft Defender for Endpoint AI agent support matrix - Microsoft Defender for Endpoint | Microsoft Learn
description: Learn which local AI agents, MCP server configurations, and runtime protection methods Microsoft Defender for Endpoint supports.
canonicalUrl: https://learn.microsoft.com/en-us/defender-endpoint/ai-agent-support-matrix
platformId: fbba1eb6-4eb3-53ec-5a39-1699f4762ddc
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: j0shbregman
ms.author: joshbregman
breadcrumb_path: /defender-endpoint/breadcrumb/toc.json
feedback_system: Standard
permissioned-type: public
feedback_product_url: https://techcommunity.microsoft.com/t5/security-compliance-and-identity/ct-p/MicrosoftSecurityandCompliance
ms.service: defender-endpoint
ms.topic: concept-article
ms.custom: msecd-doc-authoring-1030
ms.date: 2026-12-09T00:00:00Z
ai-usage: ai-generated
document_id: abe9e026-5716-699f-a004-f1f31a28907b
document_version_independent_id: abe9e026-5716-699f-a004-f1f31a28907b
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-endpoint/ai-agent-support-matrix.md
site_name: Docs
depot_name: Learn.defender-endpoint
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: ai-agent-support-matrix
moniker_range_name: ''
source_path: defender-endpoint/ai-agent-support-matrix.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-endpoint/ai-agent-support-matrix.md
---

# Microsoft Defender for Endpoint AI agent support matrix - Microsoft Defender for Endpoint

The Microsoft Defender for Endpoint AI agent support matrix identifies the local AI agents and related scenarios that Defender supports for discovery and runtime protection. Discovery support and runtime protection support are listed separately because they have different operating system and integration requirements.

Only supported combinations appear in the matrix. If a combination isn't listed, it isn't currently documented as supported.

## AI agent discovery support

Local AI agent discovery is generally available on supported Windows and macOS devices, except for the preview scenarios identified in this section. Discovery on Linux and Windows Subsystem for Linux (WSL) is available in preview.

For minimum Defender versions and other requirements, see [Discover local AI agents](discover-local-ai-agents#prerequisites).

AI agent discovery identifies local AI agents and their configured Model Context Protocol (MCP) servers on onboarded devices. The `Name` values in these tables correspond to the `Name` column in the [`AgentsInfo`](/en-us/defender-xdr/advanced-hunting-agentsinfo-table) advanced hunting table. The `Vendor` values correspond to `RawAgentInfo.localAgentMetadata.vendor`.

Discovery depends on the agent type. Defender can identify a running agent process or use installed VS Code extension data that the client periodically collects on Windows and macOS. A running process doesn't imply that the user submitted prompts or successfully accessed an AI service. Extension inventory discovery doesn't require the extension to run. Installing an agent doesn't by itself guarantee an inventory entry. For details, see the [discovery prerequisites](discover-local-ai-agents#prerequisites).

A checkmark in the **Discovers MCP** column indicates that Defender reports remote MCP server data in `McpServers` and local MCP server data in `RawAgentInfo.localAgentMetadata.localMcps`. A dash indicates that MCP server configuration discovery isn't documented for that combination.

A checkmark in the **Discovers agent** column indicates that Defender supports discovery of that local AI agent.

Use the values in the `Name` and `Vendor` columns in your advanced hunting queries. For examples, see [Get an inventory of local AI agents](discover-local-ai-agents#get-an-inventory-of-local-ai-agents) and [Review the MCP servers and tools that local AI agents use](discover-local-ai-agents#review-the-mcp-servers-and-tools-that-local-ai-agents-use).

Note

For runtime protection support, see AI agent runtime protection support.

### Windows

| `Name` | `Vendor` | Discovers agent | Discovers MCP |
| --- | --- | --- | --- |
| Amp CLI | Amp | ✓ | - |
| Antigravity CLI | Google | ✓ | ✓ |
| Antigravity Desktop | Google | ✓ | ✓ |
| Antigravity IDE | Google | ✓ | ✓ |
| Buzz | Block | ✓ | - |
| ChatGPT Classic | OpenAI | ✓ | - |
| ChatGPT Desktop | OpenAI | ✓ | ✓ |
| Claude Code | Anthropic | ✓ | ✓ |
| Claude Desktop | Anthropic | ✓ | ✓ |
| Clawpilot | Microsoft | ✓ | - |
| Cline CLI | Cline | ✓ | ✓ |
| CoCo CLI | Snowflake | ✓ | ✓ |
| CoCo Desktop | Snowflake | ✓ | ✓ |
| Codex CLI | OpenAI | ✓ | ✓ |
| Codex Desktop | OpenAI | ✓ | ✓ |
| Cursor | Anysphere | ✓ | ✓ |
| DeepSeek Harness | DeepSeek | ✓ | - |
| Devin CLI | Cognition | ✓ | - |
| Devin Desktop | Cognition | ✓ | ✓ |
| Droid CLI | Factory | ✓ | - |
| Factory App | Factory | ✓ | - |
| Foundry Local | Microsoft | ✓ | - |
| Gemini CLI | Google | ✓ | ✓ |
| GitHub Copilot App | GitHub | ✓ | ✓ |
| GitHub Copilot CLI | GitHub | ✓ | ✓ |
| Goose CLI | Agentic AI Foundation | ✓ | - |
| Goose Desktop | Agentic AI Foundation | ✓ | - |
| Grok Bot | SpaceXAI | ✓ | - |
| Grok Build | SpaceXAI | ✓ | ✓ |
| Hermes Agent | Nous Research | ✓ | ✓ |
| Junie CLI | JetBrains | ✓ | ✓ |
| Kilo CLI | Kilo Code | ✓ | ✓ |
| Kimi Code CLI | Moonshot AI | ✓ | ✓ |
| Kimi Work | Moonshot AI | ✓ | - |
| Kiro CLI | Amazon | ✓ | ✓ |
| Kiro IDE | Amazon | ✓ | ✓ |
| LM Studio | Element Labs | ✓ | ✓ |
| LM Studio Bionic | Element Labs | ✓ | ✓ |
| Microsoft Scout | Microsoft | ✓ | - |
| Nanobot | Claw | ✓ | - |
| Oh My Pi | Stencil | ✓ | - |
| Ollama Desktop | Ollama | ✓ | - |
| OpenClaw | OpenClaw Foundation | ✓ | ✓ |
| OpenCode | Anomaly | ✓ | ✓ |
| Osaurus | Osaurus | ✓ | - |
| Perplexity Desktop | Perplexity | ✓ | - |
| Pi Coder | Earendil Works | ✓ | - |
| Poe Desktop | Quora | ✓ | - |
| QClaw | Tencent | ✓ | - |
| Qwen Code | Alibaba Cloud | ✓ | ✓ |
| Qwen Code Desktop | Alibaba Cloud | ✓ | ✓ |
| Qwen Studio | Alibaba Cloud | ✓ | - |
| Replit Agent | Replit | ✓ | - |
| Trae IDE | ByteDance | ✓ | ✓ |
| Unsloth Desktop | Unsloth AI | ✓ | - |
| VS Code AI Foundry Extension | Microsoft | ✓^1,2^ | - |
| VS Code Windows AI Studio Extension | Microsoft | ✓^1,2^ | ✓ |
| VSCode Claude Code Extension | Anthropic | ✓^1,2^ | ✓ |
| VSCode Cline Extension | Cline | ✓^1,2^ | ✓ |
| VSCode Codex Extension | OpenAI | ✓^1,2^ | ✓ |
| VSCode Gemini Code Assist Extension | Google | ✓^1,2^ | ✓ |
| VSCode GitHub Copilot Extension | GitHub | ✓^1,2^ | ✓ |
| VSCode Kimi Code Extension | Moonshot AI | ✓^1,2^ | ✓ |
| VSCode Roo Code Extension | Roo Code | ✓^1,2^ | ✓ |
| Warp | Warp | ✓ | ✓ |
| Windsurf | Cognition | ✓ | ✓ |
| ZCode | Z.ai | ✓ | - |
| ZeroClaw | Claw | ✓ | ✓ |

^1^ The marked VS Code extensions on **Windows and macOS** use the onboarded Defender for Endpoint client for **agent inventory discovery**. The client must be running and reporting. It periodically collects installed extension data; the extension doesn't need to run, and antivirus active mode isn't required for this inventory collection. **MCP server configuration discovery** still requires antivirus active mode and real-time protection. This footnote doesn't indicate runtime protection support or change the preview status shown in the tables.

^2^ Microsoft Entra Agent ID tagging isn't supported for VS Code extensions or agents running in WSL. Agent discovery is still supported as shown in the tables. For details, see [Integration with Microsoft Entra Agent ID](/en-us/defender-xdr/security-for-ai/defender-security-for-ai#integration-with-microsoft-entra-agent-id).

### Windows Subsystem for Linux (WSL) (preview)

Microsoft Defender for Endpoint supports discovery of the following local AI agents running in supported Windows Subsystem for Linux (WSL) environments. MCP server discovery isn't currently supported on WSL.

| Name | Discovers Agent | Discovers MCP |
| --- | --- | --- |
| Amp CLI | ✓^2^ | - |
| Antigravity CLI | ✓^2^ | - |
| Antigravity Desktop | ✓^2^ | - |
| Antigravity IDE | ✓^2^ | - |
| Buzz | ✓^2^ | - |
| ChatGPT Desktop | ✓^2^ | - |
| Claude Code | ✓^2^ | - |
| Claude Desktop | ✓^2^ | - |
| Cline CLI | ✓^2^ | - |
| CoCo CLI | ✓^2^ | - |
| Codex CLI | ✓^2^ | - |
| Cursor | ✓^2^ | - |
| DeepSeek Harness | ✓^2^ | - |
| Devin CLI | ✓^2^ | - |
| Devin Desktop | ✓^2^ | - |
| Gemini CLI | ✓^2^ | - |
| GitHub Copilot App | ✓^2^ | - |
| GitHub Copilot CLI | ✓^2^ | - |
| Goose CLI | ✓^2^ | - |
| Goose Desktop | ✓^2^ | - |
| Grok Bot | ✓^2^ | - |
| Grok Build | ✓^2^ | - |
| Hermes Agent | ✓^2^ | - |
| Junie CLI | ✓^2^ | - |
| Kilo CLI | ✓^2^ | - |
| Kimi Code CLI | ✓^2^ | - |
| Kiro CLI | ✓^2^ | - |
| Kiro IDE | ✓^2^ | - |
| LM Studio | ✓^2^ | - |
| Nanobot | ✓^2^ | - |
| Oh My Pi | ✓^2^ | - |
| Ollama Desktop | ✓^2^ | - |
| OpenClaw | ✓^2^ | - |
| OpenCode | ✓^2^ | - |
| Pi Coder | ✓^2^ | - |
| Qwen Code | ✓^2^ | - |
| Qwen Code Desktop | ✓^2^ | - |
| Trae IDE | ✓^2^ | - |
| VSCode GitHub Copilot Extension | ✓^2^ | - |
| Warp | ✓^2^ | - |
| Windsurf | ✓^2^ | - |
| ZCode | ✓^2^ | - |
| ZeroClaw | ✓^2^ | - |

^2^ Microsoft Entra Agent ID tagging isn't supported for VS Code extensions or agents running in WSL. Agent discovery is still supported as shown in the tables. For details, see [Integration with Microsoft Entra Agent ID](/en-us/defender-xdr/security-for-ai/defender-security-for-ai#integration-with-microsoft-entra-agent-id).

### macOS

A checkmark in **Preview** means discovery of that agent is in preview.

| `Name` | `Vendor` | Discovers agent | Discovers MCP | Preview |
| --- | --- | --- | --- | --- |
| Amp CLI | Amp | ✓ | - | - |
| Antigravity CLI | Google | ✓ | ✓ | - |
| Antigravity Desktop | Google | ✓ | ✓ | - |
| Antigravity IDE | Google | ✓ | ✓ | - |
| Buzz | Block | ✓ | - | - |
| ChatGPT Classic | OpenAI | ✓ | - | - |
| ChatGPT Desktop | OpenAI | ✓ | ✓ | - |
| Claude Code | Anthropic | ✓ | ✓ | - |
| Claude Desktop | Anthropic | ✓ | ✓ | - |
| Clawpilot | Microsoft | ✓ | - | - |
| Cline CLI | Cline | ✓ | - | - |
| CoCo CLI | Snowflake | ✓ | - | - |
| CoCo Desktop | Snowflake | ✓ | - | - |
| Codex CLI | OpenAI | ✓ | ✓ | - |
| Codex Desktop | OpenAI | ✓ | ✓ | - |
| Cursor | Anysphere | ✓ | ✓ | - |
| DeepSeek Harness | DeepSeek | ✓ | - | - |
| Devin CLI | Cognition | ✓ | ✓ | - |
| Devin Desktop | Cognition | ✓ | ✓ | - |
| Foundry Local | Microsoft | ✓ | - | - |
| Gemini CLI | Google | ✓ | ✓ | - |
| GitHub Copilot App | GitHub | ✓ | ✓ | - |
| GitHub Copilot CLI | GitHub | ✓ | ✓ | - |
| Goose CLI | Agentic AI Foundation | ✓ | - | - |
| Goose Desktop | Agentic AI Foundation | ✓ | - | - |
| Grok Bot | SpaceXAI | ✓ | - | - |
| Grok Build | SpaceXAI | ✓ | - | - |
| Hermes Agent | Nous Research | ✓ | ✓ | - |
| Junie CLI | JetBrains | ✓ | ✓ | - |
| Kilo CLI | Kilo Code | ✓ | - | - |
| Kimi Code CLI | Moonshot AI | ✓ | - | - |
| Kiro CLI | Amazon | ✓ | ✓ | - |
| Kiro IDE | Amazon | ✓ | ✓ | - |
| LM Studio | Element Labs | ✓ | ✓ | - |
| LM Studio Bionic | Element Labs | ✓ | - | - |
| Microsoft Scout | Microsoft | ✓ | ✓ | - |
| Nanobot | Claw | ✓ | - | - |
| Oh My Pi | Stencil | ✓ | - | - |
| Ollama Desktop | Ollama | ✓ | ✓ | - |
| OpenClaw | OpenClaw Foundation | ✓ | ✓ | - |
| OpenCode | Anomaly | ✓ | ✓ | - |
| Perplexity Desktop | Perplexity | ✓ | - | - |
| Pi Coder | Earendil Works | ✓ | ✓ | - |
| Poe Desktop | Quora | ✓ | - | - |
| QClaw | Tencent | ✓ | - | - |
| Qwen Code | Alibaba Cloud | ✓ | - | - |
| Qwen Studio | Alibaba Cloud | ✓ | - | - |
| Trae IDE | ByteDance | ✓ | - | - |
| VSCode Claude Code Extension | Anthropic | ✓^1,2^ | ✓ | ✓ |
| VSCode Cline Extension | Cline | ✓^1,2^ | ✓ | ✓ |
| VSCode Codex Extension | OpenAI | ✓^1,2^ | ✓ | ✓ |
| VSCode Gemini Code Assist Extension | Google | ✓^1,2^ | ✓ | ✓ |
| VSCode GitHub Copilot Extension | GitHub | ✓^1,2^ | ✓ | ✓ |
| VSCode Kimi Code Extension | Moonshot AI | ✓^1,2^ | - | ✓ |
| VSCode Roo Code Extension | Roo Code | ✓^1,2^ | ✓ | ✓ |
| Warp | Warp | ✓ | ✓ | - |
| Windsurf | Cognition | ✓ | ✓ | - |
| ZCode | Z.ai | ✓ | - | - |
| ZeroClaw | Claw | ✓ | - | - |

^1^ The marked VS Code extensions on **Windows and macOS** use the onboarded Defender for Endpoint client for **agent inventory discovery**. The client must be running and reporting. It periodically collects installed extension data; the extension doesn't need to run, and antivirus active mode isn't required for this inventory collection. **MCP server configuration discovery** still requires antivirus active mode and real-time protection. This footnote doesn't indicate runtime protection support or change the preview status shown in the tables.

^2^ Microsoft Entra Agent ID tagging isn't supported for VS Code extensions or agents running in WSL. Agent discovery is still supported as shown in the tables. For details, see [Integration with Microsoft Entra Agent ID](/en-us/defender-xdr/security-for-ai/defender-security-for-ai#integration-with-microsoft-entra-agent-id).

### Linux (preview)

Microsoft Defender for Endpoint supports discovery of the local AI agents listed in the following table on supported Linux devices.

MCP server configuration discovery is supported for a subset of these agents, as indicated in the Discovers MCP column.

Note

MCP server configuration discovery on Linux requires devices to be in the Insiders-Slow update channel. Discovery is limited to supported MCP server configuration paths within user home directories. Custom MCP configuration paths aren't currently supported.

| Name | Discovers Agent | Discovers MCP |
| --- | --- | --- |
| Amp CLI | ✓ | - |
| Antigravity CLI | ✓ | - |
| Antigravity Desktop | ✓ | - |
| Antigravity IDE | ✓ | - |
| Buzz | ✓ | - |
| ChatGPT Desktop | ✓ | - |
| Claude Code | ✓ | ✓ |
| Claude Desktop | ✓ | ✓ |
| Cline CLI | ✓ | - |
| CoCo CLI | ✓ | - |
| Codex CLI | ✓ | ✓ |
| Cursor | ✓ | ✓ |
| DeepSeek Harness | ✓ | - |
| Devin CLI | ✓ | ✓ |
| Devin Desktop | ✓ | ✓ |
| Gemini CLI | ✓ | ✓ |
| GitHub Copilot App | ✓ | ✓ |
| GitHub Copilot CLI | ✓ | ✓ |
| Goose CLI | ✓ | - |
| Goose Desktop | ✓ | - |
| Grok Bot | ✓ | - |
| Grok Build | ✓ | - |
| Hermes Agent | ✓ | - |
| Junie CLI | ✓ | - |
| Kilo CLI | ✓ | - |
| Kimi Code CLI | ✓ | - |
| Kiro CLI | ✓ | - |
| Kiro IDE | ✓ | - |
| LM Studio | ✓ | - |
| Nanobot | ✓ | - |
| Oh My Pi | ✓ | ✓ |
| Ollama Desktop | ✓ | - |
| OpenClaw | ✓ | ✓ |
| OpenCode | ✓ | ✓ |
| Pi Coder | ✓ | ✓ |
| Qwen Code | ✓ | - |
| Qwen Code Desktop | ✓ | - |
| Trae IDE | ✓ | - |
| VSCode GitHub Copilot Extension | ✓ | ✓ |
| Warp | ✓ | - |
| Windsurf | ✓ | ✓ |
| ZCode | ✓ | - |
| ZeroClaw | ✓ | - |

## AI agent runtime protection support

Support is organized by the method Defender uses to inspect agent activity.

Runtime protection support doesn't indicate that protection is enabled on a device. To configure audit or block mode, see [Set up AI agent runtime protection with Microsoft Defender for Endpoint](configure-ai-agent-runtime-protection).

A dash indicates that a mode or minimum version doesn't apply or isn't specified.

### Windows (preview)

The following tables list agent and inspection method combinations on Windows.

#### Agent-native event inspection

Agent-native event inspection uses vendor-supported event interfaces. The hooks documentation links describe the applicable vendor interface.

| AI agent or application | Mode | Minimum versions | Hooks documentation |
| --- | --- | --- | --- |
| Claude Code | - | - | [Claude Code hooks](https://code.claude.com/docs/en/hooks) |
| GitHub Copilot CLI | - | - | [GitHub Copilot CLI hooks](https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/use-hooks) |
| GitHub Copilot app | - | - | [GitHub Copilot hooks reference](https://docs.github.com/copilot/reference/hooks-reference) |
| Claude Desktop | Code | - | [Claude Code hooks](https://code.claude.com/docs/en/hooks) |
| VS Code GitHub Copilot extension | - | - | [GitHub Copilot hooks reference](https://docs.github.com/copilot/reference/hooks-reference) |
| VS Code Claude Code extension | - | - | [Claude Code hooks](https://code.claude.com/docs/en/hooks) |

#### Network inspection

Network inspection covers agents that communicate with LLMs through well-known inference services. It doesn't cover agents that use certificate pinning or HTTP/3.

| AI agent or application | Mode | Minimum versions |
| --- | --- | --- |
| OpenClaw | - | - |
| Ollama Desktop | - | - |
| ChatGPT Classic | - | - |
| ChatGPT Desktop | Chat | ChatGPT Desktop 26.810.52044 (minimum tested) |