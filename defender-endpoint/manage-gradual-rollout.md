---
title: Manage the gradual rollout process for Microsoft Defender updates - Microsoft Defender for Endpoint | Microsoft Learn
description: Learn how Microsoft Defender engine and platform updates roll out gradually through deployment rings, and how administrators can control update channels for their devices.
canonicalUrl: https://learn.microsoft.com/en-us/defender-endpoint/manage-gradual-rollout
platformId: fdb32ba4-3802-f074-b760-ed3f2d0383d5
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
ms.reviewer: yongrhee
ms.localizationpriority: medium
ms.collection:
- m365-security
- tier2
ms.topic: how-to
ms.subservice: ngp
ms.date: 2026-10-23T00:00:00Z
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1016
document_id: d6193c28-ff74-44a8-9cce-a983333db09b
document_version_independent_id: d6193c28-ff74-44a8-9cce-a983333db09b
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-endpoint/manage-gradual-rollout.md
site_name: Docs
depot_name: Learn.defender-endpoint
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: manage-gradual-rollout
moniker_range_name: ''
source_path: defender-endpoint/manage-gradual-rollout.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-endpoint/manage-gradual-rollout.md
---

# Manage the gradual rollout process for Microsoft Defender updates - Microsoft Defender for Endpoint

It's important to ensure that client components are up to date to deliver critical protection capabilities and prevent attacks.

Capabilities are provided through several components:

- [Endpoint Detection & Response](overview-endpoint-detection-response)
- [Next-generation protection](microsoft-defender-antivirus-windows) with [cloud-delivered protection](cloud-protection-microsoft-defender-antivirus)
- [Attack Surface Reduction](attack-surface-reduction-overview)

Updates are released monthly using a gradual release process. The gradual release process helps enable early failure detection to identify issues as they occur and address them quickly before a larger rollout.

If an update causes issues, you can use `MpCmdRun.exe` to roll back Microsoft Defender Antivirus platform updates on Windows to the previous version or to the version included with Windows (the inbox version). In platform version 4.18.26030.3011 or later, you can also roll back endpoint detection and response (EDR) updates to the inbox version or to the previously installed (N-1) version, if a backup is available. For requirements and command options, see [Use the command line to manage Microsoft Defender Antivirus](command-line-arguments-microsoft-defender-antivirus).

Note

For more information on how to control daily security intelligence updates, see [Schedule Microsoft Defender Antivirus protection updates](manage-protection-update-schedule-microsoft-defender-antivirus). Updates ensure that next-generation protection can defend against new threats, even if cloud-delivered protection is not available to the endpoint.

Important

Safe deployment process (SDP) channels are in preview. SDP channels will replace the update channels for monthly platform and engine updates described in this article for Windows, and for Linux platform updates, which include EDR updates. For more information, see SDP deployment channels (preview).

## Prerequisites

Make sure your environment meets the following requirements before configuring the gradual rollout process for Microsoft Defender updates.

### Supported operating systems

The following operating systems are supported:

- Windows

## Microsoft gradual rollout model

The following gradual rollout model is followed for monthly Defender updates:

1. The first release goes out to Beta channel subscribers.
2. After validation, feedback, and fixes, we start the gradual rollout process in a throttled way and to Preview channel subscribers first.
3. We then proceed to release the update to the rest of the global population, scaling out from 10-100%.

Our engineers continuously monitor impact and escalate any issues to create a fix as needed.

## How to customize your internal deployment process

If your machines are receiving Defender updates from Windows Update, the gradual rollout process can result in some of your devices receiving Defender updates sooner than others. You can define a strategy for routing automatic updates to specific device groups by using update channel configuration.

Note

When planning for your own gradual release, please make sure to always have a selection of devices subscribed to the preview and staged channels. This will provide your organization as well as Microsoft the opportunity to prevent or find and fix issues specific to your environment.

For machines receiving updates through, for example, Windows Server Update Services (WSUS) or Microsoft Configuration Manager, more options are available to all Windows updates, including options for Microsoft Defender for Endpoint.

