---
title: What's New in Defender for Cloud Features - Microsoft Defender for Cloud | Microsoft Learn
description: Learn about new, updated, and deprecated features in Microsoft Defender for Cloud, including preview releases, general availability updates, and upcoming changes.
canonicalUrl: https://learn.microsoft.com/en-us/azure/defender-for-cloud/release-notes
platformId: 8e52c7f4-0513-cf2a-2a7e-e8b7c4b9b436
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
ms.topic: overview
ms.custom: references_regions, msecd-doc-authoring-1034
ms.date: 2026-12-23T00:00:00Z
ai-usage: ai-assisted
document_id: 0cdaa215-1c9d-088d-65a0-67efec1dc3b9
document_version_independent_id: d0259860-396b-ad91-513a-9468671000bb
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud/release-notes.md
site_name: Docs
depot_name: Learn.defender-for-cloud
schema: Conceptual
toc_rel: toc.json
feedback_system: None
asset_id: defender-for-cloud/release-notes
moniker_range_name: ''
source_path: defender-for-cloud/release-notes.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud/release-notes.md
---

# What's New in Defender for Cloud Features - Microsoft Defender for Cloud

This article summarizes what's new in Microsoft Defender for Cloud. It includes information about new features in preview or in general availability (GA), feature updates, upcoming feature plans, and deprecated functionality.

- This page is updated frequently with the latest updates in Defender for Cloud.
- Find the latest information about security recommendations and alerts in [What's new in recommendations and alerts](release-notes-recommendations-alerts).
- If you're looking for items older than six months, you can find them in the [What's new archive](release-notes-archive).

Tip

Get notified when this page is updated by copying and pasting the following URL into your feed reader:

`https://aka.ms/mdc/rss`

## December 2026

| Date | Category | Update |
| --- | --- | --- |
| December 23, 2026 | Upcoming deprecation | Defender for SQL on Machines protection based on Microsoft Monitoring Agent (MMA) retirement |

### Defender for SQL on Machines protection based on Microsoft Monitoring Agent (MMA) retirement

December 23, 2026

On **February 23, 2027**, MMA-based protection retires only for the Defender for SQL on Machines plan in Azure Public and Azure Government clouds.

If your non-Azure SQL Server instances are protected through MMA, connect each affected machine to Azure Arc before that date to keep protection. Otherwise, protection and billing under this plan stop for those instances. You can restore protection later by completing the migration.

