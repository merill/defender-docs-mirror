---
title: Microsoft Defender for Endpoint on iOS/iPadOS in shared device mode - Microsoft Defender for Endpoint | Microsoft Learn
description: Learn how to deploy and configure Microsoft Defender for Endpoint on iOS/iPadOS devices in shared device mode.
canonicalUrl: https://learn.microsoft.com/en-us/defender-endpoint/microsoft-defender-endpoint-mobile-shared-device-mode-ios
platformId: b879cd0f-eb1b-a04f-94b6-8eee0e8a505b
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
ms.topic: how-to
ms.date: 2026-12-15T00:00:00Z
ai-usage: ai-assisted
document_id: 3e7e7e3f-85ac-ab65-6664-44a184c1ff2e
document_version_independent_id: 3e7e7e3f-85ac-ab65-6664-44a184c1ff2e
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-endpoint/microsoft-defender-endpoint-mobile-shared-device-mode-ios.md
site_name: Docs
depot_name: Learn.defender-endpoint
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: microsoft-defender-endpoint-mobile-shared-device-mode-ios
moniker_range_name: ''
source_path: defender-endpoint/microsoft-defender-endpoint-mobile-shared-device-mode-ios.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-endpoint/microsoft-defender-endpoint-mobile-shared-device-mode-ios.md
---

# Microsoft Defender for Endpoint on iOS/iPadOS in shared device mode - Microsoft Defender for Endpoint

*`In Preview`*

This article describes how to deploy and configure Microsoft Defender for Endpoint on iOS/iPadOS devices configured for shared device mode (SDM).

## 1. Set up shared device mode

Please find a prerequisite guide in the link [Set up automated enrollment in shared device mode](/en-us/intune/device-enrollment/apple/setup-automated-shared-device-mode), including its linked Apple ADE prerequisites, enrollment, assignments, and shared device mode setup.

### Verify Defender prerequisites

- The device runs a supported iOS/iPadOS version. Min supported iOS version is 17.0.
- Valid Microsoft Defender for Endpoint and Intune licenses are available, along with the Microsoft Entra licensing required for dynamic device membership.
- Intune–Defender connection: In the Microsoft Intune admin center, verify the Microsoft Defender for Endpoint connection status is enabled. Follow [Configure Microsoft Defender for Endpoint with Intune and onboard devices](/en-us/intune/device-security/microsoft-defender/configure-integration).
- The device has internet connectivity for policy delivery, authentication, and communication with Microsoft Defender services.

## 2. Deploy Microsoft Defender

