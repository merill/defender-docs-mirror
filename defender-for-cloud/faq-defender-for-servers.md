---
title: Common questions - Defender for Servers - Microsoft Defender for Cloud | Microsoft Learn
description: Get answers to frequently asked questions about Microsoft Defender for Servers.
canonicalUrl: https://learn.microsoft.com/en-us/azure/defender-for-cloud/faq-defender-for-servers
platformId: 7bd1b969-08e0-e36d-008e-97170cf2c136
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: faq
summary: <p>Get answers to common questions about Microsoft Defender for Servers.</p>
schema: FAQ
breadcrumb_path: /azure/breadcrumb/defender-for-cloud/toc.json
feedback_help_link_url: https://techcommunity.microsoft.com/t5/microsoft-defender-for-cloud/bd-p/MicrosoftDefenderCloud
feedback_help_link_type: ask-the-community
permissioned-type: public
feedback_product_url: ''
adobe-target: true
author: arielsaghiv
ms.author: asaghiv
ms.service: defender-for-cloud
ms.topic: faq
ms.date: 2026-12-11T00:00:00Z
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1032
document_id: 27311548-4fee-6cf7-791e-8b3b07749108
document_version_independent_id: b484d8ec-ad01-0c58-0609-2a0d559b3ff5
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud/faq-defender-for-servers.yml
site_name: Docs
depot_name: Learn.defender-for-cloud
toc_rel: toc.json
feedback_system: None
asset_id: defender-for-cloud/faq-defender-for-servers
moniker_range_name: ''
source_path: defender-for-cloud/faq-defender-for-servers.yml
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud/faq-defender-for-servers.yml
---

# Common questions - Defender for Servers - Microsoft Defender for Cloud

Get answers to common questions about Microsoft Defender for Servers.

## New Defender server security experience

### Do servers already running Defender for Endpoint need any changes?

