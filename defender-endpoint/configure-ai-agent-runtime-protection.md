---
title: Set up AI agent runtime protection with Microsoft Defender for Endpoint (Preview) - Microsoft Defender for Endpoint | Microsoft Learn
description: Learn how to configure Microsoft Defender for Endpoint AI agent runtime protection to detect, audit, and block prompt injection on Windows devices.
canonicalUrl: https://learn.microsoft.com/en-us/defender-endpoint/configure-ai-agent-runtime-protection
platformId: e109d355-caac-bd16-3663-619ad9e9dd83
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
ms.topic: how-to
ms.date: 2026-12-11T00:00:00Z
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1015
document_id: df1c9385-412d-7f1c-0080-21466c20b26c
document_version_independent_id: df1c9385-412d-7f1c-0080-21466c20b26c
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-endpoint/configure-ai-agent-runtime-protection.md
site_name: Docs
depot_name: Learn.defender-endpoint
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: configure-ai-agent-runtime-protection
moniker_range_name: ''
source_path: defender-endpoint/configure-ai-agent-runtime-protection.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-endpoint/configure-ai-agent-runtime-protection.md
---

# Set up AI agent runtime protection with Microsoft Defender for Endpoint (Preview) - Microsoft Defender for Endpoint

Important

Some information in this article relates to a prereleased product which may be substantially modified before it's commercially released. Microsoft makes no warranties, expressed or implied, with respect to the information provided here.

Local AI agents run with the user's privileges on the endpoints they operate on, where they can read files, invoke tools, and run commands. Malicious instructions hidden in the content an agent reads can hijack the agent through prompt injection. AI agent runtime protection helps you detect prompt injection at the device level and block or audit the agent's action before it acts on those instructions.

This article explains how to enable runtime protection in Microsoft Defender for Endpoint, deploy it throughout your organization, and investigate detections.

For an overview of how runtime protection works, see [AI agent runtime protection with Microsoft Defender for Endpoint](ai-agent-runtime-protection-overview).

> 
> Microsoft Intune is the recommended tool for configuring and distributing Defender for Endpoint features to devices. However, Intune is a separate product that isn't part of Defender for Endpoint, and it isn't included in all subscriptions. To use Intune, you need a subscription that includes it, or you can buy it separately as a standalone subscription or add-on. If you don't have Intune, you can use any of the other methods in this article. For more information, see [Microsoft Intune licensing](/en-us/intune/intune-service/fundamentals/licenses).

## Prerequisites

Before you configure runtime protection, make sure you meet the following requirements:

