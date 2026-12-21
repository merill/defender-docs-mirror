---
title: Use network protection to help prevent Linux connections to bad sites - Microsoft Defender for Endpoint | Microsoft Learn
description: Protect your network by preventing Linux users from accessing known malicious and suspicious network addresses
canonicalUrl: https://learn.microsoft.com/en-us/defender-endpoint/network-protection-linux
platformId: 7b0fdf9f-7fae-856f-75be-834eba851e49
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: meghapriyams
ms.author: meghapriya
breadcrumb_path: /defender-endpoint/breadcrumb/toc.json
feedback_system: Standard
permissioned-type: public
feedback_product_url: https://techcommunity.microsoft.com/t5/security-compliance-and-identity/ct-p/MicrosoftSecurityandCompliance
ms.service: defender-endpoint
ms.subservice: linux
ms.localizationpriority: medium
ms.topic: overview
ms.collection:
- m365-security
- tier2
- mde-linux
ms.date: 2025-03-31T00:00:00Z
document_id: 90d9d5af-91da-16b7-9b61-4e3622b9ad90
document_version_independent_id: 90d9d5af-91da-16b7-9b61-4e3622b9ad90
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-endpoint/network-protection-linux.md
site_name: Docs
depot_name: Learn.defender-endpoint
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: network-protection-linux
moniker_range_name: ''
source_path: defender-endpoint/network-protection-linux.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-endpoint/network-protection-linux.md
---

# Use network protection to help prevent Linux connections to bad sites - Microsoft Defender for Endpoint

## Overview

Network protection on Linux is part of the Microsoft Defender for Endpoint on Linux protection stack and is on by default, with no configuration required. It uses eBPF to capture outbound network connections and DNS queries, along with the process that initiated each one, with minimal resource impact. Microsoft detections use this activity to raise alerts and incidents for suspicious behaviour such as command-and-control (C2) communication, DNS tunnelling and data exfiltration. Security teams can also investigate the underlying activity directly in advanced hunting.

The new Network protection stack on Defender offers visibility into suspicious network communications, while our EDR, antivirus, and behavioural monitoring capabilities can detect and prevent advanced threats, including post-exploitation techniques such as reverse shells and command-and-control activity

Note

The legacy network protection feature for Linux (preview) won't be supported starting with Defender for Endpoint on Linux version 101.27012.\*. It relies on deep packet inspection, which can add performance overhead on servers, and the new network protection stack described in this article is replacing it in phases. For details, see Deprecation of the legacy network protection feature.

## Supported capabilities

The new network protection stack on Linux provides the following capabilities out-of-the-box.

| Capability | Description | Status |
| --- | --- | --- |
| **Detect suspicious outbound connections** | Get alerts and incidents for suspicious outbound connections, and see which processes communicate with which external domains and IP addresses, so you can quickly investigate C2 activity and potential tool transfer. | Generally available **(Available in version 101.26072.0004 or later)** |
| **Investigate historic communication with malicious IPs and domains** | Use historical data in advanced hunting to retroactively investigate communication with malicious domains or IP addresses, even when the threat intelligence arrives after the activity. | Generally available **(Available in version 101.26072.0004 or later)** |
| **Detect suspicious DNS activity** | Get alerts and incidents for suspicious DNS activity, such as DNS-based C2, DNS tunnelling, and potential data exfiltration, and see which process made each DNS query so you can investigate quickly. | Public preview **(Available in version 101.26072.0004 or later in Insiders-slow/Insiders-fast channel)** |

## Prerequisites

To use the new network protection capabilities, install Defender for Endpoint version **101.26072.0004** or later. Generally available capabilities are supported on all release channels. Detecting suspicious DNS activity is in public preview and requires devices on the Insiders-slow/Insiders-fast release channels.

## Investigate network activity in the Microsoft Defender portal

Microsoft detections use network and DNS activity from Linux devices to identify suspicious behaviour and raise alerts and incidents in the Defender portal. To investigate activity directly, use advanced hunting, which supports up to 30 days of raw data by default:

- Network connections are in the DeviceNetworkEvents table, with the remote domain (RemoteUrl), IP address, port, and initiating process.
- DNS response (preview) are in the DeviceEvents table, where ActionType is DnsQueryResponse. Query details, such as DnsQueryString, ResponseCode, ClientProcessName, and ClientProcessId, are in the AdditionalFields column.

### Sample scenario

A threat intelligence report identifies a domain and an IP address used as C2 infrastructure in a campaign that targets Linux servers. Use the following queries to determine whether any of your servers communicated with this infrastructure, which processes were involved, and which processes looked up the domain. Replace the example values with the indicators that you want to investigate.

