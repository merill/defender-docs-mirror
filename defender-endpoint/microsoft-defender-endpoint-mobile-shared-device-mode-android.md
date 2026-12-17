---
title: Microsoft Defender for Endpoint on Android in shared device mode - Microsoft Defender for Endpoint | Microsoft Learn
description: Learn how to deploy and configure Microsoft Defender for Endpoint on Android devices in shared device mode.
canonicalUrl: https://learn.microsoft.com/en-us/defender-endpoint/microsoft-defender-endpoint-mobile-shared-device-mode-android
platformId: 2902c1d8-8e12-db61-c104-97466db45c65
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
document_id: b3eed703-50fd-6fcb-2624-83e016275e69
document_version_independent_id: b3eed703-50fd-6fcb-2624-83e016275e69
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-endpoint/microsoft-defender-endpoint-mobile-shared-device-mode-android.md
site_name: Docs
depot_name: Learn.defender-endpoint
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: microsoft-defender-endpoint-mobile-shared-device-mode-android
moniker_range_name: ''
source_path: defender-endpoint/microsoft-defender-endpoint-mobile-shared-device-mode-android.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-endpoint/microsoft-defender-endpoint-mobile-shared-device-mode-android.md
---

# Microsoft Defender for Endpoint on Android in shared device mode - Microsoft Defender for Endpoint

*`In Preview`*

This article describes how to deploy and configure Microsoft Defender for Endpoint on Android devices configured for shared device mode (SDM).

## Before you begin

- Confirm the Intune tenant is connected to Microsoft Defender for Endpoint, and the required Intune and Defender licenses are available.
- Create dedicated pilot device groups for Android devices and limit initial assignments to those groups.

## 1. Set up shared device mode

Follow [Set up Intune enrollment of Android Enterprise dedicated devices](/en-us/intune/device-enrollment/android/setup-dedicated). Create a corporate-owned dedicated-device enrollment profile and select the option that automatically configures Microsoft Authenticator for Microsoft Entra Shared Device Mode. Assign the profile to the Android pilot device group, and then factory-reset and enroll the device using the profile token or QR code.

### Verify Defender prerequisites

- **Android OS and enrollment:** Confirm the device runs a supported Android version and uses a supported Android Enterprise enrollment mode. For the current minimum OS and enrollment requirements, see [Deploy and configure Microsoft Defender for Endpoint on Android](/en-us/intune/device-security/microsoft-defender/deploy-android).
- **Intune–Defender connection:** In the Microsoft Intune admin center, verify the Microsoft Defender for Endpoint connection status is enabled. Follow [Configure Microsoft Defender for Endpoint with Intune and onboard devices](/en-us/intune/device-security/microsoft-defender/configure-integration).
- **Managed Google Play:** Confirm Intune is connected to Managed Google Play and that Microsoft Defender is approved and synchronized into Intune. Follow [Add Managed Google Play apps to Android Enterprise devices](/en-us/intune/app-management/deployment/add-managed-google-play).

## 2. Deploy and configure Defender

Follow [Deploy and configure Microsoft Defender for Endpoint on Android](/en-us/intune/device-security/microsoft-defender/deploy-android) for the current Microsoft Intune deployment, app configuration, permission, and onboarding guidance. Use the same Android pilot device group for the Defender application and related configuration assignments.

- Launch Defender app to initiate onboarding where no user credentials are prompted.
- Provide the applicable permissions as part of onboarding steps to reach the home screen of the Defender app.
- In the Defender app on the device, verify that the logged-in device detail is displayed as `Shared_<8-digit Entra GUID>`.
- In the Microsoft Defender portal, confirm that the device appears in inventory and its identity matches the Microsoft Entra device ID and Intune device record. The device name is displayed as `Shared_<8-digit Entra GUID>_Android`.
- Sign in to and sign out from an SDM-enabled app (e.g. Teams), then verify Defender remains active and is not tied to the frontline user session.
- If onboarding does not complete, verify app installation, app configuration, permissions, network connectivity, and Intune assignment status, and then collect Defender diagnostic logs.

## 3. Set up Silent notification mode (optional)

