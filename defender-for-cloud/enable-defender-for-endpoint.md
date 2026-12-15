---
title: Configure Defender for Endpoint protection - Microsoft Defender for Cloud | Microsoft Learn
description: Learn how Defender for Endpoint protection is included in Defender for Servers and how to configure sensor provisioning.
canonicalUrl: https://learn.microsoft.com/en-us/azure/defender-for-cloud/enable-defender-for-endpoint
platformId: 117525b1-d4b8-d027-4e11-5b9ee1e9545a
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
breadcrumb_path: /azure/breadcrumb/defender-for-cloud/toc.json
feedback_help_link_url: https://techcommunity.microsoft.com/t5/microsoft-defender-for-cloud/bd-p/MicrosoftDefenderCloud
feedback_help_link_type: ask-the-community
permissioned-type: public
feedback_product_url: ''
adobe-target: true
author: noa-cafri-microsoft
ms.author: noacafri
ms.service: defender-for-cloud
ms.topic: how-to
ms.date: 2026-12-11T00:00:00Z
ms.custom: msecd-doc-authoring-1032
ai-usage: ai-assisted
document_id: 16ecdef5-f17a-b465-e826-b18a5cc31db1
document_version_independent_id: dc5a73be-9684-26eb-998d-20c426d61f23
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud/enable-defender-for-endpoint.md
site_name: Docs
depot_name: Learn.defender-for-cloud
schema: Conceptual
toc_rel: toc.json
feedback_system: None
asset_id: defender-for-cloud/enable-defender-for-endpoint
moniker_range_name: ''
source_path: defender-for-cloud/enable-defender-for-endpoint.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud/enable-defender-for-endpoint.md
---

# Configure Defender for Endpoint protection - Microsoft Defender for Cloud

