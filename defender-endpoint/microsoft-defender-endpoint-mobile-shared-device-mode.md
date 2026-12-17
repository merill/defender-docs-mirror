---
title: Microsoft Defender for Endpoint on shared mobile devices - Microsoft Defender for Endpoint | Microsoft Learn
description: Learn about Microsoft Defender for Endpoint support for shared Android and iOS devices, including prerequisites, supported scenarios, minimum versions, and links to platform-specific deployment guidance.
canonicalUrl: https://learn.microsoft.com/en-us/defender-endpoint/microsoft-defender-endpoint-mobile-shared-device-mode
platformId: 7c2f9922-cc34-82cf-3b3e-c3ebae28d2c3
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: Smwasson
ms.author: smwasson
breadcrumb_path: /defender-endpoint/breadcrumb/toc.json
feedback_system: Standard
permissioned-type: public
feedback_product_url: https://techcommunity.microsoft.com/t5/security-compliance-and-identity/ct-p/MicrosoftSecurityandCompliance
ms.service: defender-endpoint
ms.topic: article
ms.date: 2026-12-15T00:00:00Z
ai-usage: ai-assisted
document_id: 5f71fcc9-ff03-e7dd-1b0f-a38b81def899
document_version_independent_id: 5f71fcc9-ff03-e7dd-1b0f-a38b81def899
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-endpoint/microsoft-defender-endpoint-mobile-shared-device-mode.md
site_name: Docs
depot_name: Learn.defender-endpoint
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: microsoft-defender-endpoint-mobile-shared-device-mode
moniker_range_name: ''
source_path: defender-endpoint/microsoft-defender-endpoint-mobile-shared-device-mode.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-endpoint/microsoft-defender-endpoint-mobile-shared-device-mode.md
---

# Microsoft Defender for Endpoint on shared mobile devices - Microsoft Defender for Endpoint

*`In Preview`*

This article outlines Microsoft Defender for Endpoint support for shared device mode (SDM) on Android and iOS/iPadOS, including prerequisites, supported scenarios, and references to platform-specific deployment guidance.

Shared mobile devices are commonly used by frontline workers in retail, healthcare, logistics, and manufacturing. These organization-owned devices can be used by multiple workers across shifts for business-critical tasks such as payments, patient intake, inventory, and operational workflows. Microsoft Defender for Endpoint supports shared-device scenarios when devices are configured for Microsoft Entra shared device mode and enrolled in Microsoft Intune. This article describes the prerequisites, supported configurations, deployment resources, app experience, and steps to review shared devices in the Microsoft Defender portal.

## Before you begin

Before you deploy Microsoft Defender for Endpoint, complete the following prerequisites:

- Register or configure devices for Microsoft Entra shared device mode.
- Enroll and manage the devices with Microsoft Intune.
- Assign Microsoft Authenticator, Microsoft Defender, and the required Microsoft 365 apps to the shared-device group.

For more information about the identity experience, see [Overview of shared device mode.](/en-us/entra/identity-platform/msal-shared-devices)

## Minimum versions

Use the following minimum versions for Android shared devices.

| Platform | Component | Minimum Version |
| --- | --- | --- |
| Android | Microsoft Defender for Endpoint app | 1.0.9428.0102 |
| Android | OS | Android 11 |
| Android | Microsoft Authenticator | 6.2609.6214 |
| Android | Microsoft Intune app | 2026.10.01 |
| Android | Intune Company Portal | 5.0.7136.0 |
| iOS | Microsoft Defender for Endpoint app | 1.1.82260102 |
| iOS | OS | iOS 17.0 |
| iOS | Microsoft Authenticator | 6.8.57 |

## Supported and unsupported scenarios

### Supported

| Platform | Scenario |
| --- | --- |
| Android | Microsoft Entra shared device mode, Intune enrolled |
| iOS | Microsoft Entra shared device mode, Intune enrolled |

### Not Supported

| Platform | Scenario |
| --- | --- |
| Android | Dedicated single-purpose devices (Kiosk) |
| iOS | Microsoft Entra shared device mode, Intune enrolled: "Without User Affinity" and "With User Affinity" |
| iOS | Apple Shared iPad: Apple-federated multi-user |

## Set up and deploy Defender on a shared device

Before deploying Microsoft Defender for Endpoint, configure the device for Microsoft Entra shared device

mode and enroll it in Microsoft Intune.

Use the appropriate platform guide for detailed deployment and configuration steps:

- [Deploy Microsoft Defender for Endpoint on Android shared devices](microsoft-defender-endpoint-mobile-shared-device-mode-android)
- [Deploy Microsoft Defender for Endpoint on iOS/iPadOS shared devices](microsoft-defender-endpoint-mobile-shared-device-mode-ios)