- Create an [Intune managed-device app configuration policy](/en-us/intune/app-management/configuration/configure-managed-android#use-the-configuration-designer) for Microsoft Defender on Android and target the Android pilot device group.
- Use the configuration designer to add:

| Configuration key | Value type | Configuration value | Description |
| --- | --- | --- | --- |
| **[Preview] Silent running mode** | Integer | 1 | 1 - Enable, 0 - Disable (default); This setting is managed by IT admins to enable or disable silent running mode in Shared device mode. |

- Confirm Microsoft Defender is installed as a required app and that the app configuration policy is successfully applied before handing over the device.

### How silent notification mode works

- With Silent running mode set to 1, Defender suppresses on-device app notifications when it detects shared device mode (except “Your Device Protection is Active”).
- Setting it to 0, or omitting the setting, preserves normal notification delivery by defender app.

## 4. Defender features on Android shared devices

Corporate-owned Android devices enrolled in this guide can use the following Microsoft Defender for Endpoint capabilities, subject to licensing, enrollment mode, permissions, and feature-specific configuration. For all features configurations below, continue using managed-devices app configuration policies on Intune portal -

| Capability | What it provides | Enablement and configuration |
| --- | --- | --- |
| **Web protection** | Provides anti-phishing protection and blocks unsafe websites. Android web protection can use either the local VPN approach or the Accessibility Service approach. Use Custom indicators for blocking custom URLs. | Configure the required web-protection mode and permissions through Intune. See [Configure Microsoft Defender for Endpoint features on Android](android-configure). |
| **Network protection** | Detects threats from unsafe WiFi networks and certificates and supports trusted network and certificate configuration. | Enabled by default unless disabled by policy. To enable or configure it through managed-device app configuration, see [Configure network protection on Android](android-configure#configure-network-protection). |
| **Unified alerting** | Device security alerts in the unified Microsoft Defender portal. | Available after successful onboarding and reporting. Verify device visibility and portal access; see the [Mobile Threat Defense overview](mtd). |
| **Microsoft Defender Vulnerability Management** | Assesses operating-system and installed-application vulnerabilities on onboarded Android devices and reports findings in the Microsoft Defender portal. | Enable Android app vulnerability assessment and configure whether application details can be sent to the portal. See [Vulnerability assessment of apps](android-configure#privacy-controls-overview). |
| **Malware protection** | Detects malicious installed applications and APK files and can also scan supported non-APK files, including documents, archives, and scripts. | APK protection is available after onboarding and required permissions are granted. Non-APK file scanning is administrator-configurable through the Defender managed-device app configuration policy and requires the applicable file-access permissions. See [Configure non-APK file scanning on Android](android-configure#configure-non-apk-file-scanning). |
| **Device tagging** | Adds administrator-defined tags to Android devices so they can be grouped, filtered, and targeted in Microsoft Defender for Endpoint. | Configure the device tag through the Defender managed-device app configuration policy and assign it to the Android shared-device group. See [Configure device tagging on Android](android-configure#configure-device-tagging). |

Note

Shared device mode supports only loopback VPN. GSA and Tunnel VPN are not supported.

## 5. Validate the deployment

- Latest Authenticator, Intune and Defender app versions are installed.
- Defender is successfully onboarded and protection is active.
- **Verify the SDM device identity:** The device appears in Microsoft Defender device inventory and can be correlated with the Microsoft Entra device ID and Intune device record.
- Single sign-on and global sign-out work across participating Shared Device Mode applications (except Defender which is persistent across user sessions).
- Defender protection and reporting continue after global sign-out and device restart.
- With **[Preview] Silent running mode** set to 1, Defender notifications are suppressed while protection and reporting remain active.
- SDM feedback and diagnostics can be submitted without requiring a frontline user’s email address.

If validation fails, check the Defender app version, licenses, shared-device-mode detection, network connectivity, granted Android permissions, and Intune assignment results before retrying. For notification issues, verify that **[Preview] Silent running mode** is configured as an **Integer** with the value 1 and that the managed-device app configuration was delivered successfully.

## 6. Report an issue

If an issue persists after checking the prerequisites and policy delivery:

1. Record the steps to reproduce, expected behavior, actual behavior, and any displayed error. Include when the issue occurred, with the time zone, and whether it followed enrollment, global sign-out, device restart, Defender relaunch, or a policy change.
2. Use Defender’s in-app feedback flow to describe the issue and include diagnostic data. The SDM feedback flow should not request a frontline user’s email address. Also submit Microsoft Authenticator diagnostic logs.
3. Retain the Defender and Authenticator feedback incident id references and share them with your organization’s support team or Microsoft support contact through the approved support channel. Include the following information with the report:
    - Android OS version, device model, and Defender app version.
    - Microsoft Entra device ID, Defender device ID if available, and the SDM device name displayed in Defender inventory (`Shared_<8-digit Entra GUID>_Android`).
    - Relevant timestamps, redacted screenshots, and diagnostic logs of both the defender and authenticator app.