---
title: Troubleshoot SIEM tool integration issues in Microsoft Defender for Endpoint - Microsoft Defender for Endpoint | Microsoft Learn
description: Troubleshoot issues that might arise when using SIEM tools with Microsoft Defender for Endpoint.
canonicalUrl: https://learn.microsoft.com/en-us/defender-endpoint/troubleshoot-siem
platformId: 53226016-8256-3d6c-fbdb-9546a7a11629
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: contributor-sh
ms.author: sihamilt
breadcrumb_path: /defender-endpoint/breadcrumb/toc.json
feedback_system: Standard
permissioned-type: public
feedback_product_url: https://techcommunity.microsoft.com/t5/security-compliance-and-identity/ct-p/MicrosoftSecurityandCompliance
ms.service: defender-endpoint
ms.subservice: onboard
ms.localizationpriority: medium
ms.collection:
- m365-security
- tier3
ms.topic: troubleshooting
ms.date: 2025-02-24T00:00:00Z
document_id: 104add36-86b3-22e6-3b89-c3536424c407
document_version_independent_id: 104add36-86b3-22e6-3b89-c3536424c407
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-endpoint/troubleshoot-siem.md
site_name: Docs
depot_name: Learn.defender-endpoint
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: troubleshoot-siem
moniker_range_name: ''
source_path: defender-endpoint/troubleshoot-siem.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-endpoint/troubleshoot-siem.md
---

# Troubleshoot SIEM tool integration issues in Microsoft Defender for Endpoint - Microsoft Defender for Endpoint

Note

**Try our new APIs using MS Graph security API**. Find out more at: [Use the Microsoft Graph security API - Microsoft Graph | Microsoft Learn](/en-us/graph/api/resources/security-api-overview).

The new Microsoft Defender XDR alerts API, released to public preview in MS Graph, is the official and recommended API for customers migrating from the SIEM API. See [Migrate from the MDE SIEM API to the Microsoft Defender XDR alerts API](configure-siem).

You might need to troubleshoot issues while pulling detections in your SIEM tools.

This page provides detailed steps to troubleshoot issues you might encounter.

## Learn how to get a new client secret

If your client secret expires or if you've misplaced the copy provided when you were enabling the SIEM tool application, you'll need to get a new secret.

1. Log in to the [Azure management portal](https://portal.azure.com).
2. Select **Microsoft Entra ID**.
3. Select your tenant.
4. Click **App registrations**. Then in the applications list, select the application.
5. Select **Certificates & Secrets** section, Click on New Client Secret, then provide a description and specify the validity duration.
6. Click **Save**. The key value is displayed.
7. Copy the value and save it in a safe place.

## Error when getting a refresh access token

If you encounter an error when trying to get a refresh token when using the threat intelligence API or SIEM tools, you'll need to add reply URL for relevant application in Microsoft Entra ID.

1. Log in to the [Azure management portal](https://ms.portal.azure.com).
2. Select **Microsoft Entra ID**.
3. Select your tenant.
4. Click **App Registrations**. Then in the applications list, select the application.
5. Add the following URL:

    - For the European Union: `https://winatpmanagement-eu.securitycenter.windows.com/UserAuthenticationCallback`
    - For the United Kingdom: `https://winatpmanagement-uk.securitycenter.windows.com/UserAuthenticationCallback`
    - For the United States: `https://winatpmanagement-us.securitycenter.windows.com/UserAuthenticationCallback`.
6. Click **Save**.

## Error while enabling the SIEM connector application

If you encounter an error when trying to enable the SIEM connector application, check the pop-up blocker settings of your browser. It might be blocking the new window being opened when you enable the capability.