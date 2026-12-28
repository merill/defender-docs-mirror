---
title: Remove the Microsoft Defender for Identity sensor - Identity security in Microsoft Defender | Microsoft Learn
description: Remove the Microsoft Defender for Identity sensor from servers by deleting, uninstalling, or cleaning up orphaned and duplicate entries in the Microsoft Defender portal.
canonicalUrl: https://learn.microsoft.com/en-us/defender-for-identity/uninstall-sensor
platformId: 956293f4-c9be-c774-103b-3c49f82b9c9e
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
feedback_system: Standard
feedback_product_url: https://aka.ms/MDIcommunity
breadcrumb_path: /azure-advanced-threat-protection/bread/toc.json
author: rlitinsky
ms.author: rlitinsky
ms.collection: M365-security-compliance
ms.service: microsoft-defender-for-identity
ms.suite: ems
ms.date: 2026-12-01T00:00:00Z
ms.topic: how-to
ms.reviewer: rlitinsky
ms.custom: msecd-doc-authoring-1015
ai-usage: ai-assisted
document_id: 5b1a0eb8-2989-dc6b-f007-928e5c96c046
document_version_independent_id: 5b1a0eb8-2989-dc6b-f007-928e5c96c046
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-identity/uninstall-sensor.md
site_name: Docs
depot_name: Learn.ATP-Docs
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: uninstall-sensor
moniker_range_name: ''
source_path: defender-for-identity/uninstall-sensor.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-identity/uninstall-sensor.md
---

# Remove the Microsoft Defender for Identity sensor - Identity security in Microsoft Defender

Remove the Microsoft Defender for Identity sensor when you need to decommission a server, clean up orphaned or duplicate sensor entries, or stop Defender for Identity monitoring on a specific server. For sensors onboarded without Microsoft Defender for Endpoint deployment, follow the dedicated offboarding procedure before removing the sensor entry.

## Offboard a server without Defender for Endpoint deployment

For a server onboarded without Defender for Endpoint deployment, run the deployment tool with an `.offboarding` file before removing the v3.x sensor from the portal. Removing the portal entry alone doesn't uninstall the v3.x sensor component. The v3.x sensor can continue sending data and reactivate.

1. On the **Sensor management** tab of the **On-premises** page in the Microsoft Defender portal at https://security.microsoft.com/securitysettings/identities, select the sensor you would like to offboard, and then select **Delete**.
2. In the removal dialog, select **Download offboarding package**.

    [![Screenshot of the sensor removal dialog with Download offboarding package and Remove sensor options.](media/remove-sensor-without-defender-for-endpoint-deployment.png)](media/remove-sensor-without-defender-for-endpoint-deployment.png#lightbox)
3. Copy the downloaded ZIP file to the server, and extract its contents.
4. Open PowerShell as an administrator, and change to the extracted package folder.
5. Run the deployment tool with the full path to the `.offboarding` file:

    ```powershell
    .\DefenderDeploymentTool_Offboard.exe -Offboard -File:"C:\Path\WindowsDefenderATP_valid_until_YYYY-MM-DD.offboarding"
    ```

    To run without confirmation prompts or dialogs, add the optional `-YES` and `-Quiet` parameters.
6. After offboarding finishes, return to the **Sensor management** tab and remove the sensor.

## Delete a sensor

### For sensor v3.x

Important

For a v3.x sensor onboarded without Defender for Endpoint deployment, selecting **Delete** only opens the removal dialog. Complete the server offboarding steps before selecting **Remove sensor** to delete its portal entry.

To delete a v3.x sensor from the Microsoft Defender portal, follow these steps:

1. On the **Sensor management** tab of the **On-premises** page in the Microsoft Defender portal at https://security.microsoft.com/securitysettings/identities, select the server where you want to deactivate Defender for Identity capabilities.
2. Select **Delete**, and confirm your selection.

    [![Screenshot of the Sensor management tab with the Delete action for a selected sensor.](media/screenshot-that-shows-how-to-delete-a-sensor.png)](media/screenshot-that-shows-how-to-delete-a-sensor.png#lightbox)

## Delete and uninstall a sensor v2.x from a domain controller

Important

We recommend removing the sensor from the domain controller before demoting the domain controller.

To remove sensor v2.x from a domain controller and delete its portal entry, follow these steps:

1. Sign in to the domain controller with administrative privileges.
2. From the Windows **Start** menu, select **Settings** &gt; **Control Panel** &gt; **Add/ Remove Programs**.
3. Select the sensor installation, select **Uninstall**, and follow the instructions to remove the sensor.
4. After the uninstall finishes, open the [Microsoft Defender portal](https://security.microsoft.com).
5. On the **Sensor management** tab of the **On-premises** page at https://security.microsoft.com/securitysettings/identities, select the domain controller, and then select **Delete**.

## Remove an orphaned sensor

A sensor can be orphaned when a domain controller was deleted without first uninstalling the sensor, and the sensor still appears in the Microsoft Defender portal.

1. On the **Sensor management** tab of the **On-premises** page in the Microsoft Defender portal at https://security.microsoft.com/securitysettings/identities, locate the orphaned sensor and select **Delete** (trash can icon).

    ![Screenshot of the Defender for Identity sensors page showing the delete option for an orphaned sensor.](media/delete-orphaned-sensor.png)

## Remove a duplicate sensor

A duplicate sensor entry can appear after an in-place sensor upgrade, where the sensor is listed twice in the Microsoft Defender portal.

1. On the **Sensor management** tab of the **On-premises** page in the Microsoft Defender portal at https://security.microsoft.com/securitysettings/identities, locate the duplicate sensor. It is the entry with the **Unknown** status.
2. At the end of the row, select **Delete** (trash can icon).

## Uninstall the Defender for Identity sensor silently

Use the following command to perform a silent uninstall of the Defender for Identity sensor:

### Syntax

The following command shows the available options for removing the sensor from the command line, including optional silent and help switches.

```cmd
"Azure ATP sensor Setup.exe" [/quiet] [/Uninstall] [/Help]
```

### Installation options

| Name | Syntax | Mandatory for silent uninstallation? | Description |
| --- | --- | --- | --- |
| Quiet | /quiet | Yes | Runs the uninstaller displaying no UI and no prompts. |
| Uninstall | /uninstall | Yes | Runs the silent uninstallation of the Defender for Identity sensor from the server. |
| Help | /help | No | Provides help and quick reference. Displays the correct use of the setup command including a list of all options and behaviors. |

### Examples

To silently uninstall the Defender for Identity sensor from the server:

```cmd
"Azure ATP sensor Setup.exe" /quiet /uninstall
```