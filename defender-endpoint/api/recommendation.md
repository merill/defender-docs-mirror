---
title: Recommendation methods and properties - Microsoft Defender for Endpoint | Microsoft Learn
description: Retrieves the top recent alerts.
canonicalUrl: https://learn.microsoft.com/en-us/defender-endpoint/api/recommendation
platformId: 0e0f1d30-25c2-54c1-1cf5-52ce28153dcd
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: noa-cafri-microsoft
ms.author: noacafri
breadcrumb_path: /defender-endpoint/breadcrumb/toc.json
feedback_system: Standard
permissioned-type: public
feedback_product_url: https://techcommunity.microsoft.com/t5/security-compliance-and-identity/ct-p/MicrosoftSecurityandCompliance
ms.service: defender-endpoint
ms.localizationpriority: medium
ms.collection:
- m365-security
- tier3
- must-keep
ms.topic: reference
ms.subservice: reference
ms.custom: api
ms.date: 2025-11-13T00:00:00Z
document_id: 9113f264-a254-441c-7c80-9f1512046de4
document_version_independent_id: 9113f264-a254-441c-7c80-9f1512046de4
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-endpoint/api/recommendation.md
site_name: Docs
depot_name: Learn.defender-endpoint
schema: Conceptual
toc_rel: ../toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: api/recommendation
moniker_range_name: ''
source_path: defender-endpoint/api/recommendation.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-endpoint/api/recommendation.md
---

# Recommendation methods and properties - Microsoft Defender for Endpoint

Important

Some information in this article relates to a prereleased product which may be substantially modified before it's commercially released. Microsoft makes no warranties, expressed or implied, with respect to the information provided here.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| id | String | Recommendation ID |
| productName | String | Related software name |
| recommendationName | String | Recommendation name |
| Weaknesses | Long | Number of discovered vulnerabilities |
| Vendor | String | Related vendor name |
| recommendedVersion | String | Recommended version |
| recommendedProgram | String | Recommended program |
| recommendedVendor | String | Recommended vendor |
| recommendationCategory | String | Recommendation category. Possible values are: `Accounts`, `Application`, `Network`, `OS`, `SecurityControls` |
| subCategory | String | Recommendation subcategory |
| severityScore | Double | Potential impact of the configuration to the organization's Microsoft Secure Score for Devices (1-10) |
| publicExploit | Boolean | Public exploit is available |
| activeAlert | Boolean | Active alert is associated with this recommendation |
| associatedThreats | String collection | Threat analytics report is associated with this recommendation |
| remediationType | String | Remediation type. Possible values are: `ConfigurationChange`,`Update`,`Upgrade`,`Uninstall` |
| Status | Enum | Recommendation exception status. Possible values are: `Active` and `Exception` |
| configScoreImpact | Double | Microsoft Secure Score for Devices impact |
| exposureImpact | Double | Exposure score impact |
| totalMachineCount | Long | Number of installed devices |
| exposedMachinesCount | Long | Number of installed devices that are exposed to vulnerabilities |
| nonProductivityImpactedAssets | Long | Number of devices that aren't affected |
| relatedComponent | String | Related software component |
| exposedCriticalDevices | Numeric | The sum of critical devices in all levels of criticality except "not critical" for a particular recommendation |