Before you migrate, note that pricing changes from per vCore to per instance, which might change your [bill](https://azure.microsoft.com/pricing/details/defender-for-cloud/).

[Identify affected instances](identify-sql-servers-protected-by-monitor-agent), then [connect each machine to Azure Arc](/en-us/azure/azure-arc/servers/quick-enable-hybrid-vm) or [onboard at scale](/en-us/azure/azure-arc/servers/onboard-service-principal). If you use a different subscription from the one that hosts your Log Analytics workspace, make sure Defender for SQL Servers on Machines is enabled there. [Verify protection for each instance](verify-machine-protection).

## November 2026

| Date | Category | Update |
| --- | --- | --- |
| November 4, 2026 | Update | Arc proxy support for Defender for SQL Servers on Machines |

### Arc proxy support for Defender for SQL Servers on Machines

November 4, 2026

Defender for SQL Servers on Machines now supports Azure Arc SQL Server instances with Arc proxy enabled, starting with Defender for SQL extension version **2.0.3585.403**. Organizations that don't allow direct internet access from their machines can tunnel outbound communication through Arc proxy and use all Defender for SQL Servers on Machines features.

Arc proxy is an optional setting and isn't required for Defender for SQL Servers on Machines to operate if the networking prereqs are met. Learn more about [Defender for SQL on machines prerequisites](defender-for-sql-usage#prerequisites).

Version **2.0.3585.403** is available for manual update. Automatic rollout hasn't started, giving customers time to review affected resources and prepare for expanded protection coverage.

Extending protection coverage might add billable resources and affect costs. Review [potentially affected resources](defender-for-sql-usage#identify-arc-proxy-enabled-machines) and [disable Defender for SQL Servers on Machines](disable-sql-on-machines#disable-defender-for-sql-servers-on-machines-at-the-resource-level) for resources you choose to exclude from this coverage expansion.

To update the extension on an Azure Arc-enabled server or Azure virtual machine, see [Update the Defender for SQL extension manually](update-defender-for-sql-extension).

## October 2026

| Date | Category | Update |
| --- | --- | --- |
| October 28, 2026 | Public preview | Posture policies and recommendation exemptions available in Microsoft Defender |
| October 20, 2026 | Public preview | Expanded server onboarding experience |
| October 20, 2026 | Public preview | Cloud security plan management in the Defender portal |
| October 6, 2026 | Public preview | New Defender server security experience |
| October 5, 2026 | GA | KSPM misconfiguration recommendations moving to controller-level scope |
| October 5, 2026 | GA | On-demand malware scanning now supports scanning specific blobs, files, containers, and file shares |

### Posture policies and recommendation exemptions available in Microsoft Defender

October 28, 2026

Posture policies and recommendation exemptions are now available in public preview in the Microsoft Defender portal for Azure environments.

With these new capabilities, you can:

- Gain visibility into your security posture through evaluations of Azure resources against the Microsoft Defender for Cloud baseline policy.
- Customize posture evaluations to align with your business, compliance, and operational requirements by creating and managing your own posture policies.
- Manage accepted risks at scale with centralized exemption management and lifecycle tracking.

For more information, see [Exempt resources from recommendations](exempt-resource?pivots=defender-portal) and [Security policies in Defender for Cloud](security-policy-concept?pivots=defender-portal).

### Expanded server onboarding experience

October 20, 2026

The new Defender server security experience expands to include onboarding guidance for Azure and on-premises servers, building on the investigation and access management capabilities released on October 6.

With this update, you can:

- Onboard [supported Azure virtual machines running server operating systems](support-matrix-defender-for-servers#operating-system-eligibility-for-mde-provisioning) and Azure Arc-enabled servers automatically through Defender for Servers.
- Choose a supported deployment method to onboard Windows and Linux servers manually to Defender for Endpoint.
- Connect on-premises servers to Defender for Servers by using Azure Arc or Direct onboarding.
- Verify server onboarding and review available offboarding methods.

Servers already running Defender for Endpoint don't require reinstallation or migration to maintain their existing protection.

For more information, see:

- [Onboard servers to Microsoft Defender](/en-us/defender-endpoint/onboard-server).
- [Connect on-premises servers to Defender for Servers](/en-us/azure/defender-for-cloud/quickstart-onboard-machines).
- [Use Direct onboarding for on-premises servers](/en-us/azure/defender-for-cloud/onboard-machines-with-defender-for-endpoint).
- [Offboard servers from Microsoft Defender](/en-us/defender-endpoint/offboard-machines#offboard-servers).

### Cloud security plan management in the Defender portal

October 20, 2026

Cloud security plan management is scheduled to become available in public preview in the Microsoft Defender portal for Azure commercial environments on October 20, 2026.

With this experience, you can:

- Connect Azure subscriptions and management groups to cloud security in the Defender portal.
- Enable and manage cloud security plans globally across connected environments or configure plans for selected management groups and subscriptions.
- Estimate and track Cloud security costs, including cost under the new billing model, where usage is measured in Defender Workload Units (DWUs).
- Start a 30-day free trial for eligible cloud security plans when enabling plans.

When plan management moves to the Defender portal, plan configuration will be managed in the Defender portal and become view-only in the Azure portal. Migrated subscriptions will use DWU-based billing.

For more information, see [Microsoft Defender for Cloud in the Microsoft Defender portal](defender-portal/defender-for-cloud-defender-portal).

### New Defender server security experience

October 6, 2026

The new Defender server security experience brings together cloud and endpoint data from Microsoft Defender for Endpoint and Defender for Servers.

In the Microsoft Defender portal, you can:

- Review the new server asset page with combined cloud and endpoint details.
- Investigate servers across alerts, incidents, and the attack graph.
- Use **Go hunt** to investigate related events.
- Manage access with role-based access control (RBAC), server device groups, and cloud scopes.

In Microsoft Defender for Cloud in the Azure portal, you can:

- [Automatically offboard servers](/en-us/defender-endpoint/offboard-machines) from Defender for Endpoint by turning off Defender for Servers plan for the subscription.

Learn more about [the new Defender server security experience](/en-us/defender-endpoint/azure-server-integration).

### KSPM misconfiguration recommendations moving to controller-level scope (GA)

October 5, 2026

Kubernetes security posture management (KSPM) misconfiguration recommendations are being updated to align their resource scope with Kubernetes workload controllers. Previously, recommendations appeared at the individual running container instance level. They will now appear at the container deployment or top-level controller scope, such as Deployment or StatefulSet. As a result, you might see changes to affected recommendations and their Secure Score impact.

Learn more about [container security recommendations](recommendations-reference-container).

### On-demand malware scanning now supports scanning specific blobs, files, containers, and file shares (GA)

October 5, 2026

On-demand malware scanning in Microsoft Defender for Storage now supports targeted scanning of specific items. Instead of scanning an entire storage account, you can scope scans to a single blob or file, a specific container or file share, or all objects matching a path prefix.

You can use filters in the REST API request body to specify which items to scan. When no filters are provided, the scan covers the entire storage account.

Learn more about [on-demand malware scanning](on-demand-malware-scanning).

## September 2026

| Date | Category | Update |
| --- | --- | --- |
| Sep 30, 2026 | Upcoming update | Upcoming billing updates for Defender for Servers |
| September 29, 2026 | GA | Enhanced agent for Defender for SQL Servers on Machines is fully available in Azure Government cloud |
| September 3, 2026 | GA | AWS GuardDuty coverage status is now shown on the S3 asset page |
| September 3, 2026 | GA | General availability of Defender for Cosmos DB in Azure Government cloud |

### Upcoming billing updates for Defender for Servers

September 30, 2026

Effective November 1, 2026, Microsoft Defender for Servers introduces two related updates:

- **Billing policy update:**Productivity and desktop client devices, such as Windows 10 and Windows 11 PCs, are no longer billed as servers. For more information, see the Billing Policy Update Details section.
    - **Affected plan:** Defender for Servers Plan 1.
- **Billable Server identification mechanism update:**Defender for Servers is updating how it identifies protected servers for billing at a more granular level across environments. This may change the billed server count reflected on your bill based on your usage and configuration. For more information, see the Billable Server Identification Mechanism Update section.
    - **Affected plans:** Defender for Servers Plan 1 and Plan 2.

This section helps you understand both updates so you can anticipate how your devices are classified and billed after the updates take effect.

#### Prerequisites

- Defender for Servers Plan 1 or Plan 2 enabled.

#### Billing Policy Update Details

This update applies to Defender for Servers Plan 1 only.

##### Understand how devices are classified and billed

Microsoft Defender uses operating-system and device information to classify devices for licensing and billing. Classification doesn't depend on where a device is hosted, whether it's physical or virtual, or how you use it.

The following examples aren't exhaustive and don't confirm product support or licensing eligibility. Classification depends on device information, not the OS or distribution name alone.

| OS family | Desktop, workstation, or mobile examples | Server examples and classification signals |
| --- | --- | --- |
| Windows | Windows 11; Windows 10; Windows 8.1; Windows 7; Windows Enterprise multi-session / Windows Virtual Desktop (WVD); Windows 10 IoT Enterprise | Windows Server 2025, 2022, 2019, 2016, and 2012 R2; Server Core; Datacenter; Azure Stack HCI; Windows Server image or SKU information |
| Linux and other non-Windows systems | Ubuntu Desktop; Fedora / Fedora Workstation; SLED; Kali; Mint; Pop!\_OS; KDE neon; elementary OS; Tuxedo OS | Ubuntu Server; RHEL; Debian; CentOS; SLES / SUSE; Mariner; Oracle Linux; Amazon Linux; Rocky Linux; AlmaLinux; Photon OS; Flatcar; COS; PAN-OS; Gaia |
| Other desktop and mobile systems | macOS; iOS; Android | None listed |

If the available information doesn't clearly identify a device as a desktop or workstation, it will be classified as a server for billing purposes.

##### Licensing routes

- **Desktop, workstation, and mobile devices:** Licensed through Defender for Endpoint, where supported.
- **Servers:** Covered through Defender for Servers, billed per server-hour, or standalone Defender for Endpoint for Servers, licensed per device.

##### Defender for Servers Plan 1 billing rules

When Plan 1 is enabled, billing depends on the server's operating system:

| Server operating system | Billing rule when Plan 1 is enabled |
| --- | --- |
| Windows | Windows servers in a connected environment, such as an Azure subscription, AWS accounts, or GCP projects and other supported environments, are billed because they receive built-in Plan 1 Windows Server protection without requiring you to manually deploy or manage the Microsoft Defender for Endpoint agent. |
| Linux and other non-Windows | Linux and other non-Windows servers in a connected environment, such as Azure subscriptions, AWS accounts, or GCP projects and other supported environments, don't get built-in Plan 1 protection and are billed only when the Defender for Endpoint agent is deployed, because the applicable Defender for Servers Plan 1 capabilities depend on it. |

#### Defender for Servers: Changes to automatic provisioning following the new billing policy

Important

Following the November 2026 billing policy update, Defender for Servers no longer automatically onboards Windows workstation operating systems, including Azure Virtual Desktop (AVD) workstation scenarios. The change applies to Plan 1 and Plan 2.

**What changes:**

- **Existing installations:** Windows workstations already onboarded to Microsoft Defender for Endpoint remain onboarded. Verify that they have appropriate workstation licensing.
- **New installations:** Windows workstations aren't automatically onboarded through Defender for Servers. Use [Windows client onboarding](/en-us/defender-endpoint/onboard-client) and appropriate workstation licensing. For non-persistent virtual desktops, follow the [VDI onboarding guidance](/en-us/defender-endpoint/configure-endpoints-vdi).

**Applicability:**

- This change applies to Defender for Servers Plan 1 and Plan 2.

**Scenarios to review:**

- AVD environments that recreate virtual machines during patching or maintenance.
- Environments that add machines during scaling operations.
- Automated deployments that rely on Defender for Servers to onboard Windows workstation operating systems.

**Recommended customer actions:**

- Review provisioning and maintenance workflows that create or recreate Windows workstation machines.
- Use a supported [Windows client onboarding method](/en-us/defender-endpoint/onboard-client) and appropriate workstation licensing. For non-persistent virtual desktops, follow the [VDI onboarding guidance](/en-us/defender-endpoint/configure-endpoints-vdi).
- Validate successful Defender for Endpoint onboarding and device compliance after provisioning and before expanding deployments.
- Review monitoring and compliance policies to detect onboarding failures before they affect users.

For detailed guidance, see [Workstation operating systems](tutorial-enable-servers-plan#workstation-operating-systems).

#### Billable Server Identification Mechanism Update

This update applies to both Defender for Servers Plan 1 and Plan 2.

Defender for Server service will check for online machines multiple times per hour up from once per hour, and count each deployed machine separately, including machines created from a golden image that share an Azure Arc ID.

### Enhanced agent for Defender for SQL Servers on Machines is fully available in Azure Government cloud

September 29, 2026

In Azure Government cloud, the Defender for SQL Servers on Machines plan in Microsoft Defender for Cloud protects SQL Server instances running on Azure virtual machines and on Azure Arc-enabled machines connected to that cloud.

The enhanced agent is now fully available for both resource-level and subscription-level enablement, providing the same onboarding and configuration experience as in Azure commercial cloud. The enhanced agent eliminates the need to deploy the Azure Monitor Agent (AMA) and instead uses the existing SQL infrastructure. This solution simplifies onboarding and improves protection coverage.

**Required customer actions:**

1. [Update the Defender for SQL Servers on Machines plan configuration](update-sql-machine-configuration): Customers who previously enabled the plan should follow these instructions to update their configuration for automatic registration.
2. [Verify SQL Server instance protection status](verify-machine-protection-gov): After enabling the plan, verify that your SQL Server instances are protected. To resolve deployment issues, see [Troubleshoot Defender for SQL Servers on Machines](troubleshoot-sql-machines-guide).

Note

After the agent upgrade, your bill might increase if the enhanced agent protects additional SQL Server instances under your enabled Defender for SQL Servers on Machines plan. For billing information, review the [Defender for Cloud pricing page](https://azure.microsoft.com/pricing/details/defender-for-cloud/).

### AWS GuardDuty coverage status is now shown on the S3 asset page

September 3, 2026

Microsoft Defender for Cloud now shows Amazon GuardDuty coverage status for AWS S3 buckets, in the **Cloud security details** section of the S3 asset page.

Two statuses are shown for each bucket, each as **Enabled** or **Disabled**:

- GuardDuty Extended Threat Detection
- GuardDuty Malware Protection

The two are enabled independently in AWS, so a bucket can have one on and the other off.

If you protect AWS storage with GuardDuty, you can now see which S3 buckets are covered without leaving the Defender portal or signing in to the AWS console.

### General availability of Defender for Cosmos DB in Azure Government cloud

September 3, 2026

With this general availability announcement, the Defender for Cosmos DB plan in Azure Government cloud now aligns with the commercial cloud offering in feature coverage and runtime protection capabilities.

For more information about Microsoft Defender for Cosmos DB, see [Overview of Microsoft Defender for Cosmos DB](/en-us/azure/defender-for-cloud/concept-defender-for-cosmos).

For more information about feature and cloud availability, see [Support matrix for Defender for Cloud](/en-us/azure/defender-for-cloud/support-matrix-defender-for-cloud).

## August 2026

| Date | Category | Update |
| --- | --- | --- |
| August 21, 2026 | Update | Update to CVE details data consumption in Azure Resource Graph |
| August 17, 2026 | Upcoming deprecation | Classic Defender for SQL APIs retirement |
| August 6, 2026 | Public preview | On-demand malware scanning now supports scanning specific blobs, files, containers, and file shares |
| August 6, 2026 | CIEM Updates | Breaking change: Unused actions no longer included in AWS and GCP overprovisioned identity assessments |

### Update to CVE details data consumption in Azure Resource Graph

August 21, 2026

Microsoft Defender for Cloud has updated how vulnerability assessment CVE details are consumed in Azure Resource Graph. CVE information remains available, but detailed CVE properties are now consumed through the `microsoft.security/cvedetails` resource type to improve query performance, scalability, and support for larger data sets.

Customers who use existing API or Azure Resource Graph queries that read CVE details from vulnerability assessment records should update those queries to consume CVE details from the updated Azure Resource Graph resource. Queries that aren't updated might not return the expected detailed CVE properties.

For migration guidance and sample queries, see [Remediate machine vulnerabilities](remediate-vulnerability-findings-vm#export-the-results).

### Classic Defender for SQL APIs retirement

August 17, 2026

The classic Defender for SQL APIs for Vulnerability Assessment and Advanced Threat Protection will be retired on **August 16, 2027**.

If you use these APIs, migrate to the supported configuration model and update any dependent scripts or automation before the retirement date.

For migration guidance, see [Prepare for the retirement of classic Defender for SQL APIs](migrate-classic-defender-for-sql-apis).

### On-demand malware scanning now supports scanning specific blobs, files, containers, and file shares

August 6, 2026

On-demand malware scanning in Microsoft Defender for Storage now supports targeted scanning of specific items. Instead of scanning an entire storage account, you can scope scans to a single blob or file, a specific container or file share, or all objects matching a path prefix.

You can use filters in the REST API request body to specify which items to scan. When no filters are provided, the scan covers the entire storage account.

Learn more about [on-demand malware scanning](on-demand-malware-scanning).

### Breaking change: Unused actions no longer included in AWS and GCP overprovisioned identity assessments

August 6, 2026

To improve the performance and scalability of overprovisioned identity recommendation generation, Microsoft Defender for Cloud will no longer use the **unused actions** when computing overprovisioned identity assessments for **AWS and GCP** environments.

As a result of this change:

- The **Unused actions** list will no longer be displayed as part of overprovisioned identity recommendations for AWS and GCP identities.
- Any workflows or processes that rely on the Unused actions list within Defender for Cloud CIEM will no longer be available for AWS and GCP recommendations.

**Recommended action:**

If you need to validate whether permissions have been used or remain unused, use the native tools and documentation provided by your cloud provider:

- **AWS**: Review IAM access activity and last accessed information in AWS Identity and Access Management (IAM).
- **Google Cloud**: Review IAM usage and access insights through Google Cloud IAM tools and Cloud Asset Inventory.

These permission usage signals are owned and maintained by the respective cloud providers. Defender for Cloud no longer retrieves or presents this information as part of AWS and GCP overprovisioned identity assessments.

For more information, see [Enable cloud infrastructure entitlement management (CIEM)](/en-us/azure/defender-for-cloud/enable-permissions-management)

## July 2026

| Date | Category | Update |
| --- | --- | --- |
| July 31, 2026 | Deprecation | Deprecation completed: Legacy grouped recommendations removed from Azure portal |
| July 26, 2026 | GA | Database-level recommendations for SQL Vulnerability Assessment (GA) |
| July 5, 2026 | Deprecation | Plan enablement API now blocks onboarding to five deprecated Defender plans |
| July 1, 2026 | GA | New container security capabilities are now generally available |
| July 1, 2026 | GA | Kubernetes misconfiguration enforcement in Defender for Containers is now generally available |
| July 1, 2026 | GA | Discovery and posture for serverless container workloads is now generally available |

### Deprecation completed: Legacy grouped recommendations removed from Azure portal

July 31, 2026

Retirement of legacy grouped recommendations (sub-assessments) has started. Customers can no longer access the deprecated data through the API. The Azure portal and Azure Resource Graph might take a few days to reflect the change. Individual recommendations replace the legacy grouped recommendations, as announced in May 2026. Customers who previously relied on grouped recommendations should validate existing automation, reporting, governance workflows, and queries, and migrate any remaining disable rules to exemptions. For more information, see [Transition from grouped to individual recommendations](transition-grouped-individual-recommendations)

### Database-level recommendations for SQL Vulnerability Assessment (GA)

July 26, 2026

The SQL vulnerability assessment recommendations created as part of the transition from grouped to individual recommendations are now generally available. Each SQL vulnerability assessment rule is surfaced as its own recommendation, reported directly on the affected SQL database resource. For a deeper explanation of this change, see [Transition from grouped to individual recommendations](transition-grouped-individual-recommendations#microsoft-defender-for-databases). For the mapping between the SQL VA rule ID and the new recommendations' GUID, see [SQL vulnerability assessment rules and recommendations mapping](sql-azure-vulnerability-assessment-rules).

These recommendations affect the risk-based **Cloud Score**. They don't affect the classic **Secure Score**.

If you're new to SQL Vulnerability Assessment, it scans your databases against Microsoft security best practices and common regulatory requirements, then reports each check as a recommendation on the scanned database. An unhealthy result flags a deviation from a best practice, which might be an unintended misconfiguration or a configuration that's intentional and acceptable for your environment, so review each finding in context before you act. You have three ways to remediate a finding:

- **Fix the misconfiguration**: apply the remediation steps or run the provided remediation script to bring the resource back to the recommended configuration.
- **Approve it as a baseline**: if the current state is by design, add the result to the baseline. Baselines are set per rule and per resource, so the finding is then reported as passed until a future scan detects a deviation.
- **Exempt the recommendation**: if the check isn't relevant to your organization, create an exemption at the subscription or management group level so it no longer affects your score or compliance for that scope.

For the full walkthrough, see [Ways to remediate a finding](sql-azure-vulnerability-assessment-find?tabs=database-level#ways-to-remediate-a-finding).

### Plan enablement API now blocks onboarding to five deprecated Defender plans

July 5, 2026

Effective immediately, onboarding is blocked through the plan-enablement API for five deprecated Microsoft Defender for Cloud pricing plans. This update aligns with Microsoft deprecation policy and matches existing portal behavior, where these plans are already blocked in the UI.

This update applies to new enablement only. Existing subscriptions on these plans continue to receive product access, value, and billing with no immediate change to their current experience.

Important

If you have existing scripts or automations that call the plan-enablement API for these deprecated plans, update those workflows to use supported plans before enforcement reaches your environment. Calls that try to enable deprecated plans can fail after the block is in effect.

| Deprecated plan | Migration path |
| --- | --- |
| Microsoft Defender for Azure Kubernetes Service | Defender for Containers |
| Microsoft Defender for Azure Container Registry | Defender for Containers |
| Microsoft Defender for Key Vault | Fixed pricing model |
| Microsoft Defender for DNS | Defender for Servers |
| Microsoft Defender for Azure Resource Manager | Fixed pricing model |

No official retirement date has been announced for these plans. Customers are encouraged to migrate to the recommended plans.

### New container security capabilities are now generally available

July 1, 2026

The following container security capabilities in Microsoft Defender for Cloud are now generally available:

- **Container-level misconfiguration recommendations for Kubernetes**: Agentless, container-level KSPM recommendations in Defender CSPM that assess individual containers rather than entire clusters. The following cluster-level recommendations are now deprecated: HostPath volume mount restrictions, allowed ports enforcement, host networking/ports restrictions, CAP\_SYS\_ADMIN capability restrictions, and AppArmor profile restrictions. Learn more about [container security recommendations](recommendations-reference-container).
- **Upgrade Azure Kubernetes Service Version recommendation**: Actionable recommendation to remediate vulnerabilities in AKS-managed system pods by identifying the minimum AKS version upgrade required. Learn more about [reviewing and remediating Kubernetes node vulnerabilities](kubernetes-nodes-va) and [security recommendations for containers](recommendations-reference-container).
- **Vulnerability assessment for runtime-discovered container images on EKS and GKE**: Extends vulnerability assessment to runtime-discovered images on Amazon EKS and Google GKE, providing unified coverage across Azure, AWS, and GCP. Learn more about [vulnerability assessment for containers](view-and-remediate-vulnerabilities-containers).
- **Kubernetes node vulnerability assessment for EKS and GKE**: Extends Kubernetes node (host) vulnerability assessment to EKS and GKE, bringing parity with the existing AKS capability. Learn more about [Kubernetes node vulnerability assessment](kubernetes-nodes-va).
- **Scanning support for Docker Hardened container images**: Extends vulnerability scanning coverage to Docker Hardened container images. For all supported distributions, see [Registries and images support for vulnerability assessment](support-matrix-defender-for-containers#registries-and-images-support-for-vulnerability-assessment).

### Kubernetes misconfiguration enforcement in Defender for Containers is now generally available

July 1, 2026

Kubernetes misconfiguration enforcement in Microsoft Defender for Containers is now generally available. This feature evaluates Kubernetes resource configurations at admission time and can audit or block deployments that don't meet Microsoft security best-practice rules.

With this release, Kubernetes misconfiguration enforcement is available through automatic provisioning.

- **AKS and Azure Arc-enabled Kubernetes**: Enable Defender for Containers with Kubernetes API access.
- **AWS and GCP**: Enable Defender for Containers with Agentless threat protection.

Manual deployment with Helm is still supported.

Learn more about [Kubernetes misconfiguration enforcement](kubernetes-misconfiguration-enforcement).

### Discovery and posture for serverless container workloads is now generally available

July 1, 2026

Discovery and posture for serverless container workloads is now generally available in Microsoft Defender for Cloud.

This capability provides inventory visibility, security recommendations for misconfigurations and vulnerability assessment findings, and attack path analysis for Azure Container Apps, Azure Container Instances, and Amazon Elastic Container Service (ECS) on AWS Fargate.

Learn more about [Discovery and posture for serverless container workloads](posture-for-serverless-containers).

## June 2026

| Date | Category | Update |
| --- | --- | --- |
| June 30, 2026 | Update | Support for additional Azure regions in the UAE geography for Defender for APIs and API security posture management with Defender CSPM |
| June 30, 2026 | GA | General availability of Defender for Key Vault in Azure Government cloud |
| June 30, 2026 | GA | Expanded multicloud security coverage is now generally available |
| June 30, 2026 | GA | Cloud security reporting is now generally available |
| June 18, 2026 | GA | API security posture management for Function Apps and Logic Apps is now generally available |
| June 17, 2026 | Update | Expanded container support for cloud scopes |
| June 9, 2026 | Preview | New multicloud security recommendations now in public preview |
| June 8, 2026 | GA | SQL Vulnerability Assessment Express Configuration is now generally available for Azure SQL Managed Instance and Azure Synapse Analytics workspaces |
| June 4, 2026 | Preview | Discovery and posture for serverless container workloads (Preview) |
| June 3, 2026 | Preview | Kubernetes misconfiguration enforcement in Defender for Containers (preview) |
| June 2, 2026 | Preview | Vulnerability assessment extended to runtime-discovered container images on EKS and GKE (Preview) |
| June 2, 2026 | Preview | Kubernetes node vulnerability assessment extended to EKS and GKE (Preview) |
| June 1, 2026 | GA | General availability of Microsoft Defender for Open-Source Relational Databases on AWS RDS |
| June 1, 2026 | Preview | Container-level misconfiguration recommendations for Kubernetes (Preview) |
| June 1, 2026 | Preview | New actionable recommendation to upgrade AKS for system pod vulnerabilities (Preview) |
| June 1, 2026 | GA | Serverless protection for Azure and AWS is now generally available |

### Support for additional Azure regions in the UAE geography for Defender for APIs and API security posture management with Defender CSPM

June 30, 2026

Microsoft Defender for APIs and API security posture management with Defender CSPM has expanded to provide its capabilities in the following Azure regions:

- UAE North
- UAE Central

Customers who have Azure API Management services in these regions can now use the capabilities offered by Microsoft Defender for APIs and API security posture management with Defender CSPM. API discovery and security posture capabilities in Defender CSPM for Azure Function Apps and Azure Logic Apps have also been expanded to these regions.

Learn more about [Microsoft Defender for APIs](defender-for-apis-introduction) and [API security posture management with Defender CSPM](api-security-posture-overview).

### General availability of Defender for Key Vault in Azure Government cloud

June 30, 2026

With this general availability announcement, the Defender for Key Vault plan in Azure Government cloud now aligns with the commercial cloud offering in feature coverage and runtime protection capabilities.

For more information about Microsoft Defender for Key Vault, see [Overview of Microsoft Defender for Key Vault](/en-us/azure/defender-for-cloud/defender-for-key-vault-introduction).

For more information about feature and cloud availability, see [Support matrix for Defender for Cloud](/en-us/azure/defender-for-cloud/support-matrix-defender-for-cloud).

### Expanded multicloud security coverage is now generally available

June 30, 2026

Microsoft Defender for Cloud's expanded multicloud security coverage is now generally available. This release significantly broadens posture assessment for AWS and GCP environments, adding support for about 90 new resource types and over 200 new security recommendations across data, identity and access, networking, compute, and container categories.

**What's included in this release:**

- Over 200 new security recommendations for AWS and GCP resources are now generally available and contribute to your Cloud secure score.
- Support for about 90 additional AWS and GCP resource types, including services such as Amazon EMR, Amazon Neptune, AWS DMS, AWS DataSync, Amazon FSx, Amazon Kendra, Amazon Keyspaces, Amazon Kinesis, Amazon MQ, Amazon QuickSight, AWS AppFlow, AWS AppSync, AWS CodeBuild, AWS Cognito, AWS Comprehend, and more.

**Cloud secure score impact:**

With GA, these recommendations now affect your Cloud secure score. If you see score changes, they reflect the broader scope of your evaluated AWS and GCP estate — not a degradation of your environment's security. As more resources are assessed, you get more complete visibility and better prioritization of remediation work.

To help you understand what changed and why, the portal includes:

- **"New" tag**: Recommendations introduced in the last 30 days are marked with a **New** tag in the recommendations list, so you can quickly identify recently added findings.
- **Change log**: Select **View updates** on the Cloud secure score card to open a change log entry that explains which new recommendations were added and how they affect your score.
- **Portal banner**: A banner on the Cloud secure score page highlights score changes caused by the expansion and links to the change log for context.

For a full list of new and updated recommendations, see [What's new in recommendations and alerts](release-notes-recommendations-alerts).

To review the complete multicloud recommendation catalog, see the recommendations reference by category:

- [Compute recommendations](recommendations-reference-compute)
- [Container recommendations](recommendations-reference-container)
- [Data recommendations](recommendations-reference-data)
- [Identity and access recommendations](recommendations-reference-identity-access)
- [Networking recommendations](recommendations-reference-networking)

To understand how Cloud secure score is calculated and what affects it, see [Secure score in Defender for Cloud](secure-score-security-controls).

### Cloud security reporting is now generally available

June 30, 2026

Cloud security reporting in Microsoft Defender portal is now generally available. You can create, customize, and share cloud security insights across your organization using built-in and custom reports.

With this release, you can also customize cards when building custom reports, allowing you to tailor the data each card displays to match your specific reporting needs.

Learn more about [cloud security reporting](cloud-security-reporting).

### API security posture management for Function Apps and Logic Apps is now generally available

June 18, 2026

API discovery and security posture management in the Defender cloud security posture management (Defender CSPM) plan for APIs hosted in Azure Function Apps and Azure Logic Apps is now generally available. This capability extends API security posture management in Microsoft Defender for Cloud beyond Azure API Management to your serverless and workflow APIs.

With this release, you can:

- Discover APIs hosted in Function Apps and Logic Apps alongside APIs managed in Azure API Management, with automated onboarding into Defender for Cloud.
- Assess API security recommendations with risk factors, including unauthenticated APIs, APIs exposed to the internet, inactive or dormant APIs, and APIs that permit unencrypted traffic.
- Investigate API risks and attack paths across your environment by using Cloud Security Explorer and attack path analysis.

Learn more about [API security posture management](api-security-posture-overview) and how to [enable API security posture with Defender CSPM](enable-api-security-posture).

### Expanded container support for cloud scopes

June 17, 2026

Microsoft Defender for Cloud has expanded the supported environment primitives for cloud scopes to include additional container-related resources. Cloud scopes now support the following new environment types:

- **K8s namespace**: Organize resources by Kubernetes namespace for granular access control
- **K8s cluster**: Group entire Kubernetes clusters for comprehensive security management
- **Registry (multi cloud)**: Include container registries from multiple cloud providers
- **Repository (multi cloud)**: Manage artifact repositories across different cloud platforms

These additions provide greater flexibility when grouping container and Kubernetes resources, helping you better align cloud scopes with operational boundaries and security requirements across multicloud environments.

Learn more about [cloud scopes](cloud-scopes-unified-rbac).

### New multicloud security recommendations now in public preview

June 9, 2026

More than 60 multicloud security recommendations are now available in public preview. These recommendations add coverage across AWS services including AppFlow, AppStream, AppSync, Athena, Auto Scaling, CodeBuild, Cognito, Comprehend, DMS, DataSync, FSx, Kendra, Keyspaces, Kinesis, MQ, Neptune, and QuickSight.

The new recommendations span data security, identity and access, networking, compute, and container categories, helping you assess encryption, access control, logging, network exposure, backup, and workload hardening scenarios across your multicloud estate.

Additional preview recommendations were added for Amazon MSK and OpenSearch Service (covering TLS enforcement, public access, unauthenticated access, encryption, audit logging, fine-grained access control, VPC access, customer-managed keys, and service update hygiene), along with GCP networking recommendations for App Engine SSL certificate expiration and DNS authorization on Google-managed certificates.

For a full list of available recommendations, see [Security recommendations](security-recommendations).

### SQL Vulnerability Assessment Express Configuration is now generally available for Azure SQL Managed Instance and Azure Synapse Analytics workspaces

June 8, 2026

Defender for SQL Vulnerability Assessment (SQL VA) Express Configuration is now generally available for Azure SQL Managed Instance and Azure Synapse Analytics workspaces. Express Configuration is already generally available for Azure SQL Database, and is now available across supported Azure PaaS SQL resource types at no extra cost.

With Express Configuration, you can enable SQL VA without provisioning or managing a customer-managed storage account. Express Configuration is the recommended enablement mode and provides the same security value as Classic Configuration, including the full set of SQL VA rules, weekly automatic scans, on-demand scans, and baseline management.

A new unified SQL VA REST API provides a consistent management surface across Azure SQL Database, Azure SQL Managed Instance, Azure Synapse Analytics workspaces, and SQL Server on machines, including SQL Server on Azure VMs and Azure Arc-enabled SQL Server.

**Upcoming automatic enablement at the subscription level:**

Over the next month, Defender for Cloud will begin rolling out automatic enablement of SQL VA Express Configuration at the subscription level for subscriptions where Defender for Azure SQL Databases is enabled. SQL VA Express Configuration will be turned on for Azure SQL Managed Instances and Azure Synapse Analytics workspaces that don't have an existing SQL VA configuration. Resources that are already configured with Classic Configuration or Express Configuration are not affected, and existing baselines and scan results are preserved.

Learn more about [SQL vulnerability assessment](sql-azure-vulnerability-assessment-overview) and how to [enable vulnerability assessment](sql-azure-vulnerability-assessment-enable).

### Discovery and posture for serverless container workloads (Preview)

June 4, 2026

Microsoft Defender for Cloud now includes discovery and posture coverage for supported serverless container workloads in preview.

This capability adds inventory visibility, security recommendations for misconfigurations and vulnerability assessment findings, and attack path analysis for Azure Container Apps and Azure Container Instances.

Learn more about [Discovery and posture for serverless container workloads (Preview)](posture-for-serverless-containers).

### Kubernetes misconfiguration enforcement in Defender for Containers (Preview)

June 3, 2026

Kubernetes misconfiguration enforcement is now available in public preview in Microsoft Defender for Containers. This feature extends Kubernetes security from audit to audit or block mode at deployment time, preventing risky Kubernetes deployments before they reach production.

Kubernetes misconfiguration enforcement evaluates Kubernetes resource configurations at admission time and enforces Microsoft Defender security best practice rules, complementing existing post-deployment monitoring with proactive enforcement. After you enable the feature, a default security rule is automatically created in Audit mode. You can configure rules to use Block mode to actively prevent non-compliant deployments.

This feature is available only in commercial clouds. It isn't available in national or sovereign clouds, including US Government, China Government, and other sovereign regions.

For more information, see [Enable gated deployment in Defender for Containers](enablement-guide-runtime-gated).

### Vulnerability assessment extended to runtime-discovered container images on EKS and GKE (Preview)

June 4, 2026

Defender for Cloud now extends vulnerability assessment to runtime-discovered container images on Amazon Elastic Kubernetes Service (EKS) and Google Kubernetes Engine (GKE). Previously, vulnerability assessment covered registry-based images. With this update, images discovered at runtime that weren't previously scanned from a registry are now also assessed, providing additional findings and increased visibility into running workloads.

This capability delivers a unified vulnerability assessment experience across Azure, AWS, and GCP, using the same recommendation model and workflows. To use this feature, you must have AWS or GCP onboarded into Defender for Cloud. As additional image types are being scanned, your bill might increase.

Learn more about [vulnerability assessment for containers](view-and-remediate-vulnerabilities-containers).

### Kubernetes node vulnerability assessment extended to EKS and GKE (Preview)

June 2, 2026

Defender for Cloud now extends Kubernetes node (host) vulnerability assessment to Amazon Elastic Kubernetes Service (EKS) and Google Kubernetes Engine (GKE), bringing parity with the existing Azure Kubernetes Service (AKS) capability.

This feature detects OS-level vulnerabilities in Kubernetes node VMs across EKS and GKE environments. When vulnerabilities are detected, Defender for Cloud surfaces an "Upgrade Kubernetes nodes" recommendation that identifies affected node pools and guides you to upgrade to a patched Kubernetes or node version. As additional image types are being scanned, your bill might increase.

**Key details:**

- Covers Kubernetes host nodes (OS/infrastructure layer), not container workloads.
- Provides consistent visibility and unified remediation guidance across Azure, AWS, and GCP.

Requires AWS or GCP onboarded into Defender for Cloud with agentless scanning enabled.

Learn more about [Kubernetes node vulnerability assessment](kubernetes-nodes-va).

### General availability of Microsoft Defender for Open-Source Relational Databases on AWS RDS

June 1, 2026

Microsoft Defender for Open-Source Relational Databases is now generally available for Amazon Web Services Relational Database Service (AWS RDS) instances.

As of June 1, 2026, the plan bills for AWS RDS instances that were previously onboarded to the preview version of the feature. Usage starts to appear on your July 2026 bill.

You continue to receive database threat protection and sensitive data discovery for supported open-source relational databases, including Aurora PostgreSQL, Aurora MySQL, PostgreSQL, MySQL, and MariaDB on AWS RDS.

No action is required to maintain protection if you onboarded Open-Source Relational Databases on AWS RDS during the preview. The feature automatically transitioned to general availability.

To opt out and avoid future charges, disable Open-Source Relational Databases on the relevant AWS account.

Learn more about [Microsoft Defender for Open-Source Relational Databases](defender-for-databases-introduction) and how to [manage database protection plans](enable-defender-for-databases-aws).

### Container-level misconfiguration recommendations for Kubernetes (Preview)

June 1, 2026

Defender for Cloud now introduces agentless, container-level Kubernetes Security Posture Management (KSPM) misconfiguration recommendations, replacing the previous cluster-level findings with more granular, actionable insights integrated into Defender CSPM.

The new recommendations assess individual containers rather than entire clusters, covering areas such as CPU/memory limits, trusted registries, privilege escalation, sensitive host namespaces, read-only root filesystem, HTTPS-only access, automounting API credentials, Linux capabilities, privileged containers, and running as root.

**Key details:**

- Container-level and cluster-level recommendations may coexist temporarily during the transition period. Cluster-level recommendations will be deprecated at GA.
- The following cluster-level recommendations are set for deprecation: HostPath volume mount restrictions, allowed ports enforcement, host networking/ports restrictions, CAP\_SYS\_ADMIN capability restrictions, and AppArmor profile restrictions.
- No runtime agent required — uses agentless architecture.
- Includes scale controls for high-volume environments.

Learn more about [container security recommendations](recommendations-reference-container).

### New actionable recommendation to upgrade AKS for system pod vulnerabilities (Preview)

June 01, 2026

Defender for Cloud now provides a new, actionable recommendation, **Upgrade Azure Kubernetes Service Version (preview)** that helps you remediate vulnerabilities in AKS-managed system pods.

This replaces the previous non-actionable recommendation with a resolvable remediation path, helping teams focus on vulnerabilities they can directly remediate while maintaining clear visibility into cluster exposure.

Learn more about [reviewing and remediating Kubernetes node vulnerabilities](kubernetes-nodes-va) and [security recommendations for containers](recommendations-reference-container).

### Serverless protection for Azure and AWS is now generally available

June 1, 2026

Serverless protection for Azure and Amazon Web Services (AWS) is now generally available in Defender for Cloud.

This capability helps you discover serverless resources and assess them for misconfigurations, vulnerabilities, and insecure dependencies across Azure Web Apps, Azure Functions, and AWS Lambda.

Learn more about [What is Serverless protection?](serverless-protection), [Serverless protection recommendations](recommendations-reference-serverless-protection), and [cloud support availability](support-matrix-defender-for-cloud#cloud-support).

## May 2026

| Date | Category | Update |
| --- | --- | --- |
| May 31, 2026 | Preview | Private clusters protection for gated deployment, binary drift detection, and malware detection |
| May 31, 2026 | Preview | Malware detection for EKS and GKE nodes |
| May 26, 2026 | GA | General availability of on-demand malware scanning of Azure Files in Microsoft Defender for Storage |
| May 24, 2026 | Upcoming | Microsoft Defender for Open-Source Relational Databases on AWS RDS will become Generally Available |
| May 20, 2026 | Preview | Cloud security reporting in Microsoft Defender portal (Preview) |
| May 19, 2026 | Preview | Scanning support for Docker Hardened container images (preview) |
| May 18, 2026 | GA | Microsoft Defender Experts for Servers as a managed XDR option |
| May 17, 2026 | Preview | SQL Vulnerability Assessment Express Configuration now available for Azure SQL Managed Instance and Synapse (Preview) |
| May 6, 2026 | GA | Updated Helm installation for Defender for Containers sensor |
| May 5, 2026 | GA | General availability of individual recommendations for Defender for Cloud in Azure portal and Deprecation of legacy grouped recommendations |
| May 5, 2026 | GA | Daily score calculation enhancement for risk-based Cloud secure score |
| May 5, 2026 | GA | General availability of of Defender for Cloud integration into the Defender portal |
| May 3, 2026 | GA | General availability of Microsoft Defender for Cloud and GitHub Advanced Security integration |

### Private clusters protection for gated deployment, binary drift detection, and malware detection (Preview)

May 31, 2026

Private clusters now support the Defender sensor for gated deployment, binary drift detection, and malware detection in preview.

This update extends Defender for Containers coverage to private cluster scenarios where you use the sensor-based features for container protection.

For private cluster installation instructions for the preview path, see [Deploy Defender for Containers to private clusters (Preview)](defender-for-containers-private-clusters).

For feature-level support details, see [access patterns and private cluster support for Defender for Containers features](defender-for-containers-feature-access-patterns).

### Malware detection for EKS and GKE nodes (Preview)

May 31, 2026

Malware detection is now in preview for Amazon Elastic Kubernetes Service (EKS) nodes and Google Kubernetes Engine (GKE) nodes.

This update expands Kubernetes node malware coverage beyond Azure Kubernetes Service (AKS) so you can detect malware in more multicloud environments.

For more information, see [Kubernetes nodes overview](kubernetes-nodes-overview) and [Review and remediate malware alerts for Kubernetes nodes](kubernetes-nodes-malware).

### General availability of on-demand malware scanning of Azure Files in Microsoft Defender for Storage

May 26, 2026

On-demand malware scanning of Azure Files in Microsoft Defender for Storage is now generally available.

This feature extends on-demand malware scanning so you can scan Azure Storage accounts that contain blobs and files.

You can start scans in the Azure portal or by using the REST API. You can also automate scans by using Azure Logic Apps, Azure Automation runbooks, and PowerShell scripts.

Learn more about [on-demand malware scanning](on-demand-malware-scanning).

### Microsoft Defender for Open-Source Relational Databases on AWS RDS will become Generally Available

May 24, 2026

Microsoft Defender for Open-Source Relational Databases will be generally available for Amazon Web Services Relational Database Service (AWS RDS) instances on **June 1, 2026**.

Starting June 1, 2026, the plan will begin billing for AWS RDS instances that are already onboarded to the preview of the feature. Usage will start to appear on your July 2026 bill. You continue to receive database threat protection and sensitive data discovery for supported open-source relational databases, including Aurora PostgreSQL/MySQL, PostgreSQL, MySQL, and MariaDB on AWS RDS.

No action is required to maintain protection if you onboarded Open-Source Relational Databases on AWS RDS in its preview stage as it will automatically transition to the GA state.

To **opt out** and avoid future charges, [disable Open-Source Relational Databases on the relevant AWS account](enable-defender-for-databases-aws#disable-the-plan) before June 1, 2026.

Learn more about [Microsoft Defender for Open-Source Relational Databases](defender-for-databases-introduction) and how to [manage database protection plans](enable-defender-for-databases-aws).

### Cloud security reporting in Microsoft Defender portal (Preview)

May 20, 2026

Microsoft Defender portal now includes integrated cloud security reporting capabilities, enabling you to create, customize, and share security insights across your organization.

With cloud security reporting, you can:

- View built-in reports such as **CNAPP Executive Summary** and **Cloud Posture** that provide predefined views of cloud security data
- Customize existing reports by duplicating and modifying sections, cards, and layout to match your specific needs
- Create custom reports from scratch by defining sections and selecting relevant cards
- Export reports to PDF for sharing with stakeholders and leadership
- Control report access using visibility settings (Private, Tenant-level access, or Public)
- Filter and organize reports by type and visibility

The **CNAPP Executive Summary** report provides a consolidated view of cloud-native application protection platform signals, including threat detection, secure score trends, vulnerability management, security recommendations, investigation & response activity, and regulatory compliance status.

The **Cloud Posture** report offers a centralized view of your overall cloud security posture, helping you assess security risk, track progress over time, and prioritize remediation efforts across environments and workloads.

To access cloud security reports, navigate to the **Reporting** page in the Microsoft Defender portal and select the **Cloud** tab.

Learn more about [Cloud security reporting in Microsoft Defender portal](cloud-security-reporting).

### Scanning support for Docker Hardened container images (preview)

May 19, 2026

Microsoft Defender for Cloud's vulnerability scanner, powered by Microsoft Defender Vulnerability Management, is extending its scanning coverage to Docker Hardened container images, and identify vulnerabilities in Docker Images to validate that they're shipping the most secure builds possible. As additional image types are being scanned, your bill might increase. The rollout of this change will occur gradually over several weeks and requires no user action.

For all supported distributions, see [Registries and images support for vulnerability assessment](support-matrix-defender-for-containers#registries-and-images-support-for-vulnerability-assessment).

### Microsoft Defender Experts for Servers as a managed XDR option

May 18, 2026

Defender for Cloud is now partnered with Microsoft Defender Experts, as a managed extended detection and response (XDR) service for server workloads.

Microsoft analysts and automation work together to detect, prioritize, and respond to threats on machines protected by Defender for Servers Plan 1 or Plan 2 across Azure, Amazon Web Services (AWS), Google Cloud Platform (GCP), and on-premises environments. Defender Experts for Servers is sold separately and includes Defender Experts for Hunting and Ask Defender Experts.

Learn more about [Microsoft Defender Experts for Servers](defender-for-servers-overview#managed-detection-and-response-with-defender-experts-for-servers).

### SQL Vulnerability Assessment Express Configuration now available for Azure SQL Managed Instance and Synapse (Preview)

May 17, 2026

SQL Vulnerability Assessment (VA) Express Configuration is now available in preview for Azure SQL Managed Instance and Azure Synapse Analytics Workspaces. This Microsoft-managed storage tool for vulnerability baselines and scan results extends the same experience already available for Azure SQL Database at no extra cost.

With this release, customers using Azure SQL Managed Instances or Synapse Workspaces can now enable SQL VA without configuring a customer-managed storage account. Express Configuration is the recommended enablement mode and provides the same security value as Classic Configuration (customer-managed storage), with a simplified setup experience.

A new unified REST API provides a consistent management surface for SQL VA across Azure SQL Database, Azure SQL Managed Instance, Synapse Workspaces and SQL on machines (Azure VM and Arc enabled SQL).

Learn more about [SQL vulnerability assessment overview](sql-azure-vulnerability-assessment-overview) and how to [enable vulnerability assessment](sql-azure-vulnerability-assessment-enable).

### Updated Helm installation for Defender for Containers sensor

May 6, 2026

Defender for Containers sensor installation using Helm now uses direct Helm chart deployment instead of installation scripts. The updated flow includes environment-specific Helm commands for Azure Kubernetes Service (AKS), Amazon Elastic Kubernetes Service (EKS), and Google Kubernetes Engine (GKE) clusters.

Learn more about [installing the Defender for Containers sensor by using Helm](deploy-helm).

### General availability of individual recommendations for Defender for Cloud in Azure portal and deprecation of legacy grouped recommendations

May 5, 2026

Individual recommendations for Defender for Cloud that were previously represented as grouped recommendations are now generally available (GA) in the Azure portal.

**Azure portal secure score behavior:**

The classic secure score in the Azure portal is also affected by these individual recommendations. However, you shouldn't expect a material change in the overall score, as the individual recommendations replace their previously grouped equivalents and are designed to keep the score functionally stable.

**Deprecation notice: Legacy grouped recommendations**

Grouped recommendation types are deprecated from the Azure portal and will be removed on July 31, 2026. These recommendations are currently tagged as **Set for deprecation**.

For more information, see [security recommendations](review-security-recommendations) and [transitioning from grouped to individual recommendations](transition-grouped-individual-recommendations).

### Daily score calculation enhancement for risk-based Cloud secure score

May 5, 2026

We've improved how daily Cloud secure score values are calculated to more accurately reflect your posture and the impact of actions taken throughout the day.

Daily scores represent end-of-day snapshots instead of averaged values over the course of the day, providing a more consistent and precise view of the score at each point in time. This helps you better understand score changes and correlate them with changes introduced during the day.

Historical values have been recalculated to align with this definition, so you may notice slight differences when comparing trends across this period.

For more information, see [Cloud secure score](secure-score-security-controls?pivots=defender-portal).

### General availability of Defender for Cloud integration into the Defender portal

May 5, 2026

Microsoft Defender for Cloud is now integrated into the Microsoft Defender portal, unifying cloud security posture management and threat protection in a single experience. This integration provides a centralized view across hybrid and multicloud environments, including Azure, Amazon Web Services (AWS), and Google Cloud Platform (GCP).

**Key capabilities:**

- A unified cloud security dashboard with posture insights, risk-based prioritization, and progress tracking
- A centralized cloud asset inventory with enriched risk, health, and coverage data
- Integrated posture management through Microsoft Security Exposure Management (MSEM), including secure score, recommendations, attack paths, and vulnerabilities
- A risk-based Cloud secure score for more accurate assessment and prioritization, including improved daily secure score calculations. Available only in the Defender portal
- A new recommendation model with individual findings for improved prioritization and governance (these individual recommendations might impact risk-based Cloud secure score calculations, as they now contribute to the score based on their granular, context-aware findings, rather than as part of a grouped recommendation)

Note

Cloud scopes is still in preview.

This integration enables security teams to monitor, prioritize, and respond to risks across their entire environment from a single location.

For more information, see [Defender for Cloud in the Defender portal](defender-portal/defender-for-cloud-defender-portal)

### General availability of Microsoft Defender for Cloud and GitHub Advanced Security integration

May 3, 2026

The native integration between Microsoft Defender for Cloud and GitHub Advanced Security (GHAS) is now generally available. This integration connects runtime security signals from Defender for Cloud with code-level vulnerability management in GHAS, enabling developers and security teams to prioritize and remediate vulnerabilities based on actual production risk.

**Key capabilities:**

- **Runtime context in GitHub**: GHAS alerts are enriched with runtime risk factors from Defender for Cloud, including internet exposure, sensitive data access, and lateral movement potential.
- **AI-powered remediation**: GitHub Copilot Autofix provides validated, ready-to-merge security fixes with multi-fix bundling for efficiency.
- **Security campaigns**: Security teams can trigger targeted GitHub Security Campaigns from Defender for Cloud to mobilize developer teams on prioritized vulnerabilities.
- **Bidirectional sync**: GitHub issue status and ownership changes sync to Defender for Cloud within minutes.

**Prerequisites:**

- Defender Cloud Security Posture Management (DCSPM) plan
- GitHub account with connector configured in Defender for Cloud
- GitHub Advanced Security license on connected repositories

Learn more about [GitHub Advanced Security integration](github-advanced-security-overview) and how to [deploy the integration](github-advanced-security-deploy).

## April 2026

| Date | Category | Update |
| --- | --- | --- |
| April 30, 2026 | GA | Defender for Containers runtime protection on EKS Bottlerocket is now generally available |
| April 30, 2026 | GA | Anti-malware detection and blocking is now generally available |
| April 30, 2026 | GA | DNS Detection for Kubernetes is now generally available |
| April 20, 2026 | GA | General availability of Defender for Storage integration in Azure portal Storage Center |
| April 1, 2026 | GA | General availability of container security capabilities in Azure Government cloud |
| April 1, 2026 | Update | Update to Defender for SQL servers on machines plan for Fairfax customers |

### Defender for Containers runtime protection on EKS Bottlerocket is now generally available

April 30, 2026

Defender for Containers runtime protection now supports AWS Bottlerocket operating systems on Amazon Elastic Kubernetes Service (EKS) in general availability.

Learn more about [Defender for Containers runtime protection](support-matrix-defender-for-containers#runtime-protection-features).

### Anti-malware detection and blocking is now generally available

April 30, 2026

Container runtime anti-malware detection and blocking is now generally available in Defender for Containers for Azure Kubernetes Service (AKS), Amazon Elastic Kubernetes Service (EKS), and Google Kubernetes Engine (GKE).

Anti-malware detection and blocking detects and blocks malware when a container runs an executable that the system identifies as malicious software. You can define anti-malware policies that set conditions for alerts and blocking to distinguish legitimate activity from potential threats.

Learn more about [anti-malware detection and blocking](anti-malware).

### DNS Detection for Kubernetes is now generally available

April 30, 2026

DNS Detection for Kubernetes is now generally available in Defender for Containers for Azure Kubernetes Service (AKS), Amazon Elastic Kubernetes Service (EKS), and Google Kubernetes Engine (GKE).

DNS Detection monitors DNS queries from containerized workloads to detect suspicious activity such as communication with malicious domains and DNS tunneling. The feature requires the Defender sensor deployed via Helm.

Learn more about [DNS Detection availability in Defender for Containers](support-matrix-defender-for-containers#runtime-protection-features).

### General availability of Defender for Storage integration in Azure portal Storage Center

April 20, 2026

This integration brings Defender for Storage insights directly into the native storage management experience. This approach makes it easier for customers to understand and improve their storage security posture at scale.

Customers can now view Defender for Storage threat protection and security posture coverage directly in Storage Center, next to their storage resources.

Storage Center provides a centralized, storage-native view of Defender for Storage protection status. This view helps customers quickly understand:

1. Which storage accounts are protected, partly protected, or not protected
2. Where malware scanning, activity monitoring, and sensitive data discovery are enabled
3. Where security gaps exist across Azure Blob Storage and Azure Files storage

Learn more about [Azure storage](/en-us/azure/storage/blobs/storage-blobs-overview).

### General availability of container security capabilities in Azure Government cloud

April 1, 2026

The service helps U.S. federal and government agencies, including the Department of Defense (DoD) and civilian agencies, secure Kubernetes workloads by providing cloud security posture management, vulnerability assessment, and runtime threat protection for containerized environments.

The Defender for Containers plan in Azure Government cloud now aligns with the commercial cloud offering in feature coverage, including agentless Kubernetes discovery, comprehensive inventory, attack path analysis, enhanced risk hunting, vulnerability assessment, compliance and runtime protection capabilities.

For more information about Microsoft Defender for Containers, see [Overview of Microsoft Defender for Containers](/en-us/azure/defender-for-cloud/defender-for-containers-introduction).

For more information about feature and cloud availability, see [Containers support matrix in Defender for Cloud](/en-us/azure/defender-for-cloud/support-matrix-defender-for-containers).

### Update to Defender for SQL servers on machines plan for Fairfax customers

April 1, 2026

The Defender for SQL Server on machines plan in Microsoft Defender for Cloud protects SQL Server instances hosted on Azure, AWS, GCP, and on-premises machines.

To simplify onboarding and improve protection coverage, we're releasing an enhanced agent solution for Fairfax customers at the end of April. The new solution uses the existing SQL infrastructure, so you no longer need to deploy the Azure Monitor Agent (AMA).

**Required customer actions:**

- [Update Defender for SQL Servers on Machines plan configuration](update-sql-machine-configuration): If you enabled the Defender for SQL Server on machines plan before April 2026, follow these instructions to update your configuration.
- [Verify SQL Server instances protection status](verify-machine-protection): With an estimated starting date of May 2026, you must verify the protection status of your SQL Server instances across your environments. Learn how to [troubleshoot deployment issues for Defender for SQL on machines configuration](troubleshoot-sql-machines-guide).

## March 2026

| Date | Category | Update |
| --- | --- | --- |
| March 31, 2026 | GA | Malware automated remediation in Defender for Storage |
| March 31, 2026 | Update | Support for additional Azure regions for Defender for APIs and API security posture management with Defender CSPM |
| March 30, 2026 | Preview | AI model security for Azure Machine Learning (Preview) |
| March 29, 2026 | Preview | Expanded multicloud coverage for AWS and GCP (Preview) |
| March 22, 2026 | Update | File Integrity Monitoring requires MDE agent version 10.8799+ for legacy Windows machines |
| March 12, 2026 | GA | Kubernetes gated deployment support for AKS Automatic (GA) |
| March 11, 2026 | GA | Severity‑based risk assignment for "Not evaluated" recommendations |
| March 10, 2026 | Preview | Code to runtime enrichment for recommendations |
| March 10, 2026 | Preview | On-demand malware scanning of Azure Files in Microsoft Defender for Storage |
| March 04, 2026 | Deprecation | Deprecation of preview of container and container images vulnerability recommendations |
| March 04, 2026 | Preview | New individual recommendations format in Azure portal (Preview) |

### Automated malware remediation in Defender for Storage

March 31, 2026

Automated malware remediation in Defender for Storage is now generally available.

Defender for Cloud now lets you automatically soft-delete malicious blobs detected during on-upload or on-demand malware scanning. Soft-deleted blobs are quarantined and can be recovered for further investigation.

You can enable or disable automated malware remediation at the subscription or storage account level in Microsoft Defender for Cloud in the Azure portal or through the API.

Learn how to use [built-in automated malware remediation for malicious blobs](defender-for-storage-configure-malware-scan#built-in-automated-malware-remediation-for-malicious-blobs).

### Support for additional Azure regions for Defender for APIs and API security posture management with Defender CSPM

March 31, 2026

Microsoft Defender for APIs and API security posture management with Defender CSPM has expanded to provide its capabilities in the following Azure regions:

- Sweden Central
- Sweden South
- Germany West Central
- Germany North
- Italy North
- France Central
- France South
- Norway East
- Norway West
- Switzerland North
- Switzerland West
- Korea Central
- Korea South
- South Africa North
- South Africa West

Customers who have Azure API Management services in these regions can now use the capabilities offered by Microsoft Defender for APIs and API security posture management with Defender CSPM. API discovery and security posture capabilities in Defender CSPM for Azure Function Apps and Azure Logic Apps have also been expanded to these regions. This feature is still in preview.

Learn more about [Microsoft Defender for APIs](defender-for-apis-introduction) and [API security posture management with Defender CSPM](api-security-posture-overview).

### AI model security for Azure Machine Learning (Preview)

March 30, 2026

Microsoft Defender for Cloud now offers AI model security in preview for Azure Machine Learning registries and workspaces. AI model security helps security teams discover and scan custom AI models for risks before deployment, and review findings in Defender for Cloud.

By using AI model security, you can:

- Discover AI models in Azure Machine Learning registries and workspaces
- Scan supported model artifacts for malware and unsafe operators
- Review security findings and remediate surfaced issues in Defender for Cloud
- Perform CLI-based scanning for CI/CD integrations

Learn more about [AI model security](ai-model-security).

### Expanded multicloud coverage for AWS and GCP (Preview)

March 29, 2026

Microsoft Defender for Cloud expands multicloud posture management with broader native coverage for AWS and GCP. This update adds discovery and posture assessment for additional resource types across compute, databases, storage, analytics, networking, identity, secrets, DevOps, and AI/ML services.

**Asset inventory**: Newly supported AWS and GCP resources are now discovered and visible in the Asset inventory experience.

**Security recommendations**: Approximately 150 new recommendations help identify misconfigurations and posture gaps across the newly supported resources.

Important

- Compliance results may change as new recommendations are evaluated. This reflects expanded coverage, not a regression in security posture.
- Secure score isn't affected by recommendations in preview.
- In the Azure portal, only assets that have security issues detected on them are reflected.
- In the Defender portal, all discovered resources in customers' environments are reflected, even if there are no security issues detected on them.

Learn more about [security recommendations](review-security-recommendations).

### File Integrity Monitoring requires MDE agent version 10.8799+ for legacy Windows machines

Due to a pipeline change in Microsoft Defender for Endpoint (MDE), File Integrity Monitoring now requires the **Defender for Servers Windows client (Microsoft Defender for Endpoint agent) version 10.8799 or above** for proper functionality on legacy Windows machines (downlevel clients).

**Key details:**

- **Affected systems**: Legacy Windows machines (Windows Server 2016, Windows Server 2012 R2, and other downlevel clients)
- **Required version**: Defender for Servers Windows client (MDE agent) 10.8799 or later
- **Impact**: FIM monitoring won't function properly on versions below the minimum requirement

Learn more about [File Integrity Monitoring](file-integrity-monitoring-overview) and how to [enable File Integrity Monitoring](file-integrity-monitoring-enable-defender-endpoint).

### Kubernetes gated deployment support for AKS Automatic (GA)

March 12, 2026

Kubernetes gated deployment is now generally available for AKS Automatic clusters.

To use this capability, install the Defender for Containers sensor by using Helm in the `kube-system` namespace. If the sensor is currently installed through the AKS add-on, the Helm installation script disables the add-on and redeploys the sensor using Helm.

The [Helm installation scripts](deploy-helm) were updated to support deploying the sensor to the `kube-system` namespace on AKS Automatic clusters.

### Severity-based risk assignment for "Not evaluated" recommendations

March 11, 2026

Recommendations that previously appeared as **Not evaluated** will now receive a risk level derived from the recommendation severity. As a result, these recommendations will now be prioritized in the recommendations list based on their assigned risk level.

This change may affect the overall status of recommendations and will also impact Secure Score, as previously recommendations that weren't evaluated are now included in risk calculations.

For customers without Defender CSPM enabled, this update removes the **Not evaluated** risk state and replaces it with severity‑based risk.

To benefit from full contextual, environment-aware risk evaluation, Defender CSPM must be enabled on the subscription.

For more information, see [Security recommendations](security-recommendations).

### Code to runtime enrichment for recommendations (Preview)

March 10, 2026

Microsoft Defender for Cloud now provides Code to runtime capabilities, enabling end-to-end visibility across the software development lifecycle (SDLC). This feature helps security teams trace runtime security issues back to their source code origins and understand the full blast radius of vulnerabilities.

**Key capabilities:**

- **SDLC Chain Visibility**: Track security issues from source code through pipelines, registries, to runtime environments
- **Blast Radius Analysis**: Understand how many assets are affected by a single code change
- **Runtime-to-Source Tracing**: Navigate backwards from runtime recommendations to identify the original source of security issues
- **Actionable Remediation**: Fix issues at the source to prevent recurring regressions rather than addressing only runtime symptoms

Learn more about the [Map container images from code to runtime prerequisites](container-image-mapping). Learn more about [Code to runtime enrichment for recommendations](code-to-runtime-mapping).

### On-demand malware scanning of Azure Files in Microsoft Defender for Storage (Preview)

March 10, 2026

On-demand malware scanning for Azure Files in Microsoft Defender for Storage is now in preview. This preview extends the existing on-demand malware scan feature and lets you scan entire Azure Storage accounts that contain blobs and files.

You can start scans in the Azure portal UI or with the Representational State Transfer (REST) application programming interface (API). You can also automate scans with Azure Logic Apps, Azure Automation playbooks, and PowerShell scripts.

This feature uses Microsoft Defender Antivirus and applies the latest malware definitions for each scan. It also shows an upfront cost estimate in the Azure portal before you start a scan.

For more information, see [On-demand malware scanning](on-demand-malware-scanning).

### Deprecation of preview of container and container images vulnerability recommendations

March 04, 2026

As part of the transition to individual recommendations, Microsoft Defender for Cloud is deprecating existing grouped container vulnerability recommendations. This change enables more granular visibility, prioritization, and governance of container security findings.

Grouped recommendations previously aggregated multiple findings under a single recommendation. These findings are now surfaced as individual recommendations, created per software update, vulnerability, secret, or issue type.

During the transition period, grouped and individual recommendations may appear side by side. Grouped recommendations are on a deprecation path and will be removed in phases.

The following grouped container vulnerability recommendations will be deprecated on April 13, 2026:

#### Container recommendations

- [Preview] Containers running in Azure should have vulnerability findings resolved
- [Preview] Containers running in AWS should have vulnerability findings resolved
- [Preview] Containers running in GCP should have vulnerability findings resolved

#### Container image recommendations

- [Preview] Container images in Azure registry should have vulnerability findings resolved
- [Preview] Container images in AWS registry should have vulnerability findings resolved
- [Preview] Container images in GCP registry should have vulnerability findings resolved

Customers should update any queries, automation, governance rules, or workflows that rely on grouped recommendation keys to use individual recommendations and security categories instead.

When querying individual recommendations, the same logic can be applied across cloud providers by adjusting the `Source` value.

#### Example: Container vulnerability recommendations

The following query allows customers to identify the new individual container vulnerability recommendations for containers running in Azure. To target containers running in AWS or GCP, change the `Source` value to `"AWS"` or `"GCP"`.

```kusto
securityresources
| where type == "microsoft.security/assessments"
| where properties.metadata.recommendationCategory == "SoftwareUpdate"
| where properties.resourceDetails.ResourceType == "K8s-container"
| where properties.resourceDetails.Source == "Azure"
```

#### Example: Container image vulnerability recommendations

The following query allows customers to identify the new individual container image vulnerability recommendations in Azure container registries. To target AWS or GCP registries, update the `Source` value accordingly.

```kusto
securityresources
| where type == "microsoft.security/assessments"
| where properties.metadata.recommendationCategory == "SoftwareUpdate"
| where properties.resourceDetails.ResourceType == ".containerimage"
| where properties.resourceDetails.Source == "Azure"
```

Learn more about [security recommendations](review-security-recommendations) and New individual recommendations format in Azure portal (Preview).

### New individual recommendations format in Azure portal (Preview)

March 04, 2026

Microsoft Defender for Cloud is converting grouped recommendations into individual recommendations in the Azure portal. This change reflects a shift from grouping related findings under one recommendation to listing each recommendation separately.

#### What's changing

You might see a longer list of recommendations than before. Combined findings (such as vulnerabilities, exposed secrets, or misconfigurations) now show as individual recommendations rather than nested under a parent recommendation.

The grouped recommendations will still show side by side with the new format for now, but they will be deprecated in several months.

The new individual recommendations are marked as **Preview** with additional **New version** tag. These tags indicate that the recommendation is in an early state and doesn't affect Secure Score yet, as well as allowing you to filter the recommendations by it.

You can now manage exemptions at scale instead of for each recommendation.

#### Benefits

1. **Smart and accurate prioritization**

    Each finding (such as vulnerabilities, exposed secrets, or misconfigurations) is now scored and prioritized individually, so you can focus on what actually reduces risk fastest.
2. **Actionable context per finding**

    Each recommendation gives clear risk context and remediation guidance, making it easier to understand what's wrong, why it matters, and how to fix it.
3. **Better governance & tracking**

    You apply targeted exemptions and measure security progress accurately.

Note

The grouped recommendations still appear side by side with the new format for now, but they will be deprecated in several months.

Important

To support the transition, learn more about best practices for [transitioning from grouped to individual recommendations](transition-grouped-individual-recommendations).

Learn more about [reviewing security recommendations](review-security-recommendations).

## February 2026

| Date | Category | Update |
| --- | --- | --- |
| February 22, 2026 | Preview | Container runtime anti-malware detection and blocking (Preview) |
| February 22, 2026 | Update - Preview | Binary drift now supports blocking (Preview) |
| February 10, 2026 | Preview | Database-level recommendations experience for SQL Vulnerability Assessment findings (Preview) |
| February 10, 2026 | GA | Scanning support for Minimus and Photon OS container images |
| February 9, 2026 | GA | Simulate alerts for SQL servers on machines |
| February 3, 2026 | Preview | Threat protection for AI agents (Preview) |
| February 2, 2026 | GA | Updated CIEM recommendation logic |
| February 2, 2026 | Preview | Threat protection for AI agents (Preview) |

### Container runtime anti-malware detection and blocking (Preview)

February 22, 2026

Microsoft Defender for Cloud is announcing container runtime anti-malware detection and prevention in preview. This feature provides real-time detection and prevention of malware in containerized workloads across Azure Kubernetes Service (AKS), Amazon Elastic Kubernetes Service (EKS), and Google Kubernetes Engine (GKE) environments. With this release, you can create anti-malware rules to define conditions for generating alerts and blocking malware, helping you protect your clusters from threats while minimizing false positives.

Learn more about [anti-malware detection and blocking](anti-malware).

### Binary drift now supports blocking (Preview)

February 22, 2026

Binary drift now supports blocking in preview. With this update, you can configure binary drift policies to not only detect but also block unauthorized changes to container images at runtime. This enhancement helps prevent potential security breaches by stopping the execution of binaries within the containers that have been tampered with or contain unexpected modifications, providing an additional layer of protection for your containerized workloads.

Learn more about [binary drift detection and blocking](binary-drift-detection).

### Database-level recommendations experience for SQL Vulnerability Assessment (Preview)

February 10, 2026

Microsoft Defender for SQL is introducing a database-level recommendations experience for SQL Vulnerability Assessment in preview.

This update applies to SQL VA across all supported database types (PaaS and IaaS), including both Express and Classic configurations, and is available in the following portal experiences:

- [Azure portal](sql-azure-vulnerability-assessment-find#review-and-remediate-vulnerabilities-azure-portal)
- [Defender portal](sql-azure-vulnerability-assessment-find#review-and-remediate-vulnerabilities-defender-portal)

In this experience, each SQL Vulnerability Assessment rule generates a separate assessment for each affected database. Assessments are displayed and managed as recommendations in the Defender for Cloud **Recommendations** page.

In the previous model, findings were aggregated at the server or instance level and surfaced under these recommendations:

- SQL databases should have vulnerability findings resolved
- SQL servers on machines should have vulnerability findings resolved

The database-level experience keeps the same security capabilities and doesn’t affect SQL VA scanning logic, rules, queries, scan schedules, APIs, or pricing. It only provides another way to consume and manage findings that's consistent with all Defender for Cloud recommendations.

During preview, the new database-level assessments don’t affect Secure Score in the Azure portal but do contribute to Secure Score in the Defender portal.

The SQL [vulnerability assessment rules reference](sql-azure-vulnerability-assessment-rules) has been updated to include the new database-level recommendation names and assessment identifiers.

The existing server-level (aggregated) experience remains available during preview.

### Scanning support for Minimus and Photon OS container images

February 10, 2026

Microsoft Defender for Cloud's vulnerability scanner, powered by Microsoft Defender Vulnerability Management, is extending its scanning coverage to Minimus and Photon OS container images to help validate that they're shipping the most secure builds possible. As additional image types are scanned, your bill might increase. For all supported distributions, see [Registries and images support for vulnerability assessment](support-matrix-defender-for-containers#registries-and-images-support-for-vulnerability-assessment).

### Simulate alerts for SQL servers on machines

February 9, 2026

Microsoft Defender for Cloud’s SQL simulated alerts is now generally available. Simulated alerts let security teams safely validate SQL protection, detections, and automated response workflows without introducing real risk.

Simulated alerts generate realistic alerts with full SQL and machine context on Azure VMs or Arc-connected machines, enabling end-to-end testing of playbooks and SOC readiness. All alerts are produced locally using a safe script extension, with no external payloads or impact to production resources.

Learn how to [simulate alerts for SQL servers on machines](simulate-alerts-sql-machines).

### Updated CIEM recommendation logic

February 2, 2026

Cloud Infrastructure Entitlement Management (CIEM) recommendations are now available as a native capability in Microsoft Defender for Cloud across Azure, Amazon Web Services (AWS), and Google Cloud Platform (GCP).

This update changes how inactive identities and over-permissioned roles are evaluated and improves recommendation accuracy. It may affect existing recommendation results.

#### Key changes

- Inactive identity detection now evaluates unused role assignments instead of sign-in activity.
- The inactivity lookback window is extended to 90 days (previously 45 days).
- Identities created within the past 90 days aren’t evaluated as inactive.
- The Permissions Creep Index (PCI) metric is deprecated and no longer appears in recommendations.
- CIEM onboarding no longer requires elevated high-risk permissions.

#### Cloud-specific considerations

| Cloud | Details |
| --- | --- |
| **Azure** | Inactive identity recommendations include evaluation of read-level permissions. |
| **AWS** | CIEM evaluates AWS users and roles whose permissions can be reliably assessed. SAML and SSO identities require [AWS CloudTrail Logs (Preview)](integrate-cloud-trail) to be enabled in the Defender CSPM plan. Serverless and compute identities are excluded from CIEM inactivity evaluation, which might affect recommendation counts. |
| **GCP** | CIEM evaluation requires [Cloud Logging ingestion (Preview)](logging-ingestion) to be enabled in the Defender CSPM plan. |

Learn more about [permissions management in Defender for Cloud](permissions-management).

### Threat protection for AI agents (Preview)

February 2, 2026

Microsoft Defender for Cloud now includes threat protection for AI agents built with Foundry, available in preview as part of the Defender for AI Services plan. This new capability delivers advanced security from development through runtime, addressing high-impact, actionable threats aligned with OWASP guidance for LLM and agentic AI systems.

This release further expands Defender's AI threat protection coverage, helping organizations secure a broader range of AI platforms.

Learn more about [Threat Protection for AI Agents with Microsoft Defender for Cloud](/en-us/azure/defender-for-cloud/alerts-ai-workloads). 

## January 2026

| Date | Category | Update |
| --- | --- | --- |
| January 8, 2026 | Preview | Microsoft Security Private Link (Preview) |

### Microsoft Security Private Link (Preview)

January 8, 2026

Microsoft Defender for Cloud is announcing Microsoft Security Private Link in Preview.

Microsoft Security Private Link enables private connectivity between Defender for Cloud and your workloads. The connection is established by creating private endpoints in your virtual network, allowing Defender for Cloud traffic to remain on the Microsoft backbone network and avoid exposure to the public internet.

Private endpoints are currently supported for the Defender for Containers plan.

Learn more about [Microsoft Security Private Link for Microsoft Defender for Cloud](concept-private-links).