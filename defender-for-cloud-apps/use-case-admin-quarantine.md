---
title: Protect files with admin quarantine - Microsoft Defender for Cloud Apps | Microsoft Learn
description: This tutorial describes the scenario for using admin quarantine to control data breaches.
canonicalUrl: https://learn.microsoft.com/en-us/defender-cloud-apps/use-case-admin-quarantine
platformId: 92fa3bf3-7500-0822-e7d8-0e7030d7d68e
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
feedback_system: Standard
feedback_product_url: https://docs.microsoft.com/cloud-app-security/support-and-ts
breadcrumb_path: /defender-cloud-apps/breadcrumb/toc.json
author: Mravela
ms.author: mravela
ms.collection: M365-security-compliance
ms.service: defender-for-cloud-apps
ms.suite: ems
ms.date: 2026-12-28T00:00:00Z
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1032
ms.topic: tutorial
ms.reviewer: mayaabelson
document_id: 07d6d03d-c5a4-124e-81c4-de89c4f7708c
document_version_independent_id: 07d6d03d-c5a4-124e-81c4-de89c4f7708c
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud-apps/use-case-admin-quarantine.md
site_name: Docs
depot_name: Learn.defender-cloud-apps
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: use-case-admin-quarantine
moniker_range_name: ''
source_path: defender-for-cloud-apps/use-case-admin-quarantine.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud-apps/use-case-admin-quarantine.md
---

# Protect files with admin quarantine - Microsoft Defender for Cloud Apps

Important

Data Loss Prevention (DLP) file policies in Microsoft Defender for Cloud Apps are being retired:

- SharePoint and OneDrive workloads: January 6, 2027.
- Non-Microsoft workloads: April 30, 2027.

To maintain file-based data protection, [Migrate file policies to Microsoft Purview](migrate-file-policies-to-purview).

[File policies](data-protection-policies) are a great tool for finding threats to your information protection policies. For instance, create file policies that find places where users stored sensitive information, credit card numbers, and third-party ICAP files in your cloud.

In this tutorial, you'll learn how to use the SaaS security capabilities in Microsoft Defender to detect unwanted files stored in your cloud that leave you vulnerable, and take immediate action to stop them in their tracks and lock down the files that pose a threat by using **Admin quarantine** to protect your files in the cloud, remediate problems, and prevent future leaks from occurring.

- Understand how quarantine works
- Set up admin quarantine

## Understand how quarantine works

Note

- For a list of apps that support admin quarantine, see the list of [governance actions](governance-actions).
- Files labeled by Defender can't be quarantined.
- Defender admin quarantine actions is limited to 100 actions per day.
- Sharepoint sites that are renamed either directly or as part of domain rename can't be used as a folder location for admin quarantine.

1. When a file matches a policy, the **Admin quarantine** option is available for the file.
2. Set an automated quarantine action in the policy.

    [![quarantine automatically.](media/quarantine-automated.png)](media/quarantine-automated.png#lightbox)
3. When **Admin quarantine** is applied, the following things occur behind the scenes:

    1. The original file is moved to the admin quarantine folder you set.
    2. The original file is deleted.
    3. A tombstone file is uploaded to the original file location.

        ![quarantine tombstone.](media/quarantine-tombstone.png)
    4. The user can only access the tombstone file. In the file, they can read the custom guidelines provided by IT and the correlation ID to give IT to release the file.
4. When you receive the alert that a file has been quarantined, go to **Policies** -&gt; **Policy Management**. Then select the **Information Protection** tab. In the row with your file policy, choose the three dots at the end of the line, and select **View all matches**. This brings you the report of matches, where you can see the matching and quarantined files:

    [![Quarantined files.](media/quarantine-alerts.png)](media/quarantine-alerts.png#lightbox)
5. After a file is quarantined, use the following process to remediate the threat situation:

    1. Inspect the file in the quarantined folder on SharePoint online.
    2. You can also look at the audit logs to deep dive into the file properties.
    3. If you find the file is against corporate policy, run the organization's Incident Response (IR) process.
    4. If you find that the file is harmless, you can restore the file from quarantine. At that point the original file is released, and copied back to the original location. The tombstone is deleted, and the user can access the file.

        ![quarantine restore.](media/quarantine-restore.png)
6. Validate that the policy runs smoothly. Then, you can use the automatic governance actions in the policy to prevent further leaks and automatically apply an Admin quarantine when the policy is matched.

Note

When you restore a file:

- Original shares aren't restored, default folder inheritance applied.
- The restored file contains only the most recent version.
- The quarantine folder site access management is the customer's responsibility.

## Set up admin quarantine

1. Set file policies that detect breaches. Examples of these types of policies include:

    - A metadata only policy such as a sensitivity label in SharePoint Online
    - A native data loss prevention (DLP) policy such as a policy that searches for credit card numbers
    - An ICAP third-party policy such as a policy that looks for Vontu
2. Set a quarantine location:

    1. For Microsoft 365 SharePoint or OneDrive for Business, you can't put files in admin quarantine as part of a policy until you set it up:

        ![quarantine warning.](media/quarantine-warning.png)

        To set admin quarantine settings, in the Microsoft Defender portal, select **Settings**. Then choose **SaaS security**. Under **Information Protection**, choose **Admin quarantine**. Provide a site for the quarantine folder location and a user notification that your user will receive when their file is quarantined.

        [![Screenshot of admin quarantine settings under SaaS security.](media/quarantine-settings.png)](media/quarantine-settings.png#lightbox)

        Note

        Defender creates a quarantine folder on the selected site.
    2. For Box, the quarantine folder location and user message can't be customized. The folder location is the drive of the admin who connected Box to Defender for Cloud Apps and the user message is: This file was quarantined to your administrator's drive because it might violate your company's security and compliance policies. Contact your IT administrator for help.