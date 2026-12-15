---
title: Support for the Defender for Servers plan - Microsoft Defender for Cloud | Microsoft Learn
description: Review support requirements, network configurations, and feature support for Defender for Servers.
canonicalUrl: https://learn.microsoft.com/en-us/azure/defender-for-cloud/support-matrix-defender-for-servers
platformId: 913e4aad-8fd6-4fdc-d98a-b793b922c334
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
breadcrumb_path: /azure/breadcrumb/defender-for-cloud/toc.json
feedback_help_link_url: https://techcommunity.microsoft.com/t5/microsoft-defender-for-cloud/bd-p/MicrosoftDefenderCloud
feedback_help_link_type: ask-the-community
permissioned-type: public
feedback_product_url: ''
adobe-target: true
author: arielsaghiv
ms.author: asaghiv
ms.service: defender-for-cloud
ms.topic: limits-and-quotas
ms.custom: linux-related-content, msecd-doc-authoring-1032
ms.date: 2026-12-11T00:00:00Z
ai-usage: ai-assisted
document_id: 080fca50-2c2e-ad22-c511-347dc793089b
document_version_independent_id: 80c61f7f-dd2e-6e2e-40c8-41dcf774ce99
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud/support-matrix-defender-for-servers.md
site_name: Docs
depot_name: Learn.defender-for-cloud
schema: Conceptual
toc_rel: toc.json
feedback_system: None
asset_id: defender-for-cloud/support-matrix-defender-for-servers
moniker_range_name: ''
source_path: defender-for-cloud/support-matrix-defender-for-servers.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud/support-matrix-defender-for-servers.md
---

# Support for the Defender for Servers plan - Microsoft Defender for Cloud

Important

