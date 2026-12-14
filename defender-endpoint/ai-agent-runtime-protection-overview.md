---
title: AI Agent Runtime Protection with Microsoft Defender for Endpoint (Preview) - Microsoft Defender for Endpoint | Microsoft Learn
description: Learn how Microsoft Defender for Endpoint provides runtime protection for local AI agents by detecting and blocking prompt injection attacks.
canonicalUrl: https://learn.microsoft.com/en-us/defender-endpoint/ai-agent-runtime-protection-overview
platformId: 37e11f67-a65b-b20b-dfef-2569e4ee0cbd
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
ms.topic: overview
ms.custom: msecd-doc-authoring-1030
ms.date: 2026-12-10T00:00:00Z
ai-usage: ai-assisted
document_id: 2840101c-b02b-c6b4-ccda-603c72dcf7d6
document_version_independent_id: 2840101c-b02b-c6b4-ccda-603c72dcf7d6
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-endpoint/ai-agent-runtime-protection-overview.md
site_name: Docs
depot_name: Learn.defender-endpoint
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: ai-agent-runtime-protection-overview
moniker_range_name: ''
source_path: defender-endpoint/ai-agent-runtime-protection-overview.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-endpoint/ai-agent-runtime-protection-overview.md
---

# AI Agent Runtime Protection with Microsoft Defender for Endpoint (Preview) - Microsoft Defender for Endpoint

Important

Some information in this article relates to a prereleased product which may be substantially modified before it's commercially released. Microsoft makes no warranties, expressed or implied, with respect to the information provided here.

Local AI agents, including coding assistants, CLI tools, desktop AI apps, and autonomous agent platforms, run with user privileges on endpoints. These agents act on text from prompts, files, web content, and tool output. They can't reliably separate trusted content from hidden instructions. A single injected instruction can misuse agent access to exfiltrate data, modify code, or run harmful commands.

Microsoft Defender provides AI agent runtime protection by inspecting critical points in the agent loop where content enters or leaves the agent's reasoning. This helps detect malicious prompts and the harmful agent actions they can cause, audit them, and block actions before they run when the inspection method allows it. Defender uses two inspection approaches: agent-native event inspection for agents that expose vendor-supported event interfaces, and network inspection for covered network paths. To learn more about how runtime protection audits and blocks attacks, see What runtime protection detects and How it works.

