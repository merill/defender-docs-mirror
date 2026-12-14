---
title: Respond to and Mitigate Threats in Microsoft Defender for Business - Microsoft Defender for Business | Microsoft Learn
description: Learn how to investigate, respond to, and mitigate detected threats in Microsoft Defender for Business through an example workflow in the Defender portal.
canonicalUrl: https://learn.microsoft.com/en-us/defender-business/mdb-respond-mitigate-threats
platformId: 889ce437-a165-cbce-2df0-3f0096fb9266
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: noa-cafri-microsoft
ms.author: noacafri
breadcrumb_path: /defender-business/breadcrumb/toc.json
feedback_system: Standard
permissioned-type: public
feedback_product_url: https://techcommunity.microsoft.com/t5/security-compliance-and-identity/ct-p/MicrosoftSecurityandCompliance
ms.topic: how-to
ms.service: defender-business
ms.localizationpriority: medium
ms.date: 2026-07-03T00:00:00Z
ms.reviewer: nehabha
ms.collection:
- SMB
- m365-security
- m365-initiative-defender-business
- tier1
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1016
document_id: b1a6ce9c-7cdf-f5fb-df13-674aea178fa8
document_version_independent_id: b1a6ce9c-7cdf-f5fb-df13-674aea178fa8
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-business/mdb-respond-mitigate-threats.md
site_name: Docs
depot_name: Learn.defender-business
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: mdb-respond-mitigate-threats
moniker_range_name: ''
source_path: defender-business/mdb-respond-mitigate-threats.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-business/mdb-respond-mitigate-threats.md
---

# Respond to and Mitigate Threats in Microsoft Defender for Business - Microsoft Defender for Business

The Microsoft Defender portal enables your security team to respond to and mitigate detected threats. This article walks you through an example of how you can use Defender for Business to review threat indicators on the Home page, investigate at-risk devices in the device inventory, and take response actions such as running an antivirus scan or initiating an automated investigation.

## View detected threats

Use the following steps to view detected threats in the Defender portal and take response actions.

1. Go to the [Microsoft Defender portal](https://security.microsoft.com) and sign in.
2. Notice the cards on the Home page. These cards show how many threats were found, how many user accounts were affected, and which devices or other assets are at risk. The following image is an example:

    ![Screenshot of cards in the Microsoft Defender portal](media/mdb-examplecards.png)
3. Select a button or link on a card to view more details. For example, the **Devices at risk** card has a **View details** button. Select the **View details** button to open the **Devices** list, as shown in the following image:

    ![Screenshot of device inventory](media/mdb-device-inventory.png)

    The **Devices** page lists company devices with their risk level and exposure level.
4. Select an item, such as a device. A flyout pane opens with more details about alerts and incidents for the selected device, as shown in the following image:

    ![Screenshot of the flyout pane for a selected device](media/mdb-deviceinventory-selecteddeviceflyout.png)
5. On the flyout pane, review the details. Select the ellipsis (...) to open a menu of available actions, as shown in the following image:

    ![Screenshot of available actions for a selected device](media/mdb-deviceinventory-selecteddeviceflyout-menu.png)
6. Select an available action. For example, you might choose **Run antivirus scan**, which starts a quick scan with Microsoft Defender Antivirus on the device. Or, you could select **Initiate Automated Investigation** to trigger an automated investigation on the device.