- Learn more about how to use solutions such as WSUS and ConfigMgr to manage the distribution and application of updates at [Manage Microsoft Defender Antivirus updates and apply baselines - Windows security](microsoft-defender-antivirus-updates#product-updates).

## Update channels for monthly updates

You can assign a machine to an update channel to define the cadence in which a machine receives monthly engine and platform updates.

For more information on how to configure Defender update channels and the gradual rollout process, see [Create a custom gradual rollout process for Microsoft Defender updates](configure-updates).

## SDP deployment channels (preview)

Some information relates to a prerelease product that might be substantially modified before it's released. Microsoft makes no warranties, expressed or implied, with respect to the information provided here.

Safe deployment process (SDP) deployment channels are a simpler way to control when devices receive monthly Defender updates. Use SDP channels to validate updates on a small group of devices before the updates reach the rest of your environment, including devices that run mission-critical workloads.

SDP channels apply to:

- **Windows**: Monthly platform and engine updates.
- **Linux**: Platform updates.

SDP channels replace the update channels for monthly updates. Because of this change, you might see some existing update channel settings in Group Policy, Microsoft Intune, and Security settings management in the Microsoft Defender portal marked as *to be deprecated*.

To assign devices to SDP channels, see [Assign devices to SDP deployment channels (preview)](configure-updates#assign-devices-to-sdp-deployment-channels-preview).

### SDP channels

| Channel | Description | Application |
| --- | --- | --- |
| Validation Channel | Test updates before others | Devices in this channel are the first to receive new monthly updates. The likelihood of new issues is higher, so add only devices with the highest risk tolerance. Recommended for 1% or less of devices in your environment. |
| Release Channel - Early | Get Release Channel updates earlier during the gradual release process | Devices in this channel are offered updates earliest in the Release Channel. Use earlier channels to surface unexpected behavior sooner and gain confidence before broader deployment. |
| Release Channel - Fast | Get Release Channel updates later during the gradual release process | Devices in this channel are offered updates later during the gradual release cycle. |
| Release Channel - Broad | Get updates at the end of the gradual release process | Devices in this channel are offered updates at the end of the gradual release cycle. |
| Delayed Channel | Delay Defender updates | On Windows, devices in this channel are offered updates about 48 hours after devices in Release Channel - Broad. Use this channel for critical infrastructure and high-value assets, about 1% or less of devices. |
| Not configured (default) | Default behavior | If you don't configure this setting, devices are added to the Release Channel, and Microsoft determines whether they receive updates earlier or later within it. |

The Release Channel is appropriate for most of your production environment. Distribute devices across Release Channel - Early, Release Channel - Fast, and Release Channel - Broad based on their risk tolerance.

### How existing update channels map to SDP channels

Select SDP channels for your devices before May 2027. Starting on that date, Microsoft uses only SDP channels to roll out monthly platform and engine updates, and new policies that use the existing update channels aren't honored.

If you don't create SDP channel policies, existing policies created before May 2027 continue to work, using the following mapping:

| Existing update channel | SDP channel |
| --- | --- |
| Beta Channel - Prerelease | Validation Channel |
| Current Channel (Preview) | Release Channel - Early |
| Current Channel (Staged) | Release Channel - Fast |
| Current Channel (Broad) | Release Channel - Broad |
| Critical: Time Delay | Delayed Channel |
| Not configured (default) | Release Channel (Microsoft assigns Early, Fast, or Broad) |

The following update channels will be replaced once SDP channels become generally available:

| Channel name | Description | Application |
| --- | --- | --- |
| Beta Channel - Prerelease | Test updates before others | Devices set to this channel are the first to receive new monthly updates. Select Beta Channel to participate in identifying and reporting issues to Microsoft. Devices in the Windows Insider Program are subscribed to this channel by default. For use in test environments only. |
| Current Channel (Preview) | Get Current Channel updates **earlier** during gradual release | Devices set to this channel are offered updates earliest during the gradual release cycle. Suggested for pre-production/validation environments. |
| Current Channel (Staged) | Get Current Channel updates later during gradual release | Devices are offered updates later during the gradual release cycle. Suggested to apply to a small, representative part of your device population (~10%). |
| Current Channel (Broad) | Get updates at the end of gradual release | Devices will be offered updates only after the gradual release cycle completes. Suggested to apply to a broad set of devices in your production population (~10-100%). |
| Critical: Time Delay | Delay Defender updates | Devices are offered updates with a 48-hour delay. Best for datacenter machines that only receive limited updates. Suggested for critical environments only. |
| (default) |  | If you disable or don't configure this policy, the device remains in Current Channel (Default): Stay up to date automatically during the gradual release cycle. This means Microsoft assigns a channel to the device. The channel selected by Microsoft might be one that receives updates early during the gradual release cycle, which isn't suitable for devices in a production or critical environment. |

### Update channels for security intelligence updates

You can also assign a machine to a channel to define the cadence in which it receives security intelligence updates, formerly referred to as signature, definition, or daily updates. Unlike the monthly process, this gradual release cycle occurs multiple times a day.

| Channel name | Description | Application |
| --- | --- | --- |
| Current Channel (Staged) | Get Current Channel updates earlier during gradual release | Devices are offered updates during the gradual release cycle. Suggested to apply to a small, representative part of your device population (~10%). |
| Current Channel (Broad) | Get updates at the end of gradual release | Devices will be offered updates after the gradual release cycle. Suggested to apply to a broad set of devices in all populations, including production. Note: this setting applies to all Defender updates. |
| (default) |  | If you disable or don't configure this policy, Microsoft will either assign the device to Current Channel (Broad) or a beta channel early in the gradual release cycle. The channel selected by Microsoft might be one that receives updates early during the gradual release cycle, which may not be suitable for devices in a production or critical environment. |

Note

If you want to force an update to the newest signature instead of leveraging the time delay, you must remove the security intelligence update channel policy first.

## Update guidance

In most cases, the recommended configuration when using Windows Update is to allow endpoints to receive and apply monthly Defender updates as they arrive. This option provides the best balance between protection and possible impact associated with the changes they can introduce.

For environments where there's a need for a more controlled gradual rollout of automatic Defender updates, consider an approach with deployment groups:

1. Participate in the Windows Insider program or assign a group of devices to the Beta Channel (to be replaced by the Validation Channel currently in public preview).
2. Designate a pilot group that opts in to Preview Channel (to be replaced by the Release Channel - Early currently in public preview), typically validation environments, to receive new updates early.
3. Designate a group of machines that receive updates later during the gradual rollout from Staged Channel (to be replaced by the Release Channel - Fast currently in public preview). Typically, this group would be a representative ~10% of the population.
4. Designate a group of machines that receive updates after the gradual release cycle completes. These are typically important production systems. For the remainder of devices, the default setting is to receive new updates as they arrive during the Microsoft gradual rollout process and no further configuration is required.

Adopting this deployment-group rollout model:

- Allows you to test early releases before they reach a production environment
- Ensure the production environment still receives regular updates and ensure protection against critical threats.

## Management tools

To create your own custom gradual rollout process for monthly updates, you can use the following tools:

- Group policy
- Microsoft Intune
- PowerShell
- Security settings management in the Defender for Endpoint portal

For details on how to use Group Policy, Microsoft Intune, and PowerShell, see [Create a custom gradual rollout process for Microsoft Defender updates](configure-updates).

Tip

If you're looking for Antivirus related information for other platforms, see:

- [Set preferences for Microsoft Defender for Endpoint on macOS](mac-preferences)
- [Microsoft Defender for Endpoint on Mac](microsoft-defender-endpoint-mac)
- [macOS Antivirus policy settings for Microsoft Defender Antivirus for Intune](/en-us/intune/intune-service/protect/antivirus-microsoft-defender-settings-macos)
- [Set preferences for Microsoft Defender for Endpoint on Linux](linux-preferences)
- [Microsoft Defender for Endpoint on Linux](microsoft-defender-endpoint-linux)
- [Configure Defender for Endpoint on Android features](android-configure)
- [Configure Microsoft Defender for Endpoint on iOS features](ios-configure-features)