No. They continue running as usual; no onboarding, reinstallation, or migration is required. See [Existing deployments](/en-us/defender-endpoint/azure-server-integration#servers-already-running-defender-for-endpoint).

### Where do I start with new servers?

Use [Onboard servers](/en-us/defender-endpoint/onboard-server) to choose a method and prepare deployment. For an on-premises connection to Defender for Servers, see [Connection options](quickstart-onboard-machines).

### Does Defender for Servers automatically onboard Windows workstation operating systems?

Important

Following the November 2026 billing policy update, Defender for Servers no longer automatically onboards Windows workstation operating systems, including Azure Virtual Desktop (AVD) workstation scenarios. Use the appropriate Defender for Endpoint onboarding method and workstation licensing. Existing onboarded machines remain onboarded; verify that they have the appropriate license. The change applies to Plan 1 and Plan 2.

See [supported server operating systems](support-matrix-defender-for-servers#operating-system-eligibility-for-mde-provisioning), [workstation guidance](tutorial-enable-servers-plan#workstation-operating-systems), and the [billing policy update](release-notes#defender-for-servers-changes-to-automatic-provisioning-following-the-new-billing-policy).

### Can I limit Direct onboarding to selected servers?

No. It applies to existing and future eligible servers in the same tenant, rather than a selected pilot group. Review [who is affected](onboard-machines-with-defender-for-endpoint#who-is-affected) before enabling it.

### Which offboarding method should I use?

For an Azure environment, turning off Defender for Servers starts the automatic flow for eligible servers. Use manual endpoint offboarding for individual endpoints. Neither path should be treated as proof that installed software was removed. See [Offboarding options and outcome checks](/en-us/defender-endpoint/offboard-machines).

### Why does an offboarded server still appear?

Historical data can remain visible under the retention policy. A retained record doesn't prove that protection or reporting is active. See [Historical records](/en-us/defender-endpoint/offboard-machines#historical-records).

## Pricing

### What servers do I pay for in a subscription?

With the [Defender for Servers billing update](https://go.microsoft.com/fwlink/?LinkId=2387998) effective November 1, 2026, when you enable Defender for Servers plans, a machine is billed when both of the following conditions are met:

- **The machine is protected by Defender for Servers Plan 1 or Plan 2.**
    - When **Plan 1** is enabled, productivity and desktop client devices are no longer billed as servers.
    - When **Plan 1** is enabled, billing depends on the machine's operating system. Windows servers in a connected environment are billed. Linux and other non-Windows servers in a connected environment are billed only when the Defender for Endpoint agent is deployed.
- **The machine is in a billable power state.**

| State | Details | Billing |
| --- | --- | --- |
| **Azure VMs** |  |  |
| Starting | VM starting up. | Billed |
| Running | Normal working state. | Billed |
| Stopping | Transitional. Moves to Stopped state when finished. | Billed |
| Stopped | VM shut down from within guest OS or by using PowerOff APIs. Hardware is still allocated, and the machine remains on the host. | Billed |
| Deallocating | Transitional. Moves to Deallocated state when finished. | Not billed |
| Deallocated | VM stopped and removed from the host. | Not billed |
| **Azure Arc machines** |  |  |
| Connecting | Servers connected, but heartbeat not yet received. | Not billed |
| Connected | Receiving regular heartbeat from Connected Machine agent. | Billed |
| Offline/Disconnected | No heartbeat received in 15-30 minutes. | Not billed |
| Expired | If disconnected for 45 days, status might change to Expired. | Not billed |
| **Direct onboarding (Defender for Endpoint only)** |  |  |
| Sensor connected | Server is directly onboarded to Defender for Cloud through the Defender for Endpoint sensor connection model. | Billed per hour |

Defender for Servers service will check for online machines multiple times per hour up from once per hour, and count each deployed machine separately.

If the available information doesn't clearly identify a device as a desktop or workstation, it will be classified as a server for billing purposes.

If you already have standalone Microsoft Defender for Endpoint for Servers licenses, submit a support request to apply the billing adjustment and avoid double billing. For steps, see Can I get a discount if I already have a Microsoft Defender for Endpoint license?.

### How are devices classified during Defender for Servers Plan 1 billing?

Microsoft Defender uses operating-system and device information to classify devices for licensing and billing. Classification doesn't depend on where a device is hosted, whether it's physical or virtual, or how you use it.

The following examples aren't exhaustive and don't confirm product support or licensing eligibility. Classification depends on device information, not the OS or distribution name alone.

| OS family | Desktop, workstation, or mobile examples | Server examples and classification signals |
| --- | --- | --- |
| **Windows** | Windows 11; Windows 10; Windows 8.1; Windows 7; Windows Enterprise multi-session / Windows Virtual Desktop (WVD); Windows 10 IoT Enterprise | Windows Server 2025, 2022, 2019, 2016, and 2012 R2; Server Core; Datacenter; Azure Stack HCI; Windows Server image or SKU information |
| **Linux and other non-Windows systems** | Ubuntu Desktop; Fedora / Fedora Workstation; SLED; Kali; Mint; Pop!\_OS; KDE neon; elementary OS; Tuxedo OS | Ubuntu Server; RHEL; Debian; CentOS; SLES / SUSE; Mariner; Oracle Linux; Amazon Linux; Rocky Linux; AlmaLinux; Photon OS; Flatcar; COS; PAN-OS; Gaia |
| **Other desktop and mobile systems** | macOS; iOS; Android | None listed |

If the available information doesn't clearly identify a device as a desktop or workstation, it will be classified as a server for billing purposes.

### What are the licensing requirements for Microsoft Defender for Endpoint?

Defender for Servers Plan 1 and Plan 2 are bundle plans that include Microsoft Defender for Endpoint Plan 2 capabilities for [servers running supported operating systems](support-matrix-defender-for-servers#operating-system-eligibility-for-mde-provisioning).

### Can I get a discount if I already have a Microsoft Defender for Endpoint license?

If you also have a separate **Microsoft Defender for Endpoint for Servers** license for servers covered by Defender for Servers, request a billing discount for the overlapping MDE protection.

1. To request your discount, in the Azure portal, select **Support and Troubleshooting** &gt; **Help + support**. Select **Create a support request** and fill in the fields.

    ![Screenshot that shows the support ticket description with the information filled out.](media/faq-defender-for-servers/support-ticket-description.png)
2. In *Additional details*, enter details, tenant ID, the number of Defender for Endpoint licenses that were purchased, the expiration date, and all other required fields.
3. Complete the process and select **Create**.

The discount becomes effective starting on the approval date. It isn't retroactive.

### What's the free data ingestion allowance?

When Defender for Servers Plan 2 is enabled you get a free data ingestion allowance for specific data types. [Learn more](data-ingestion-benefit)

## Deployment

### Can I enable Defender for Servers on a subset of machines in a subscription?

Yes you can enable Defender for Servers on specific resources in a subscription. Learn more about [planning deployment scope](plan-defender-for-servers-select-plan).

### How does Defender for Servers collect data?

Learn about [data collection methods in Defender for Servers](plan-defender-for-servers-agents).

### Where does Defender for Servers store my data?

Learn about [data residency for Defender for Cloud](plan-defender-for-servers-data-workspace).

### Does Defender for Servers need a Log Analytics workspace?

Defender for Servers Plan 1 doesn't depend on Log Analytics. In Defender for Servers Plan 2, you need a Log Analytics workspace to take advantage of the [free data ingestion benefit](data-ingestion-benefit). You also need a workspace to use [file integrity monitoring](file-integrity-monitoring-overview) in Plan 2. If you do set up a Log Analytics workspace for the free data ingestion benefit, you need to [enable Defender for Servers Plan 2](data-ingestion-benefit#configure-a-workspace) directly on it.

### What if I have Defender for Servers enabled on a workspace but not on a subscription?

The [legacy method for onboarding servers to Defender for Servers Plan 2](quickstart-onboard-machines) using a workspace and the Log Analytics agent is no longer supported or available in the portal. To ensure that machines that are currently connected to the workspace remain protected, do the following:

- **On-premises and multicloud machines**: If you previously onboarded on-premises and AWS/GCP machines using the legacy method, [connect these machines to Azure](/en-us/azure/azure-arc/servers/deployment-options) as Azure Arc-enabled servers to the subscription with Defender for Servers Plan 2 enabled.
- **Selected machines**: If you used the legacy method to enable Defender for Servers Plan 2 on individual machines, we recommend that you enable Defender for Server Plan 2 on the entire subscription. Then you can exclude specific machines using [resource-level configuration](plan-defender-for-servers-select-plan).

### Does disabling Defender for Servers Plan 2 automatically remove the plan from my workspace?

Disabling the Defender for Servers Plan 2 on your subscription doesn't automatically disable the plan on your workspace. If Defender for Servers Plan 2 is enabled on a workspace, you need to manually disable it in the workspace settings to stop data collection and turn off the feature.

Learn how to [disable the Defender for Servers plan](tutorial-enable-servers-plan#disable-defender-for-servers-on-a-subscription).

## Defender for Endpoint protection and onboarding

### Which Microsoft Defender for Endpoint plan is supported in Defender for Servers?

Defender for Servers Plan 1 and Plan 2 include the capabilities of [Microsoft Defender for Endpoint Plan 2](/en-us/microsoft-365/security/defender-endpoint/microsoft-defender-endpoint) for [servers running supported operating systems](support-matrix-defender-for-servers#operating-system-eligibility-for-mde-provisioning), including endpoint detection and response (EDR).

### Do I need to buy a separate anti-malware solution for my machines?

No. Defender for Servers Plan 1 and Plan 2 include Microsoft Defender for Endpoint antimalware protection for [servers running supported operating systems](support-matrix-defender-for-servers#operating-system-eligibility-for-mde-provisioning). Defender for Servers Plan 2 also provides [agentless malware scanning](agentless-malware-scanning).

For Windows Server machines with the Defender for Endpoint unified solution enabled, Defender for Servers deploys [Defender Antivirus](/en-us/microsoft-365/security/defender-endpoint/microsoft-defender-antivirus-windows) in *active mode*. On Linux, Defender for Servers deploys Defender for Endpoint, including the antimalware component, in *passive mode*.

### How do I switch from a non-Microsoft EDR tool?

Full instructions for switching from a non-Microsoft endpoint solution are available in the Microsoft Defender for Endpoint documentation: [Migration overview](/en-us/windows/security/threat-protection/microsoft-defender-atp/switch-to-microsoft-defender-migration).

### What's the "MDE.Windows" / "MDE.Linux" extension running on my machines?

Defender for Servers includes Microsoft Defender for Endpoint protection for [servers running supported operating systems](support-matrix-defender-for-servers#operating-system-eligibility-for-mde-provisioning). Automatic provisioning can deploy the MDE sensor on these systems when prerequisites are met. Automatic onboarding installs the MDE.Windows or MDE.Linux extension. Windows workstation operating systems aren't automatically onboarded through Defender for Servers. See [workstation guidance](tutorial-enable-servers-plan#workstation-operating-systems) and the [billing policy change](release-notes#defender-for-servers-changes-to-automatic-provisioning-following-the-new-billing-policy).

If the extension isn't showing, check that the machine meets the [prerequisites](enable-defender-for-endpoint#prerequisites), and that Defender for Servers is enabled.

Important

If you delete the **MDE.Windows**/**MDE.Linux** extension, it won't remove Microsoft Defender for Endpoint. Learn how to [offboard servers from Microsoft Defender for Endpoint](/en-us/defender-endpoint/offboard-machines#offboard-servers).

## Machine support and scanning

### What types of virtual machines do Defender for Servers support?

Review the [server operating-system eligibility list](support-matrix-defender-for-servers#operating-system-eligibility-for-mde-provisioning), [Windows support table](support-matrix-defender-for-servers#windows-machine-support), and [Linux requirements](/en-us/defender-endpoint/mde-linux-prerequisites#supported-linux-distributions) for Defender for Endpoint protection.

### How often does Defender for Cloud scan for operating system vulnerabilities, system updates, and endpoint protection issues?

System updates interpretation occurs every 12 hours and every 24 hours for agentless endpoint protection platform.

Defender for Cloud typically scans for new data every hour, and refreshes security recommendations accordingly.

### What is endpoint protection platform (EPP)?

EPP refers to the core security capabilities that protect endpoints, including servers, from threats. Defender for Servers Plan 1 and Plan 2 include Defender for Endpoint protection for [servers running supported operating systems](support-matrix-defender-for-servers#operating-system-eligibility-for-mde-provisioning).

Defender for Servers Plan 1 and Plan 2 include Defender for Endpoint Plan 2 capabilities. If a covered server already has Defender for Endpoint Plan 1, it receives Plan 2 capabilities through the included Plan 2 entitlement. Endpoint protection settings control MDE sensor provisioning and access to endpoint data, such as vulnerabilities, installed software, and alerts.

### How are VM snapshots collected by agentless scanning secured?

Agentless scanning protects disk snapshots according to Microsoft's highest security standards. Security measures include:

- Data is encrypted at rest and in-transit.
- Snapshots are immediately deleted when the analysis process is complete.
- Snapshots remain within their original AWS or Azure region. EC2 snapshots aren't copied to Azure.
- Isolation of environments per customer account/subscription.
- Only metadata containing scan results is sent outside the isolated scanning environment.
- All operations are audited.

### What is the auto-provisioning feature for vulnerability scanning with a "bring your own license" (BYOL) solution? Can it be applied on multiple solutions?

Defender for Servers can scan machines to see if they have an EDR solution enabled. If they don't, you can use Microsoft Defender Vulnerability Management that's integrated by default into Defender for Cloud. As an alternative, Defender for Cloud can deploy a supported non-Microsoft BYOL vulnerability scanner. You can only use a single BYOL scanner. Multiple non-Microsoft scanners aren't supported.

### Does the integrated Defender for Vulnerability Management scanner find network vulnerabilities?

No, it only finds vulnerabilities on the machine itself.

### Why do I get the message "Missing scan data" for my VM?

This message appears when there's no scan data for a VM. It takes around an hour or less to scan data after a data collection method is enabled. After the initial scan, you might receive this message because there's no scan data available. For example, scans don't populate for a VM that's stopped. This message might also appear if scan data hasn't populated recently.

### Why is a machine shown as not applicable?

The list of resources in the **Not applicable** tab includes a **Reason** column

| Reason | Details |
| --- | --- |
| **No scan data available on the machine** | There aren't any compliance results for this machine in Azure Resource Graph. All compliance results are written to Azure Resource Graph by the Azure machine configuration extension. You can check the data in Azure Resource Graph using the [sample Resource Graph queries][(/azure/governance/policy/samples/resource-graph-samples?tabs=azure-cli#azure-policy-guest-configuration). |
| **Azure machine configuration extension isn't installed on the machine** | The machine is missing the extension, which is a prerequisite for assessing compliance against the Microsoft Cloud Security Baseline. |
| **System managed identity isn't configured on the machine** | A system-assigned, managed identity must be deployed on the machine. |
| **The recommendation is disabled in policy** | The policy definition that assesses the OS baseline is disabled on the scope that includes the |