Defender for Servers P1 and P2 include Microsoft Defender for Endpoint (MDE) Plan 2 capabilities for [servers running supported operating systems](support-matrix-defender-for-servers#operating-system-eligibility-for-mde-provisioning). If a covered server already has MDE Plan 1, it receives Plan 2 capabilities through the included Plan 2 entitlement. This article explains the Defender for Endpoint setting, which controls sensor provisioning and access to endpoint data.

- When you enable Defender for Servers, the Defender for Endpoint setting is enabled by default.
- When prerequisites are met, Defender provisions the MDE sensor on [supported server operating systems](support-matrix-defender-for-servers#operating-system-eligibility-for-mde-provisioning).

Important

Following the November 2026 billing policy update, Defender for Servers no longer automatically onboards Windows workstation operating systems, including AVD workstation scenarios. Use the appropriate Defender for Endpoint onboarding method and workstation licensing. Existing onboarded machines remain onboarded; verify that they have the appropriate license. The change applies to Plan 1 and Plan 2. See [supported server operating systems](support-matrix-defender-for-servers#operating-system-eligibility-for-mde-provisioning), [workstation guidance](tutorial-enable-servers-plan#workstation-operating-systems), and the [billing policy update](release-notes#defender-for-servers-changes-to-automatic-provisioning-following-the-new-billing-policy).

This article explains how to manually enable the setting if it was previously turned off or if a legacy subscription requires manual opt-in.

## Prerequisites

Before you enable endpoint protection, review these requirements.

| **Requirement** | **Details** |
| --- | --- |
| **Windows support** | Confirm that each Windows server runs an [operating system version supported by Defender for Endpoint](/en-us/defender-endpoint/minimum-requirements). |
| **Linux support** | For Linux servers, install Python 3. Python 3 is required for Red Hat Enterprise Linux (RHEL) 8.x and Ubuntu 20.04 or later. Some [Linux security monitoring solutions that use fanotify can affect automatic deployment of Defender for Endpoint](/en-us/defender-endpoint/microsoft-defender-endpoint-linux#system-requirements). |
| **Azure VMs** | Check that VMs can connect to the Defender for Endpoint service. If machines don't have direct access, proxy settings or firewall rules need to allow access to Defender for Endpoint URLs. Review [Windows proxy and internet configuration](/en-us/defender-endpoint/configure-proxy-internet) and [Linux static proxy configuration](/en-us/defender-endpoint/linux-static-proxy-configuration). |
| **On-premises VMs** | We recommend that you [onboard on-premises machines as Azure Arc-enabled VMs](/en-us/azure/azure-arc/servers/learn/quick-enable-hybrid-vm). If you [onboard on-premises VMs directly](onboard-machines-with-defender-for-endpoint), Defender for Servers Plan 1 features are available, but some Defender for Servers Plan 2 capabilities aren't available without Azure Arc. |
| **Azure tenant** | If you moved your subscription between Azure tenants, some manual preparatory steps are also required. [Contact Microsoft support](https://portal.azure.com/#view/Microsoft_Azure_Support/HelpAndSupportBlade/%7E/overview) for details. |
| **Existing Defender for Endpoint installation** | Defender for Cloud can use an existing Defender for Endpoint sensor when the device is associated with the same Defender for Endpoint organization (tenant). Defender for Cloud doesn't automatically reassign a device that is onboarded to a different organization. Offboard the device from the previous organization before you onboard it to the organization associated with Defender for Cloud. |
| **Windows Server 2016, 2012 R2** | Unlike later versions of Windows Server, which come with the Defender for Endpoint sensor preinstalled, Defender for Cloud installs the sensor on machines running Windows Server 2016/2012 R2 using the unified Defender for Endpoint solution. |

## Pre-deployment validation

Complete these checks before you enable endpoint protection:

- Confirm that the machine is powered on and runs a [supported operating system](/en-us/defender-endpoint/minimum-requirements).
- For Azure Arc-enabled machines, confirm that the Azure Connected Machine agent reports a healthy connection.
- Confirm that the machine can reach the [Defender for Endpoint service URLs](/en-us/defender-endpoint/configure-environment). Don't use a test against a single URL as proof that all required service endpoints are reachable.
- Confirm that your proxy doesn't require interactive user authentication. The Defender for Endpoint sensor connects in the system context.
- On Linux, confirm that the distribution is supported, Python is installed, and the file system that contains `/opt/microsoft/mdatp` isn't mounted with `noexec`.
- Review Group Policy and third-party antimalware configuration to confirm that Microsoft Defender Antivirus and the Early Launch Antimalware (ELAM) driver aren't disabled.

For a complete connectivity and sensor-readiness assessment, run the [Microsoft Defender for Endpoint Client Analyzer](/en-us/defender-endpoint/overview-client-analyzer). The analyzer tests the service endpoints and collects diagnostics in the same security context used by the sensor.

### Collect Windows readiness information

The following read-only PowerShell script collects information that is commonly needed when you investigate a deployment failure. It doesn't modify the server and doesn't replace the supported operating-system check or the Client Analyzer.

```powershell
$os = Get-CimInstance Win32_OperatingSystem
$disk = Get-CimInstance Win32_LogicalDisk -Filter "DeviceID='$($env:SystemDrive)'"
$himds = Get-Service -Name himds -ErrorAction SilentlyContinue
$senseService = Get-Service -Name Sense -ErrorAction SilentlyContinue
$defenderService = Get-Service -Name WinDefend -ErrorAction SilentlyContinue

[pscustomobject]@{
    ComputerName             = $env:COMPUTERNAME
    OperatingSystem          = $os.Caption
    OSVersion                = $os.Version
    SystemDriveFreeGB        = [math]::Round($disk.FreeSpace / 1GB, 2)
    AzureArcAgent            = if ($himds) { $himds.Status } else { 'Not installed' }
    SenseService             = if ($senseService) { $senseService.Status } else { 'Not present' }
    DefenderAntivirusService = if ($defenderService) { $defenderService.Status } else { 'Not present' }
    PowerShellVersion        = $PSVersionTable.PSVersion.ToString()
}
```

Interpret the output against the linked platform requirements. A stopped or missing service isn't, by itself, proof of the root cause because the expected service state depends on the operating system and deployment stage.

### Collect Linux readiness information

Run these commands to collect Linux prerequisites and health information:

```bash
cat /etc/os-release
python3 --version
findmnt -no TARGET,OPTIONS /
findmnt -T /opt -o TARGET,OPTIONS
azcmagent show
mdatp health
```

If Defender for Endpoint isn't installed yet, the `mdatp health` command isn't available. Validate the distribution and version against [Defender for Endpoint on Linux prerequisites](/en-us/defender-endpoint/mde-linux-prerequisites), and use the Client Analyzer after installation to validate connectivity and collect diagnostics.

## Deployment and verification by platform

### Windows Server 2019 and later

- Enable Defender for Servers Plan 1 or Plan 2.
- Verify endpoint protection is enabled in **Environment settings** &gt; **Endpoint protection**.
- Verify the extension state in the Azure portal: **VM** &gt; **Extensions** &gt; **MDE.Windows** &gt; **Provisioning succeeded**.
- Verify onboarding in the Microsoft Defender portal: **Devices** &gt; server name.

### Windows Server 2016 and Windows Server 2012 R2

Note

For legacy subscriptions created before spring 2022, follow the steps in Legacy subscriptions (created before spring-2022): Enable Defender for Endpoint unified solution on Windows Server 2016/2012 R2.

- Enable Defender for Servers.
- Keep the operating system and Microsoft Defender Antivirus fully updated.
- After the unified agent is installed, make sure Defender Antivirus Update `KB5005292` is approved and applied so that the EDR sensor continues to receive updates.
- Verify the `MDE.Windows` extension and the device record in the Microsoft Defender portal.

### Linux servers

- Validate the supported distribution, Python requirement, file-system mount options, and outbound connectivity before deployment.
- Verify extension state in Azure portal: **VM** &gt; **Extensions** &gt; **MDE.Linux** &gt; **Provisioning succeeded**.
- Run `mdatp health` and confirm that `healthy` and `licensed` are true.
- If installation fails, follow [Troubleshoot installation issues for Defender for Endpoint on Linux](/en-us/defender-endpoint/linux-support-install) and apply a remediation for a similarly worded error only after you confirm the actual failure in the installation or extension logs.

## Enable Defender for Endpoint protection on a subscription

When you enable Defender for Servers, the Defender for Endpoint setting is enabled by default. If you turn off the setting on a subscription, you can manually turn it on again.

To enable the Defender for Endpoint setting on a subscription:

1. Sign in to the [Azure portal](https://portal.azure.com/).
2. Go to **Microsoft Defender for Cloud** &gt; **Environment settings**.
3. Select the subscription containing the [servers running supported operating systems](support-matrix-defender-for-servers#operating-system-eligibility-for-mde-provisioning) that you want to protect.
4. Go to **Settings and monitoring** &gt; **Endpoint protection**.
5. Toggle **Status** to **On**.

    [![Screenshot of Status toggle that enables Microsoft Defender for Endpoint.](media/integration-defender-for-endpoint/enable-defender-for-endpoint.png)](media/integration-defender-for-endpoint/enable-defender-for-endpoint.png#lightbox)
6. Select **Continue**.
7. Select **Save**.
8. The Defender for Endpoint sensor is deployed to machines running [supported Windows Server or Linux server operating systems](support-matrix-defender-for-servers#operating-system-eligibility-for-mde-provisioning) that meet the prerequisites.
9. Defender detects an existing Defender for Endpoint installation and uses it when the device is associated with the same Defender for Endpoint organization (tenant). A device onboarded to another organization isn't automatically reassigned.

### Onboarding timeframes

| Scenario | Onboarding time |
| --- | --- |
| First subscription where you enable the Defender for Endpoint setting in the tenant | Up to 12 hours |
| New machines or additional subscriptions after the setting is enabled for the first time | Up to 1 hour |

These are onboarding timeframes. The documentation doesn't specify a separate sensor-installation duration.

For machines already onboarded to the same Defender for Endpoint organization, Defender detects and uses the existing installation. It doesn't automatically reassign a machine associated with another organization.

Note

For Azure VMs created from generalized operating system images, Microsoft Defender for Endpoint (MDE) isn't automatically provisioned through the Endpoint protection setting. You can manually enable the MDE agent and extension by using Azure CLI, REST API, or Azure Policy.

### Verify installation on Linux machines

To verify Defender for Endpoint sensor installation on a Linux machine:

1. Run the following shell command on each machine: `mdatp health`. If Microsoft Defender for Endpoint is installed, you see its health status:

    `healthy : true`

    `licensed: true`
2. Also, in the Azure portal, you can check that Linux machines have a new Azure extension called `MDE.Linux`.

Note

On new subscriptions, the Defender for Endpoint setting is automatically enabled for machines running [supported Windows Server or Linux server operating systems](support-matrix-defender-for-servers#operating-system-eligibility-for-mde-provisioning). The Enable Defender for Endpoint unified solution on Windows Server 2016/2012 R2 and Enable on Linux machines sections cover one-time opt-in procedures that might be required for legacy subscriptions.

## Legacy subscriptions (created before spring-2022): Enable Defender for Endpoint unified solution on Windows Server 2016/2012 R2

If you enabled Defender for Servers and turned on Defender for Endpoint integration in a subscription that you created before spring 2022, you might need to manually enable integration of the unified solution for machines running Windows Server 2016 or Windows Server 2012 R2 in the subscription.

1. Sign in to the [Azure portal](https://portal.azure.com/).
2. In Defender, go to **Environment settings**.
3. Select the subscription with the Windows machines that you want to receive Defender for Endpoint.

    The status of the **Endpoint protection** component is **Partial**, meaning that not all parts of the component are enabled.
4. Select **Fix** to see the components that aren't enabled.

    [![Screenshot of Fix button that enables Microsoft Defender for Endpoint support.](media/integration-defender-for-endpoint/fix-defender-for-endpoint.png)](media/integration-defender-for-endpoint/fix-defender-for-endpoint.png#lightbox)
5. Go to **Missing components** &gt; **Unified solution**.
6. In **Missing components** &gt; **Unified solution**, select **Enable** to automatically install the Defender for Endpoint agent on Windows Server 2012 R2 and 2016 machines connected to Microsoft Defender for Cloud.

    [![Screenshot of enabling the use of the Defender for Endpoint unified solution for Windows Server 2012 R2 and 2016 machines.](media/integration-defender-for-endpoint/enable-defender-for-endpoint-unified-small.png)](media/integration-defender-for-endpoint/enable-defender-for-endpoint-unified.png#lightbox)
7. Select **Save**.
8. In **Settings and monitoring**, select **Continue**.

Defender onboards existing and new machines to Defender for Endpoint. For expected onboarding times, see Onboarding timeframes.

Note

Enabling Defender for Endpoint integration on Windows Server 2012 R2 and Windows Server 2016 machines is a one-time action. If you disable the Defender for Servers plan and then re-enable it, integration stays enabled.

## Legacy subscriptions (created before summer-2021): Enable on Linux machines (plan/integration enabled)

If Defender for Servers is already enabled and Defender for Endpoint integration is on in a subscription that existed before summer 2021, you might need to manually enable the integration for Linux machines.

1. Sign in to the [Azure portal](https://portal.azure.com/).
2. In Defender, go to **Environment settings**.
3. Select the subscription with the Linux machines that you want to receive Defender for Endpoint.

    The status of the **Endpoint protection** component is **Partial**, meaning that not all parts of the component are enabled.
4. Select **Fix** to see the components that aren't enabled.

    ![Screenshot of Fix button that enables Microsoft Defender for Endpoint support.](media/integration-defender-for-endpoint/fix-defender-for-endpoint.png)
5. In **Missing components** &gt; **Linux machines**, select **Enable**.

    [![Screenshot of enabling the integration between Defender for Cloud and Microsoft's EDR solution, Microsoft Defender for Endpoint for Linux.](media/integration-defender-for-endpoint/enable-defender-for-endpoint-linux-small.png)](media/integration-defender-for-endpoint/enable-defender-for-endpoint-linux.png#lightbox)
6. Select **Save** to save your settings.
7. In **Settings and monitoring**, select **Continue**.

    - Defender onboards Linux machines to Defender for Endpoint.
    - Defender detects existing Defender for Endpoint installations on Linux machines and configures them for use with Defender.
    - For expected onboarding times, see Onboarding timeframes.
8. To verify Defender for Endpoint sensor installation on a Linux machine, run the following shell command on each machine.

    `mdatp health`

    If Microsoft Defender for Endpoint is installed, you see its health status:

    `healthy : true`

    `licensed: true`
9. In the Azure portal, you can check that Linux machines have a new Azure extension called `MDE.Linux`.

Note

Enabling Defender for Endpoint integration on Linux machines is a one-time action. If you disable the Defender for Servers plan and re-enable it, integration remains enabled.

## Enable integration with PowerShell in multiple subscriptions

To enable Defender for Servers integration for Linux machines or Windows Server 2012 R2 and 2016 with the Microsoft Defender for Endpoint (MDE) Unified solution on multiple subscriptions, use one of the [PowerShell scripts in the Defender for Cloud GitHub repository](https://github.com/Azure/Microsoft-Defender-for-Cloud/tree/main/Powershell%20scripts/MDE%20Integration).

- Use the [Enable MDE unified solution script](https://github.com/Azure/Microsoft-Defender-for-Cloud/tree/main/Powershell%20scripts/MDE%20Integration/Enable%20MDE%20Unified%20solution) to enable integration with the Defender for Endpoint modern unified solution on Windows Server 2012 R2 or Windows Server 2016.
- Use the [Enable MDE integration for Linux script](https://github.com/Azure/Microsoft-Defender-for-Cloud/tree/main/Powershell%20scripts/MDE%20Integration/Enable%20MDE%20Integration%20for%20Linux) to enable Defender for Endpoint integration on Linux machines.

### Manage automatic updates for Linux

In Windows, Defender for Endpoint version updates are provided through continuous knowledge base updates. In Linux, you need to update the Defender for Endpoint package.

- When you use Defender for Servers with the `MDE.Linux` extension, automatic updates for Microsoft Defender for Endpoint are enabled by default.
- If you want to manage version updates manually, you can disable automatic updates on your machines. To do this, add the following tag for machines onboarded with the `MDE.Linux` extension.

    - Tag name: `ExcludeMdeAutoUpdate`
    - Tag value: `true`

This configuration is supported for Azure VMs and Azure Arc machines, where the `MDE.Linux` extension initiates autoupdate.

## Enable integration at scale

You can enable the Defender for Endpoint integration at scale through the supplied REST API version 2022-05-01. For full details, see the [API documentation](/en-us/rest/api/defenderforcloud-composite/settings/update?view=rest-defenderforcloud-composite-latest&amp;tabs=HTTP&amp;preserve-view=true).

The following example shows the request body for the PUT request that enables Defender for Endpoint integration. This `Microsoft.Security/settings` resource configuration sets the `WDATP` setting to enabled, which activates the Defender for Endpoint integration programmatically for the specified subscription.

URI: `https://management.azure.com/subscriptions/<subscriptionId>/providers/Microsoft.Security/settings/WDATP?api-version=2022-05-01`

```json
{
    "name": "WDATP",
    "type": "Microsoft.Security/settings",
    "kind": "DataExportSettings",
    "properties": {
        "enabled": true
    }
}
```

Note

Both the Defender for Endpoint Unified Solution and Defender for Endpoint for Linux are automatically included on new subscriptions when you enable the Defender for Endpoint integration by using `microsoft.security/settings/WDATP`.

The settings `WDATP_UNIFIED_SOLUTION` and `WDATP_EXCLUDE_LINUX_PUBLIC_PREVIEW` are relevant for legacy subscriptions. These settings apply to subscriptions that already have the Defender for Endpoint integration enabled when these features were introduced in August 2021 and Spring 2022.

## Troubleshoot extension deployment

Use the following sequence instead of retrying the deployment without first identifying the failure stage.

| Symptom | What to check | Next action |
| --- | --- | --- |
| The `MDE.Windows` or `MDE.Linux` extension doesn't appear | Confirm that Defender for Servers and endpoint protection are enabled, the machine is powered on, and the operating system is supported. If the machine is connected through Azure Arc, verify that the Azure Connected Machine agent is healthy. | Resolve the missing prerequisite, and then allow the normal provisioning window to complete. |
| The extension remains in **Creating** or reports **Provisioning failed** | Open the extension in the Azure portal and select **View detailed status**. Review the platform logs listed later in this section. | Run the Client Analyzer and address the reported connectivity, policy, package, or service issue before retrying. |
| The extension succeeds, but the device doesn't appear in the Microsoft Defender portal | Verify onboarding status, connectivity, and that the device is associated with the intended Defender for Endpoint organization (tenant). | Check the onboarding timeframes. If the device belongs to another tenant, offboard it from that tenant before onboarding it to the intended tenant. |
| The device appears, but reports unhealthy or unlicensed | Review sensor health and licensing output rather than reinstalling the extension immediately. | Use the platform-specific Defender for Endpoint troubleshooting guidance and collect diagnostics if the issue continues. |

### Windows diagnostics

- Azure portal: **VM** &gt; **Extensions** &gt; **MDE.Windows** &gt; **View detailed status**
- Event Viewer: **Applications and Services Logs** &gt; **Microsoft** &gt; **Windows** &gt; **Windows Defender**
- Extension logs: `C:\WindowsAzure\Logs\Plugins\Microsoft.Azure.AzureDefenderForServers.MDE.Windows`
- Run the [Defender for Endpoint Client Analyzer on Windows](/en-us/defender-endpoint/run-analyzer-windows).
- For onboarding and sensor errors, use [Troubleshoot Defender for Endpoint onboarding issues](/en-us/defender-endpoint/troubleshoot-onboarding).

### Linux diagnostics

- Azure portal: **VM** &gt; **Extensions** &gt; **MDE.Linux** &gt; **View detailed status**
- Extension logs: `/var/log/azure/Microsoft.Azure.AzureDefenderForServers.MDE.Linux/`
- Installation log: `/var/log/microsoft/mdatp/install.log`
- Installation journal: `sudo journalctl --no-pager | grep 'microsoft-mdatp'`
- Sensor health: `mdatp health`
- If the machine is Azure Arc-enabled: `azcmagent show`
- Diagnostic package: `sudo mdatp diagnostic create`
- Follow [Troubleshoot installation issues for Defender for Endpoint on Linux](/en-us/defender-endpoint/linux-support-install) for dependency, service-account, systemd, SELinux, and `noexec` issues.

Important

Don't disable Group Policy, SELinux, mount protections, or another security control as a generic first action. Confirm the root cause and follow your organization's change-control process. If a troubleshooting procedure temporarily changes a security control, restore the control immediately after the test.

## Track Defender for Endpoint deployment status

You can use the [Defender for Endpoint deployment status workbook](https://github.com/Azure/Microsoft-Defender-for-Cloud/tree/main/Workbooks/Defender%20for%20Servers%20Deployment%20Status) to track the Defender for Endpoint deployment status on your Azure VMs and Azure Arc-enabled VMs. The interactive workbook provides an overview of machines in your environment showing their Defender for Endpoint extension deployment status.

## Access the Microsoft Defender portal

To access the Microsoft Defender portal from Defender for Cloud, complete the following steps:

1. Ensure you have the [right permissions for portal access](/en-us/microsoft-365/security/defender-endpoint/assign-portal-access).
2. Check whether you have a proxy or firewall that blocks anonymous traffic.

    - The Defender for Endpoint sensor connects from the system context, so you must permit anonymous traffic.
    - To ensure unhindered access to the Microsoft Defender portal, [enable access to service URLs in the proxy server](/en-us/microsoft-365/security/defender-endpoint/configure-proxy-internet#enable-access-to-microsoft-defender-for-endpoint-service-urls-in-the-proxy-server).
3. Open the [Microsoft Defender portal](https://security.microsoft.com/). Learn about [Incidents and alerts in the Microsoft Defender portal](/en-us/defender-xdr/incidents-overview).

## Run a detection test

To run a detection test, see [EDR detection test for verifying device's onboarding and reporting services](/en-us/defender-endpoint/edr-detection).

## Remove Defender for Endpoint from a machine

To remove the Defender for Endpoint solution from your machines:

1. Sign in to the [Azure portal](https://portal.azure.com/).
2. Go to **Microsoft Defender for Cloud** &gt; **Environment settings**, and select the relevant subscription.
3. Go to **Settings and monitoring** &gt; **Endpoint protection**.
4. Toggle **Endpoint protection** to **Off**.
5. Select **Continue**.
6. Select **Save**.
7. Remove the `MDE.Windows` or `MDE.Linux` extension from the machine.
8. [Offboard the device from the Microsoft Defender for Endpoint service](/en-us/defender-endpoint/offboard-machines).

### Remove Defender for Endpoint integration tags

When you onboard a **Windows** device through Defender for Cloud, Defender for Endpoint creates registry values related to Defender for Cloud. These registry tags remain on the device after offboarding and don’t affect functionality.

To remove these tags completely, follow these steps. On Linux, the system stores this information internally and doesn't show it in the registry.

1. Select **Start**, enter *regedit*, and select **Enter** to open **Registry Editor**.
2. In the left pane, go to:

    `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows Advanced Threat Protection\DeviceTags`
3. Delete these value names if they exist:

    - `AzureResourceId`
    - `SecurityWorkspaceId`
    - `SecurityAgentId`

Important

Editing the registry incorrectly might cause issues on your device.