All Microsoft Defender for Cloud features will be officially retired in the Azure in China region on October 1, 2026. Due to this upcoming retirement, Azure in China customers are no longer able to onboard new subscriptions to the service. A new subscription is any subscription that was not already onboarded to the Microsoft Defender for Cloud service prior to August 18, 2025, the date of the retirement announcement. For more information on the retirement, see [Microsoft Defender for Cloud Deprecation in Microsoft Azure Operated by 21Vianet Announcement](https://aka.ms/mdcretirementinchina).

Customers should work with their account representatives for Microsoft Azure operated by 21Vianet to assess the impact of this retirement on their own operations.

This article summarizes support information for Defender for Servers.

Important

Defender for Servers Plan 1 and Plan 2 include Microsoft Defender for Endpoint Plan 2 capabilities for servers running supported operating systems. This matrix lists supported operating systems and provisioning paths.

Following the November 2026 billing policy update, Defender for Servers no longer automatically onboards Windows workstation operating systems, including AVD workstation scenarios. Use the appropriate Defender for Endpoint onboarding method and workstation licensing. Existing onboarded machines remain onboarded; verify that they have the appropriate license. The change applies to Plan 1 and Plan 2. See [workstation guidance](tutorial-enable-servers-plan#workstation-operating-systems) and the [billing policy update](release-notes#defender-for-servers-changes-to-automatic-provisioning-following-the-new-billing-policy).

Note

This article references CentOS, a Linux distribution that reaches end of support on June 30, 2024. See [End of support guidance](/en-us/azure/virtual-machines/workloads/centos/centos-end-of-life).

## Operating-system eligibility for MDE provisioning

Defender for Servers can automatically provision MDE on supported server operating systems. Following the November 2026 billing policy update, Windows workstation operating systems require a separate onboarding method and appropriate licensing. The linked support tables include version and architecture details.

| Supported server operating systems for automatic provisioning | Workstation and client operating system examples |
| --- | --- |
| **Windows Server:** 2025, 2022, 2019, 2016, 2012 R2, and 2008 R2 SP1. See Windows machine support.**Linux server distributions:** Red Hat Enterprise Linux, CentOS, CentOS Stream, Ubuntu LTS and Pro, Debian, SUSE Linux Enterprise Server, openSUSE Leap, Oracle Linux, Amazon Linux, Fedora, Rocky Linux, AlmaLinux, Mariner, and Azure Linux. [See supported Linux versions and architectures](/en-us/defender-endpoint/mde-linux-prerequisites#supported-linux-distributions). | **Windows client and workstation examples:** Windows 11, Windows 10, Windows 8.1, Windows 7, Windows Enterprise multi-session (including AVD workstation scenarios), and Windows 10 IoT Enterprise.**Other client operating systems:** macOS, iOS, and Android. |

Microsoft Defender for Endpoint supports Linux on both servers and workstations. The Linux distribution list describes supported MDE distributions; it doesn't determine a device's server or workstation role.

For more information, see the [billing policy update](release-notes#defender-for-servers-changes-to-automatic-provisioning-following-the-new-billing-policy).

## Network requirements

Validate the following endpoints are configured for outbound access so that the Azure Arc extension can connect to Defender to send security data and events:

- For Defender for Server multicloud deployments, make sure that the [addresses and ports required by Azure Arc](/en-us/azure/azure-arc/data/connectivity#details-on-internet-addresses-ports-encryption-and-proxy-server-support) are open.
- For deployments with Google Cloud Platform (GCP) connectors, open port 443 to these URLs:

    - `osconfig.googleapis.com`
    - `compute.googleapis.com`
    - `containeranalysis.googleapis.com`
    - `agentonboarding.defenderforservers.security.azure.com`
    - `gbl.his.arc.azure.com`
- For deployments with Amazon Web Services (AWS) connectors, open port 443 to these URLs:

    - `ssm.<region>.amazonaws.com`
    - `ssmmessages.<region>.amazonaws.com`
    - `ec2messages.<region>.amazonaws.com`
    - `gbl.his.arc.azure.com`

## Azure cloud support

This table summarizes Azure cloud support for Defender for Servers features.

| **Feature/Plan** | **Azure** | **Azure Government** | **Microsoft Azure operated by 21Vianet** **21Vianet** |
| --- | --- | --- | --- |
| [Defender for Endpoint sensor support](integration-defender-for-endpoint) | GA | GA ^1^ | GA |
| [Compliance standards](regulatory-compliance-dashboard)Compliance standards might differ depending on the cloud type. | GA | GA | GA |
| [Machine OS misconfiguration](apply-security-baseline) | GA | GA | GA |
| [Virtual Machines (VM) vulnerability scanning-agentless](concept-agentless-data-collection) | GA | GA | GA |
| [VM vulnerability scanning - Microsoft Defender for Endpoint sensor](deploy-vulnerability-assessment-defender-vulnerability-management) | GA | GA | GA |
| [Just-in-time VM access](just-in-time-access-usage) | GA | GA | GA |
| [File integrity monitoring](file-integrity-monitoring-overview) | GA | GA | GA |
| [Docker host hardening](harden-docker-hosts) | GA | GA | GA |
| [Agentless secret scanning](secrets-scanning) | GA | GA | GA |
| [Agentless malware scanning](agentless-malware-scanning) | GA | GA | GA |
| [Agentless assessment checks for endpoint detection and response solutions](endpoint-detection-response) | GA | GA | GA |
| [System updates and patches](enable-periodic-system-updates) | GA | GA | GA |
| [Kubernetes node protection](kubernetes-nodes-overview) | GA | GA | GA |

1: In Government Community Cloud – Moderate (GCC-M) environments on Azure public cloud, the following Defender for Servers features aren't supported: Direct onboarding, Vulnerability Assessment recommendations, and File Integrity Monitoring (FIM).

## Windows machine support

The following table shows feature support for Windows machines in Azure, Azure Arc, and other clouds.

| **Feature** | **Azure VMs** **[Virtual Machine Scale Sets (Flexible orchestration)](/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-orchestration-modes#scale-sets-with-flexible-orchestration)**^1^ | **Azure Arc-enabled servers**(including Azure VMware solution) | **Defender for Servers required** |
| --- | --- | --- | --- |
| [Defender for Endpoint sensor support](integration-defender-for-endpoint) | ✔ Available on: Windows Server 2025, 2022, 2019, 2016, 2012 R2, 2008 R2 SP1 | ✔ | Yes |
| [Virtual machine behavioral analytics (and security alerts)](alerts-reference) | ✔ | ✔ | Yes |
| [Fileless security alerts](alerts-windows-machines) | ✔ | ✔ | Yes |
| [Network-based security alerts](other-threat-protections#network-layer) | ✔ | - | Yes |
| [Just-in-time VM access](just-in-time-access-usage) | ✔ | - | Yes |
| [File Integrity Monitoring](file-integrity-monitoring-overview) | ✔ | ✔ | Yes |
| [Regulatory compliance dashboard & reports](regulatory-compliance-dashboard) | ✔ | ✔ | Yes |
| [Docker host hardening](harden-docker-hosts) | - | - | Yes |
| [Missing OS patches assessment](apply-security-baseline) | ✔ | ✔ | Azure: YesAzure Arc-enabled: Yes |
| Security misconfigurations assessment | ✔ | ✔ | Azure: NoAzure Arc-enabled: Yes |
| [Endpoint protection assessment](supported-machines-endpoint-solutions-clouds-servers#supported-endpoint-protection-solutions) | ✔ | ✔ | Azure: NoAzure Arc-enabled: Yes |
| Disk encryption assessment | ✔[supported scenarios](/en-us/azure/virtual-machines/windows/disk-encryption-windows) | - | No |
| Non-Microsoft vulnerability assessment Bring Your Own License (BYOL) | ✔ | - | No |
| [Network security assessment](protect-network-resources) | ✔ | - | No |
| [System updates and patches](enable-periodic-system-updates) | ✔ | ✔ | Yes (Plan 2) |

1: Currently, VM [Scale Sets with Uniform Orchestration](/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-orchestration-modes#scale-sets-with-uniform-orchestration) have partial feature coverage. The main supported capabilities include agentless detections, such as Network Layer Alerts, Domain Name System (DNS) alerts, and control plane alerts.

## Linux machine support

The following table shows feature support for Linux machines in Azure, Azure Arc, and other clouds.

| **Feature** | **Azure VMs** **[Virtual Machine Scale Sets (Flexible orchestration)](/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-orchestration-modes#scale-sets-with-flexible-orchestration)**^1^ | **Azure Arc-enabled machines** | **Defender for Servers required** |
| --- | --- | --- | --- |
| [Defender for Endpoint sensor support](integration-defender-for-endpoint) | ✔  ([supported versions](/en-us/microsoft-365/security/defender-endpoint/microsoft-defender-endpoint-linux)) | ✔ | Yes |
| [Virtual machine behavioral analytics (and security alerts)](azure-defender) | ✔ Supported versions | ✔ | Yes |
| [Fileless security alerts](alerts-windows-machines) | - | - | Yes |
| [Network-based security alerts](other-threat-protections#network-layer) | ✔ | - | Yes |
| [Just-in-time VM access](just-in-time-access-usage) | ✔ | - | Yes |
| [File Integrity Monitoring](file-integrity-monitoring-overview) | ✔ | ✔ | Yes |
| [Regulatory compliance dashboard & reports](regulatory-compliance-dashboard) | ✔ | ✔ | Yes |
| [Docker host hardening](harden-docker-hosts) | ✔ | ✔ | Yes |
| [Missing OS patches assessment](apply-security-baseline) | ✔ | ✔ | Azure: YesAzure Arc-enabled: Yes |
| Security misconfigurations assessment | ✔ | ✔ | Azure: NoAzure Arc-enabled: Yes |
| [Endpoint protection assessment](supported-machines-endpoint-solutions-clouds-servers#supported-endpoint-protection-solutions) | - | - | No |
| Disk encryption assessment | ✔[supported scenarios](/en-us/azure/virtual-machines/windows/disk-encryption-windows) | - | No |
| Non-Microsoft vulnerability assessment (BYOL) | ✔ | - | No |
| [Network security assessment](protect-network-resources) | ✔ | - | No |
| [System updates and patches](enable-periodic-system-updates) | ✔ | ✔ | Yes (Plan 2) |

1: Currently, VM [Scale Sets with Uniform Orchestration](/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-orchestration-modes#scale-sets-with-uniform-orchestration) have partial feature coverage. The main supported capabilities include agentless detections, such as Network Layer Alerts, DNS alerts, and control plane alerts.

## Multicloud machines

The following table shows feature support for AWS and GCP machines.

| **Feature** | **Availability in AWS** | **Availability in GCP** |
| --- | --- | --- |
| [Defender for Endpoint sensor support](integration-defender-for-endpoint) | ✔ | ✔ |
| [Virtual machine behavioral analytics (and security alerts)](alerts-reference) | ✔ | ✔ |
| Control plane security alerts | - | - |
| [Fileless security alerts](alerts-windows-machines) | ✔ | ✔ |
| [Network-based security alerts](other-threat-protections#network-layer) | - | - |
| [Just-in-time VM access](just-in-time-access-usage) | ✔ | - |
| [File Integrity Monitoring](file-integrity-monitoring-overview) | ✔ | ✔ |
| [Regulatory compliance dashboard & reports](regulatory-compliance-dashboard) | ✔ | ✔ |
| [Docker host hardening](harden-docker-hosts) | ✔ | ✔ |
| [Missing OS patches assessment](apply-security-baseline) | ✔ | ✔ |
| Security misconfigurations assessment | ✔ | ✔ |
| [Endpoint protection assessment](supported-machines-endpoint-solutions-clouds-servers#supported-endpoint-protection-solutions) | ✔ | ✔ |
| Disk encryption assessment | ✔for [supported scenarios](/en-us/azure/virtual-machines/windows/disk-encryption-windows) | ✔for [supported scenarios](/en-us/azure/virtual-machines/windows/disk-encryption-windows) |
| Third-party vulnerability assessment | - | - |
| [Network security assessment](protect-network-resources) | - | - |
| [Cloud security explorer](how-to-manage-cloud-security-explorer) | ✔ | - |
| [Agentless secret scanning](secrets-scanning) | ✔ | ✔ |
| [Agentless malware scanning](agentless-malware-scanning) | ✔ | ✔ |
| [Endpoint detection and response](endpoint-detection-response) | ✔ | ✔ |
| [System updates and patches](enable-periodic-system-updates) | ✔  (With Azure Arc) | ✔ (With Azure Arc) |