#### Find devices and processes that communicated with known malicious domains or IP addresses

This query returns the Linux devices and processes that connected to the domain or IP address, and when.

```kusto
let IocDomains = dynamic(["malicious-domain.example"]);
let IocIPs = dynamic(["203.0.113.10"]);
let LinuxDevices = DeviceInfo
    | where Timestamp > ago(30d)
    | where OSPlatform == "Linux"
    | distinct DeviceId;
DeviceNetworkEvents
| where Timestamp > ago(30d)
| where DeviceId in (LinuxDevices)
| where RemoteIP in (IocIPs) or RemoteUrl has_any (IocDomains)
| summarize FirstSeen = min(Timestamp), LastSeen = max(Timestamp),
    Connections = count()
    by DeviceName, InitiatingProcessFileName, InitiatingProcessCommandLine,
    RemoteUrl, RemoteIP, RemotePort
| order by LastSeen desc
```

#### View DNS queries with process context

This query returns the DNS queries for the domain and its subdomains, with the process that sent each query. A process that queries many unique subdomains of a domain might be using DNS for C2 or data exfiltration. To view all DNS queries, remove the DnsQueryString filter.

```kusto
let IocDomains = dynamic(["malicious-domain.example"]);
let LinuxDevices = DeviceInfo
    | where Timestamp > ago(30d)
    | where OSPlatform == "Linux"
    | distinct DeviceId;
DeviceEvents
| where Timestamp > ago(30d)
| where DeviceId in (LinuxDevices)
| where ActionType == "DnsQueryResponse"
| extend Dns = parse_json(AdditionalFields)
| extend DnsQueryString = tostring(Dns.DnsQueryString)
| where DnsQueryString has_any (IocDomains)
| project Timestamp, DeviceName, DnsQueryString,
    QueryTypeId = toint(Dns.QueryTypeId),
    ResponseCode = tostring(Dns.ResponseCode),
    ClientProcessName = tostring(Dns.ClientProcessName),
    ClientProcessId = tolong(Dns.ClientProcessId)
| order by Timestamp desc
```

## Deprecation of the legacy network protection feature

The legacy network protection feature for Linux (preview) relies on deep packet inspection, which can add performance overhead on servers. The network protection stack described in this article is replacing it in phases. The new stack is lightweight and provides network visibility out of the box, with minimal performance impact and nothing to configure.

Important

Legacy network protection won't be supported starting with Defender for Endpoint on Linux version 101.27012.\*.

### What this means if you use legacy network protection

How you're affected depends on how legacy network protection was turned on:

- **Enabled through policy in the Microsoft Defender portal and enabled** **by Microsoft from the backend:** Microsoft will turn off legacy network protection for these devices by **January 31, 2027**. Linux devices will not apply this setting, so it will have no effect. The setting in the portal must be changed to **Not configured**.
- **Enabled through managed configuration (JSON):** Legacy network protection won't be supported starting with version 101.27012.\*. Remove the network protection setting from your managed configuration before you upgrade to this version.
- **Enabled through policy in the Microsoft Defender portal without getting it enabled by Microsoft from the backend:** Linux devices don't apply this setting, so it currently has no effect. Change the setting to **Not configured**.

Note

The new network protection capabilities don't depend on the legacy setting, so removing it doesn't affect them. We recommend that you remove the legacy network protection setting from both the Microsoft Defender portal and your managed configuration.

## Frequently asked questions

**Q**. Do I need to configure the Network protection setting to use the new capabilities?**A**. No. These capabilities are available out of the box and don't depend on the Network protection setting. Deconfiguring the legacy setting doesn't affect them.

**Q**. Can new network protection on Linux block connections?**A**. Not currently. Network protection on Linux provides visibility and detection. Customer-controlled blocking, such as blocking custom IP address and domain indicators, is planned for future releases. In the meantime, Defender for Endpoint EDR, antivirus, and behavior monitoring continue to detect and prevent threats such as reverse shells and C2 activity.

## Troubleshooting

If Network or DNS events don't appear in advanced hunting, do the following to troubleshoot-

1. Confirm that the device meets the prerequisites. Run the following commands, and check that the version is 101.26072.0004 or later and that healthy is true. To detect suspicious DNS activity, the device must be on the Insiders-Slow channel.

    ```
    mdatp health --field app_version
    mdatp health --field release_ring
    mdatp health --field healthy
    ```
2. For DNS queries, confirm that your query uses the DeviceEvents table where ActionType is DnsQueryResponse. DNS query details aren't in the DeviceNetworkEvents table.

If the issue persists, run sudo mdatp diagnostic create to collect diagnostic information, and then contact Microsoft Support