| Requirement | Details |
| --- | --- |
| Operating system | Windows 11 with [KB5132061](https://support.microsoft.com/en-us/servicing/os/windows-11/2026/11/kb5132061-windows-11-24h2-25h2-26h2-security-update) or a later cumulative update: version 26H2, build `26300.9974` or later; version 25H2, build `26200.9974` or later; or version 24H2 (Enterprise and Education), build `26100.9974` or later. |
| Defender version | Microsoft Defender Antivirus platform version `4.18.26090.9` (2609) or later. |
| Device onboarding | Your devices are [onboarded to Microsoft Defender for Endpoint](onboard-configure). |
| Antivirus mode | Microsoft Defender Antivirus is running in active mode on your devices, with real-time protection enabled. |
| Supported agents | Your devices have one or more [supported local AI agents](ai-agent-runtime-protection-overview#supported-agents) installed for the runtime protection approach you plan to enable. |
| Licensing | Your organization meets the licensing requirements. |

Keep Defender and its security intelligence up to date. On Windows, install current monthly platform and engine updates.

### Licensing

Runtime protection requires a Microsoft Defender for Endpoint Plan 2, Microsoft 365 E5, Microsoft Agent 365, or Microsoft 365 E7 license.

### Permissions

Make sure your account has the permissions for the tasks you plan to perform:

- **Deploy with Microsoft Intune:** Your account has an Intune role with permission to create, update, and assign device configurations, such as [Policy and Profile Manager](/en-us/intune/fundamentals/role-based-access-control/ref-built-in-roles#policy-and-profile-manager).
- **Deploy with the Microsoft Defender portal:** Your account has permission to manage endpoint security policies. For more information, see [Prerequisites for managing endpoint security policies](endpoint-security-policies-configure#prerequisites).
- **Review alerts:** Your account has a supported Microsoft Entra role, such as Security Reader, Security Operator, or Security Administrator, or a Microsoft Defender custom role with permission to read security data. For more information, see [Required permissions to investigate alerts](/en-us/defender-xdr/investigate-alerts#required-permissions-to-investigate-alerts).

## Recommended deployment approach

Microsoft recommends the following phased rollout:

1. **Test**: Enable runtime protection in audit mode on a small set of devices where supported agents are actively used.
2. **Review**: Monitor alerts in the Microsoft Defender portal for one to two weeks. [Classify inaccurate alerts as false positives](/en-us/defender-xdr/investigate-alerts#manage-alert-status-and-classification). If a detection involves a file incorrectly identified as malicious, [submit the file to Microsoft for analysis](defender-endpoint-false-positives-negatives#part-4-submit-a-file-for-analysis).
3. **Deploy**: Deploy throughout your organization in audit mode to more device groups by using Microsoft Intune or the Microsoft Defender portal.
4. **Enforce**: After validating that alerts are accurate and actionable, switch to block mode on device groups where you want active enforcement.

## Enable runtime protection

To enable runtime protection on a single device:

1. Open an elevated PowerShell session (a PowerShell window you opened by selecting **Run as administrator**).
2. Run this read-only script to verify the Windows and Defender Antivirus prerequisites and check that security intelligence version (`AntivirusSignatureVersion`) is `1.451.224.0` or later:

    ```powershell
    $os = Get-CimInstance -ClassName Win32_OperatingSystem -ErrorAction Stop
    $windows = Get-ItemProperty -LiteralPath 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' -ErrorAction Stop
    $build = [int]$windows.CurrentBuildNumber
    $revision = [int]$windows.UBR
    
    if ($os.ProductType -ne 1 -or $build -notin @(26100, 26200, 26300) -or $revision -lt 9974) {
        throw 'Windows 11 version 24H2, 25H2, or 26H2 with KB5132061 or a later cumulative update is required.'
    }
    
    if ($build -eq 26100 -and $windows.EditionID -notmatch '^(Enterprise|Education)') {
        throw 'Windows 11 version 24H2 requires the Enterprise or Education edition.'
    }
    
    $defender = Get-MpComputerStatus -ErrorAction Stop
    
    if ([version]$defender.AMProductVersion -lt [version]'4.18.26090.9') {
        throw 'Update the Microsoft Defender Antivirus platform to version 4.18.26090.9 or later before continuing.'
    }
    
    if ([version]$defender.AntivirusSignatureVersion -lt [version]'1.451.224.0') {
        throw 'Update Microsoft Defender Antivirus security intelligence to version 1.451.224.0 or later before continuing.'
    }
    
    [pscustomobject]@{
        WindowsVersion = $windows.DisplayVersion
        Edition = $windows.EditionID
        OSBuild = "$build.$revision"
        AMProductVersion = $defender.AMProductVersion
        AntivirusSignatureVersion = $defender.AntivirusSignatureVersion
    }
    ```

    If a check reports an error, resolve the reported prerequisite before you continue. The Windows check uses the OS build rather than checking for the specific KB, so later cumulative updates on the listed Windows releases also qualify.
3. Choose which runtime protection method to enable.

    You can enable agent-native event inspection, network inspection, or both. Both methods support the same modes: `Disabled`, `Audit`, and `Block`.

    - Use `AiAgentProtection` to protect agents that expose vendor-supported agent event interfaces.
    - Use `AiAgentNetworkInspection` to extend protection to agents that don't expose vendor-supported agent event interfaces.
4. Enable the method or methods you need:

    - To enable agent-native event inspection, replace `<mode>` with `Audit` or `Block`, and then run the following command:

        ```powershell
        Set-MpPreference -AiAgentProtection <mode>
        ```
    - To enable network inspection, replace `<mode>` with `Audit` or `Block`, and then run the following command:

        ```powershell
        Set-MpPreference -AiAgentNetworkInspection <mode>
        ```

    To turn off either runtime protection method, set its mode to `Disabled`.

    For details about each mode, see [What happens when you enable runtime protection](ai-agent-runtime-protection-overview#what-happens-when-you-enable-runtime-protection). For more information about the runtime protection methods, see [Network inspection](ai-agent-runtime-protection-overview#network-inspection) and [Agent-native event inspection](ai-agent-runtime-protection-overview#agent-native-event-inspection).
5. Verify the current settings:

    ```powershell
    Get-MpPreference | Select-Object AiAgentProtection, AiAgentNetworkInspection
    ```

    For both settings, the numerical values are `0` (`Disabled`), `1` (`Block`), and `2` (`Audit`).
6. Close the PowerShell window and any terminal windows used to run agents. Then open a new terminal window before starting the agent.

Tip

After you enable runtime protection on a test device, run the [AI agent runtime protection demonstration](defender-endpoint-demonstration-ai-agent-runtime-protection) to confirm that Defender detects a benign prompt injection test string.

## Configure prompt evidence collection

`PromptEvidenceCollection` enables or disables the collection of prompt evidence when AI agent runtime protection is configured. For feature defaults and privacy guidance, see [Prompt evidence collection](ai-agent-runtime-protection-overview#prompt-evidence-collection).

Prompt evidence collection requires the October 2026 Microsoft Defender Antivirus platform and engine updates or later: platform version family `4.18.26100.x` and engine version family `1.1.26100.x`. Keep both components up to date. To check the installed versions, run:

```powershell
Get-MpComputerStatus | Select-Object AMProductVersion, AMEngineVersion
```

In an elevated PowerShell session, use the following commands:

- To enable prompt evidence collection:

    ```powershell
    Set-MpPreference -PromptEvidenceCollection $true
    ```
- To disable prompt evidence collection:

    ```powershell
    Set-MpPreference -PromptEvidenceCollection $false
    ```
- To remove the locally configured preference:

    ```powershell
    Remove-MpPreference -PromptEvidenceCollection
    ```

Removing the local preference doesn't remove a setting configured by managed policy. A policy configured through Intune or another management channel takes precedence over a local PowerShell preference.

To review all three device settings, run:

```powershell
Get-MpPreference | Select-Object AiAgentProtection, AiAgentNetworkInspection, PromptEvidenceCollection
```

For parameter details, see [Set-MpPreference](/en-us/powershell/module/defender/set-mppreference), [Get-MpPreference](/en-us/powershell/module/defender/get-mppreference), and [Remove-MpPreference](/en-us/powershell/module/defender/remove-mppreference).

## Deploy settings throughout your organization with Microsoft Intune

Use a Microsoft Intune endpoint security Antivirus policy to deploy agent-native event inspection, network inspection, and prompt evidence collection to enrolled Windows devices. For detailed instructions, see [Create endpoint security policies](/en-us/intune/intune-service/protect/endpoint-security-policy#create-endpoint-security-policies) or [Modify existing policies](/en-us/intune/device-configuration/endpoint-security/manage-policies#modify-existing-policies) (links open new tabs in the Intune documentation).

When you create the policy, use these specific settings:

- **Policy type**: Go to **Manage** &gt; **Antivirus** on the **Endpoint security | Overview** page at [https://intune.microsoft.com/#view/Microsoft_Intune_Workflows/SecurityManagementMenu/~/overview](https://intune.microsoft.com/#view/Microsoft_Intune_Workflows/SecurityManagementMenu/%7E/overview), and then select ![](media/defender-portal-icon-create.png)**Create policy**.
- **Platform**: Select **Windows**.
- **Profile**: Select **Microsoft Defender AI agent runtime protection**.

On the **Configuration settings** page, configure the settings you need:

| Setting | Purpose | Configuration |
| --- | --- | --- |
| **Ai Agent Protection** (`AiAgentProtection`) | Inspect agent activity through supported agent-native event interfaces. | Choose the audit or block mode you need. The default is disabled. |
| **Ai Agent Network Inspection** (`AiAgentNetworkInspection`) | Inspect supported agent-to-LLM network traffic. | Choose audit or block mode independently of agent-native event inspection. The default is disabled. |
| **Prompt Evidence Collection** (`PromptEvidenceCollection`) | Collect prompt evidence when AI agent runtime protection is configured. | Enable or disable collection. |

Important

When prompt evidence collection is enabled, prompt data and tool calls, including their arguments, are sent to the cloud in their original form, without redaction. During preview, the help text in the Intune template is being finalized. For current details about **Prompt Evidence Collection**, see [Prompt evidence collection](ai-agent-runtime-protection-overview#prompt-evidence-collection).

For each inspection method, **Audit** detects and reports prompt injection while allowing the action to continue, and **Block** blocks detected threats at supported inspection points. Leave a method disabled if you don't need it. You can enable either inspection method or both.

Microsoft recommends that you initially assign the policy in audit mode to a limited device group. Review detections, and then change the inspection settings to block mode when you're ready to enforce protection. Choose whether to enable prompt evidence collection separately. Complete the policy wizard, assign the policy to the device groups you want to protect, and then create the policy.

After the policy applies, verify the settings on an enrolled device:

1. In the Microsoft Defender portal, open the device page.
2. On the **Configuration management** tab, select **Effective settings**.
3. Find the agent protection, network inspection, and prompt evidence collection settings you configured, and confirm their effective values and configuration sources. For more information, see [Effective settings on the device entity page](/en-us/defender-xdr/entity-page-device#effective-settings).

Close any terminal windows used to run agents, and then open a new terminal window before starting the agent. Run the [AI agent runtime protection demonstration](defender-endpoint-demonstration-ai-agent-runtime-protection) to confirm that Defender detects a benign prompt injection test string.

## Deploy settings throughout your organization with the Microsoft Defender portal

If your organization [manages endpoint security policies in the Microsoft Defender portal](endpoint-security-policies-configure), use the **Microsoft Defender AI agent runtime protection** template to deploy agent-native event inspection, network inspection, and prompt evidence collection. The policy can apply to Intune-enrolled devices and devices managed through Defender for Endpoint security settings management.

For detailed instructions, see [Create an endpoint security policy](endpoint-security-policies-configure#create-an-endpoint-security-policy) or [Edit an endpoint security policy](endpoint-security-policies-configure#edit-an-endpoint-security-policy) (links open new tabs).

When you create the policy, use these specific settings:

- **Policy type**: On the **Windows policies** tab of the **Endpoint security policies** page in the Microsoft Defender portal at https://security.microsoft.com/policy-inventory?osPlatform=Windows, select ![](media/defender-portal-icon-create.png)**Create new policy**.
- **Select platform**: Select **Windows**.
- **Select template**: Select **Microsoft Defender AI agent runtime protection**.

On the **Configuration settings** page, configure the settings you need:

- **Ai Agent Protection** (`AiAgentProtection`) for agent-native event inspection.
- **Ai Agent Network Inspection** (`AiAgentNetworkInspection`) for supported agent-to-LLM network traffic.
- **Prompt Evidence Collection** (`PromptEvidenceCollection`) to enable or disable collection of prompt evidence when AI agent runtime protection is configured.

Configure each inspection method independently. **Audit** detects and reports prompt injection while allowing the action to continue, and **Block** blocks detected threats at supported inspection points. Leave a method disabled if you don't need it.

Microsoft recommends that you initially assign the policy in audit mode to a limited device group. Review detections, and then change the inspection settings to block mode when you're ready to enforce protection. Choose whether to enable prompt evidence collection separately. Complete the policy wizard, assign the policy to the device groups you want to protect, and then create the policy.

Important

For devices managed through Defender for Endpoint security settings management that aren't enrolled in Intune, assign the policy to Microsoft Entra device groups. User targeting isn't supported for these devices.

After the policy applies, verify the settings on a device:

1. In the Microsoft Defender portal, open the device page.
2. On the **Configuration management** tab, select **Effective settings**.
3. Find the agent protection, network inspection, and prompt evidence collection settings you configured, and confirm their effective values and configuration sources. For more information, see [Effective settings on the device entity page](/en-us/defender-xdr/entity-page-device#effective-settings).

Close any terminal windows used to run agents, and then open a new terminal window before starting the agent. Run the [AI agent runtime protection demonstration](defender-endpoint-demonstration-ai-agent-runtime-protection) to confirm that Defender detects a benign prompt injection test string.

## Review and investigate detections

Important

During preview, a prompt injection alert might incorrectly report a block when runtime protection is configured in Audit mode. In Block mode, Claude Code might continue processing a tool response despite a reported post-tool-response block. See [Known issues (Preview)](ai-agent-runtime-protection-overview#known-issues-preview) for details.

After you enable runtime protection, review alerts to validate detection accuracy and tune your configuration before broadening enforcement. This step is critical during the audit phase because it helps you understand what agents are encountering and whether detections represent real threats.

When runtime protection detects prompt injection, Defender raises a **Suspicious AI prompt injection** alert and takes action based on the configured mode. The alert appears on the device timeline, and related alerts are correlated into incidents for security operations center (SOC) investigation. In block mode, the alert severity is **Critical**, **High**, **Medium**, or **Low** based on assessed risk. In audit mode, the alert is **Informational**, so your team can review what would have been blocked without triaging it as an active threat.

[![Screenshot of a Suspicious AI prompt injection alert in Microsoft Defender, including the process tree and related detection details.](media/configure-ai-agent-runtime-protection/runtime-protection-suspicious-prompt-injection-alert.png)](media/configure-ai-agent-runtime-protection/runtime-protection-suspicious-prompt-injection-alert.png#lightbox)

For more information about mode behavior, see [What happens when you enable runtime protection](ai-agent-runtime-protection-overview#what-happens-when-you-enable-runtime-protection).

### End-user experience

When Defender blocks an agent action, it follows the notification rules configured for the device. Users can receive the following notifications:

1. **In the agent terminal**: The agent displays a block message showing what was blocked, why, and confirmation that the action didn't execute.
2. **Windows toast notification**: If Windows Security notifications are enabled, a system notification appears regardless of whether the agent terminal is in focus.

The following screenshot shows an example of a blocked prompt injection in the agent terminal and the corresponding Windows toast notification:

[![Screenshot of a Defender block message in the agent terminal and a Windows toast notification for a blocked prompt injection attack.](media/configure-ai-agent-runtime-protection/ai-runtime-agent-block-and-toast.png)](media/configure-ai-agent-runtime-protection/ai-runtime-agent-block-and-toast.png#lightbox)

Users can also review detections under **Windows Security** &gt; **Virus & threat protection** &gt; **Current threats** and the **Protection history**, where they can see the threat name, severity, affected agent, and remediation status.

### Security operations experience

For security operations teams, runtime protection events appear in the Microsoft Defender portal. Select an alert to view the detection type, severity, affected agent, process tree details, and recommended actions.

Your security team uses the same investigation workflows as other endpoint detections: timeline review, alert and entity correlation, and response actions.

For more information, see [Investigate alerts in Microsoft Defender](/en-us/defender-xdr/investigate-alerts) and [Investigate incidents in Microsoft Defender](/en-us/defender-xdr/investigate-incidents).