Follow [Add iOS store app](ios-install#add-ios-store-app) to add Microsoft Defender to Intune. Assign the latest App Store version as **Required** to the shared-device dynamic group.

Use dynamic device group assignments for Defender and its configuration.

After installing the Defender app on the device, open the app and tap the “Sign in” button to log in. If you encounter any issues, follow the steps in the “Report an Issue” section towards the end of this page.

## 3. Configure Control filter

Web Protection is enabled by default in Control filter. We recommend the control filter to configure on supervised devices.

1. Open [Device configuration profile (Control Filter)](ios-install#device-configuration-profile-control-filter) and follow the instructions to deploy Control Filter profiles.
2. Under **Assignments &gt; Include**, select the **shared-device dynamic device group** verified in section 1.
3. Confirm successful delivery to the device. Check exclusions, assignment filters, and conflicting profiles if delivery fails.

For the upload workflow, see [Custom settings for Apple devices](/en-us/intune/device-configuration/templates/configure-custom-settings-apple).

## 4. Configure Defender silent notification mode (If needed)

Follow [App configuration policy](ios-install#app-configuration-policy) to create an iOS/iPadOS policy for **Managed devices**, not **Managed apps**, and select Microsoft Defender as the targeted app.

Use the configuration designer to add:

| Configuration key | Value type | Configuration value | Purpose |
| --- | --- | --- | --- |
| **SilentRunMode** | String | true | Suppress Defender app notifications on SDM devices |

Under **Assignments &gt; Include**, select the same **shared-device dynamic device group**.

### How silent notification mode works

- With SilentRunMode set to true, Defender suppresses app notifications when it detects shared device mode.
- Setting it to false, or omitting the setting, preserves normal notification delivery by defender app.

The Control Filter payload and SilentRunMode serve different purposes. The payload configures Control Filter; the app configuration controls Defender notifications.

## 5. Defender features on supervised shared devices

The company-owned devices enrolled through ADE in this guide are supervised devices. Microsoft Defender's supported iOS/iPadOS capabilities for supervised devices are available, subject to licensing and the configuration required for each feature.

The following table includes capabilities provided by Defender app on shared mode devices:

| Capability | What it provides | Enablement and configuration |
| --- | --- | --- |
| **Web protection** | Provides anti-phishing protection and blocks unsafe websites. Use Custom indicators for blocking custom URLs. | Enabled by default with Control filter. Configured required control filter via [Device configuration profile (Control Filter)](ios-install#device-configuration-profile-control-filter). |
| **Network protection** | Detects threats from unsafe Wi-Fi networks and supports trusted network configuration. | Enabled by default unless disabled by policy. To enable or configure it through managed-device app configuration, see [Network Protection](ios-configure-features#configure-network-protection-using-mdm). Assign the configuration to the shared device dynamic device group. |
| **Jailbreak detection** | Periodic detection of jailbroken iOS/iPadOS devices. | Provided by Defender; the public guidance does not require a separate detection-enablement setting. See [Jailbreak detection](ios-configure-features#jailbreak-detection) for behavior and guidance. |
| **Unified alerting** | Device security alerts in the unified Microsoft Defender portal. | Available after successful onboarding and reporting. Verify device visibility and portal access; see the [Mobile Threat Defense overview](mtd). |
| **Microsoft Defender Vulnerability Management (MDVM)** | Assesses operating-system and installed-application vulnerabilities on onboarded iOS devices and reports findings in the Microsoft Defender portal. | Enable iOS app vulnerability assessment and configure whether application details can be sent to the portal. See [Configure vulnerability assessment of apps](ios-configure-features#configure-vulnerability-assessment-of-apps). |
| **Device tagging** | Adds administrator-defined tags to iOS devices so they can be grouped, filtered, and targeted in Microsoft Defender for Endpoint. | Configure the device tag through the Defender managed-device app configuration policy and assign it to the iOS shared-device group. See [Configure device tags on iOS](ios-configure-features#configure-device-tags-on-ios) |
|  |  |  |

Note

Shared device mode supports only loopback VPN. GSA and Tunnel VPN are not supported.

## 6. Validate the deployment

- Intune reports successful delivery of Defender, Control Filter, and the managed-device app configuration.
- Open the defender app and make sure sign-in is successful.
- Defender protection is active without requiring a persistent frontline-user sign-in.
- **Verify the SDM device name:** The device appears in Microsoft Defender device inventory with the name Shared\_&lt;GUID&gt;\_iOS. All SDM devices use this naming format, where &lt;GUID&gt; represents the device-specific identifier. Record this name for validation and support.
- SSO and global sign-out work across participating SDM apps (except Defender app which is persistent across user sessions).
- Defender protection and reporting continue after global sign-out and device restart.
- With SilentRunMode=true, Defender notifications are suppressed while protection and reporting remain active.
- SDM feedback and diagnostics can be submitted without requiring a frontline user's email address.

If validation fails, check the app version, license, shared-mode detection, connectivity, and policy assignment results before retrying. For notification issues, verify the exact SilentRunMode spelling, String value true, and successful configuration delivery.

## 7. Report an issue

If an issue persists after checking the prerequisites and policy delivery:

1. Enable diagnostics toggle: Go to the iOS setting app -&gt; search Defender -&gt; tap on MS defender -&gt; Enable diagnostic toggle (At the end of page you will find the toggle). Reproduce the issue.
2. Record the steps to reproduce, expected behavior, actual behavior, and any displayed error. Include when the issue occurred, with the time zone, and whether it followed enrollment, sign-out, or a device restart.
3. Use Defender's in-app feedback flow to describe the issue and include diagnostic data. The SDM feedback flow will not request a frontline user's email address.
4. If you are facing an issue on the sign-in page and are unable to sign in, shake the device, tap “Help and Feedback”, describe the issue, and share the feedback with us.
5. Retain the feedback incident reference of defender and authenticator app and share it with your organization's support team or Microsoft support contact through the approved support channel.

Include the following information with the report:

- iOS/iPadOS version, device model, and Defender app version.
- Microsoft Entra device ID, Defender device ID if available, and the SDM device name displayed in Defender inventory (`Shared_<GUID>_iOS`).
- Relevant timestamps, redacted screenshots, and diagnostic logs of both the defender and authenticator app.