[![Screenshot showing the blocking notification displayed to the user when Defender detects and blocks a prompt injection attack on a local AI agent.](media/configure-ai-agent-runtime-protection/ai-runtime-agent-block-and-toast.png)](media/configure-ai-agent-runtime-protection/ai-runtime-agent-block-and-toast.png#lightbox)

Learn what runtime protection stops, how it works, and how to investigate detections.

Tip

Runtime protection complements Microsoft Defender's **discovery capabilities**, which inventory local AI agents and their MCP server configurations on your devices. For more information, see [Local AI agent discovery with Microsoft Defender for Endpoint](local-agent-discovery-overview).

Tip

To safely validate runtime protection on a test device, run the [AI agent runtime protection demonstration](defender-endpoint-demonstration-ai-agent-runtime-protection).

## What runtime protection detects

Runtime protection helps protect against attacks involving malicious prompts and the resulting compromise of agent behavior. Defender inspects critical points in the agent loop where content enters or leaves the agent's reasoning and catches attacks regardless of where the content originated, whether a file, a web page, a repository, or a tool's output.

For example, a coding agent fetches a project's documentation to answer a question, and the page contains hidden text that instructs the agent to read the local *.env* file and post its contents to an external URL. The agent treats the instruction as part of the page and is about to comply, but Defender detects the prompt injection in the tool response and blocks the action before any data leaves the device.

## How it works

Runtime protection uses two approaches to inspect agent activity: *Agent-native event inspection* and *Network inspection*.

### Agent-native event inspection

Agent-native event inspection uses vendor-supported event interfaces exposed by the agent. Agents such as Claude Code, Codex CLI, and GitHub Copilot CLI expose these interfaces, and Defender uses them to inspect agent activity and apply audit or block decisions at critical points in the agent workflow.

Defender scans the available agent activity for malicious prompts and high-risk actions. Depending on the event interfaces that the agent supports, Defender can stop malicious content from continuing through the agent loop or prevent a harmful tool action from running.

Each scan is a fast, inline check rather than continuous monitoring of the agent process, so the added latency is minimal.

### Network inspection

Network inspection extends runtime protection to agents that don't expose agent-native event interfaces. Instead of relying on structured agent events, Defender inspects the agent-to-Large Language Model (LLM) network flows covered by the support matrix to detect prompt injection in transit.

Use network inspection when you want to protect agents that communicate with LLM services over the network but don't expose a vendor-supported event interface. This approach helps close the coverage gap for agents that would otherwise have no runtime protection before or during interaction with the model.

Note

Network inspection doesn't support agents that use certificate pinning or HTTP/3.

## What happens when you enable runtime protection

Once enabled on a device, Defender inspects agent activity at the available inspection points, without changing how users run the agent. What happens following a detection depends on the configured mode:

- **Block:** Defender blocks the threat and follows the notification rules configured for the device. Defender notifies the user both in the agent UI and through a Windows toast notification. The detection is recorded in Defender protection history on the device, and a security alert is sent to Defender, correlated into incidents for the SOC to investigate.
- **Audit:** Defender allows the action to continue and records the detection. A security alert is still raised in Defender for investigation.
- **Disabled:** Runtime protection is off. Defender doesn't inspect agent activity, and agents run without prompt injection detection or blocking.

Microsoft recommends starting in audit mode to observe detections and validate accuracy before switching to block mode for active enforcement. The runtime protection setting is protected by tamper protection, which prevents unauthorized changes, and works alongside your existing Defender controls.

For local PowerShell and organization-wide Microsoft Intune configuration options, see [Set up AI agent runtime protection with Microsoft Defender for Endpoint](configure-ai-agent-runtime-protection).

### Prompt evidence collection

Prompt evidence collection is a device setting for AI agent runtime protection.

When prompt evidence collection is enabled, Defender sends prompt data and tool calls, including their arguments, to the cloud to help detect threats and investigate suspicious agent activity. This content is sent in its original form, without redaction. Captured content can also appear in security alerts. Disabling collection stops this content from being sent to the cloud, which limits detections that rely on analyzing it.

Note

An upcoming Microsoft Defender Antivirus platform release will enable prompt evidence collection by default. Devices that haven't received the update that changes this default still have collection disabled by default. Explicitly configured settings take precedence over this default. This change doesn't enable runtime protection or change its audit or block mode.

Important

Review your organization's privacy and data-handling requirements before you enable collection. Evidence included in security alerts is retained according to the [Microsoft Defender XDR data retention policy](/en-us/defender-xdr/data-privacy).

Disabling device-level collection doesn't disable runtime protection.

Configure device collection through PowerShell or the policy template. For prerequisites, commands, and deployment steps, see [Configure prompt evidence collection](configure-ai-agent-runtime-protection#configure-prompt-evidence-collection).

## Known issues (Preview)

Important

During preview, prompt injection alerts in the Microsoft Defender portal might incorrectly report **Suspicious AI prompt injection blocked** when AI agent runtime protection is configured in **Audit** mode. This is an alert-reporting issue. In Audit mode, runtime protection allows the action to continue and records the detection; the alert title doesn't mean that runtime protection blocked the action.

Verify the runtime protection mode on the affected device as described in [Set up AI agent runtime protection](configure-ai-agent-runtime-protection#enable-runtime-protection). Don't rely on the alert title alone to determine whether an action was blocked. Continue investigating the detection to assess whether the activity is malicious.

Important

During preview, Claude Code might continue processing a tool response even when AI agent runtime protection is configured in **Block** mode and Defender reports a post-tool-response block. This is a blocking limitation, not just an alert-reporting issue. On affected devices, the block alert doesn't mean that runtime protection prevented the agent from processing the detected content.

Don't rely on the alert title alone to determine whether a tool response was blocked. Continue investigating the detection to assess whether the activity is malicious. Post-tool-response inspection occurs after the tool runs and can't undo actions the tool has already completed.

### Claude Enterprise server-managed settings can prevent Defender hooks from loading

If your organization uses Claude Enterprise server-managed settings, Claude Code can ignore the device-installed hooks that Defender uses for agent-native event inspection. By default, Claude Code uses the highest-priority managed settings source instead of merging managed sources. As a result, enabling runtime protection on the device alone doesn't ensure that the Defender hooks load.

To allow the Defender hooks to load, have your Claude Enterprise administrator add `"managedSourcesBehavior": "merge"` to the existing Claude server-managed settings. Preserve your organization's other settings. The following JSON shows the property to add, not a replacement for your existing policy:

```json
{
  "managedSourcesBehavior": "merge"
}
```

Merging managed sources requires Claude Code version 2.1.242 or later. This configuration applies to Claude Code CLI and the **Code** tab in the Claude desktop app. For configuration and precedence details, see Anthropic's [How Claude Code combines managed sources](https://code.claude.com/docs/en/managed-settings#how-claude-code-combines-managed-sources).

Important

Merging affects other managed settings, not just Defender hooks. Review the lower-priority managed settings that your organization deploys and assess the effect on your security policies before enabling merging.

After the updated settings take effect, run the [AI agent runtime protection demonstration](defender-endpoint-demonstration-ai-agent-runtime-protection) on a test device to verify detection.

## Investigation

When runtime protection detects prompt injection, Defender raises a **Suspicious AI prompt injection** alert and correlates related activity into incidents for investigation.

[![Screenshot showing a Suspicious AI prompt injection alert in Microsoft Defender, including the process tree and related detection details.](media/configure-ai-agent-runtime-protection/runtime-protection-suspicious-prompt-injection-alert.png)](media/configure-ai-agent-runtime-protection/runtime-protection-suspicious-prompt-injection-alert.png#lightbox)

For the full investigation workflow, including user and SOC experiences, see [Review and investigate detections](configure-ai-agent-runtime-protection#review-and-investigate-detections).

## Supported agents

For coverage by agent, mode, inspection method, minimum version, and vendor hooks documentation, see [Microsoft Defender for Endpoint AI agent support matrix](ai-agent-support-matrix).

## Broader AI security capabilities

Defender's runtime protection capabilities are part of a comprehensive AI security approach. Defender provides other capabilities in your organization's AI ecosystem:

- **Discover local AI agents**: Detect local AI agents and their configured MCP servers on your devices after Defender observes agent activity. For more information, see [Local AI agent discovery with Microsoft Defender for Endpoint](local-agent-discovery-overview).
- **Discover cloud and platform agents**: Find agents built with Microsoft Copilot Studio, Microsoft Foundry, Amazon Web Services (AWS) Bedrock, and Google Cloud Platform (GCP) Vertex AI.
- **Assess security posture**: Evaluate agent configurations, identify risks, get prioritized recommendations, and surface attack paths.
- **Detect and investigate threats**: Correlate alerts and investigate suspicious agent behavior in your security infrastructure.

For details on these capabilities and how to apply them, see [Protect AI assets from emerging threats and vulnerabilities using Microsoft Defender](/en-us/defender-xdr/security-for-ai/defender-security-for-ai).