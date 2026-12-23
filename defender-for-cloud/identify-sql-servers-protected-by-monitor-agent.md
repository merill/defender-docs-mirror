---
title: Identify SQL Servers protected by Microsoft Monitoring Agent - Microsoft Defender for Cloud | Microsoft Learn
description: Learn how to identify SQL Server instances still using the legacy Microsoft Monitoring Agent (MMA) so you can deploy Azure Arc and migrate to the updated agent.
canonicalUrl: https://learn.microsoft.com/en-us/azure/defender-for-cloud/identify-sql-servers-protected-by-monitor-agent
platformId: af64b92c-605a-cbd6-781a-adbeb40aa2e2
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
breadcrumb_path: /azure/breadcrumb/defender-for-cloud/toc.json
feedback_help_link_url: https://techcommunity.microsoft.com/t5/microsoft-defender-for-cloud/bd-p/MicrosoftDefenderCloud
feedback_help_link_type: ask-the-community
permissioned-type: public
feedback_product_url: ''
adobe-target: true
author: CESANU
ms.author: cesanu
ms.service: defender-for-cloud
ms.topic: how-to
ms.date: 2026-12-23T00:00:00Z
ms.custom: msecd-doc-authoring-1032
ai-usage: ai-assisted
document_id: a3f709bd-79a3-a57a-8f8c-c3756ed607c9
document_version_independent_id: 3ddfb898-1c51-5fc9-74f3-19b0714c1efc
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud/identify-sql-servers-protected-by-monitor-agent.md
site_name: Docs
depot_name: Learn.defender-for-cloud
schema: Conceptual
toc_rel: toc.json
feedback_system: None
asset_id: defender-for-cloud/identify-sql-servers-protected-by-monitor-agent
moniker_range_name: ''
source_path: defender-for-cloud/identify-sql-servers-protected-by-monitor-agent.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud/identify-sql-servers-protected-by-monitor-agent.md
---

# Identify SQL Servers protected by Microsoft Monitoring Agent - Microsoft Defender for Cloud

Microsoft Defender for Cloud's Defender for SQL Server on Machines plan provides database security to protect SQL Server instances hosted on Azure, Amazon Web Services (AWS), Google Cloud Platform (GCP), and on-premises machines. With the retirement of the Microsoft Monitoring Agent (MMA) on August 1, 2024, the Defender for SQL Server on Machines plan requires that you meet prerequisites and deploy Azure Arc on all non-Azure SQL Server instances. For prerequisites, see [Defender for SQL prerequisites](defender-for-sql-usage#prerequisites).

Important

On **February 23, 2027**, [MMA-based protection retires](release-notes#defender-for-sql-on-machines-protection-based-on-microsoft-monitoring-agent-mma-retirement) only for the Defender for SQL on Machines plan in Azure Public and Azure Government clouds. If your non-Azure SQL Server instances are protected through MMA, connect each affected machine to Azure Arc before that date to keep protection. Otherwise, protection and billing under this plan stop for those instances.

Once Azure Arc is deployed and following the [release on the updated agent](release-notes-archive#update-to-defender-for-sql-servers-on-machines-plan), your SQL Server instances migrate automatically to the updated agent. To ensure your SQL servers are correctly protected, install Azure Arc. For setup steps, see [Connect on-premises machines by using Azure Arc](quickstart-onboard-machines#connect-on-premises-machines-by-using-azure-arc).

Note

Migrating to the updated agent might affect your pricing. For information regarding the plan pricing, review [Microsoft Defender for Cloud pricing](https://azure.microsoft.com/pricing/details/defender-for-cloud/).

## Determine which SQL servers are protected by the legacy MMA

You can identify SQL servers onboarded to the Defender for SQL Server on Machines plan with the legacy MMA in your environment without Azure Arc installed.

You can also use the [SQL Servers on Machines MMA Helper workbook](https://portal.azure.com/#blade/AppInsightsExtension/UsageNotebookBlade/ComponentId/Azure%20Security%20Center/ConfigurationId/community-Workbooks%2FAzure%20Security%20Center%2FSQL%20Servers%20on%20Machines%20MMA%20Helper/WorkbookTemplateName/SQL%20Servers%20on%20Machines%20MMA%20Helper) in the Azure portal to identify machines protected by MMA.

[![Screenshot of the SQL Servers on Machines MMA Helper workbook showing subscriptions, Log Analytics workspaces, and MMA-reporting machines.](media/identify-sql-servers-protected-by-mma/defender-for-sql-microsoft-monitoring-agent-workbook.png)](media/identify-sql-servers-protected-by-mma/defender-for-sql-microsoft-monitoring-agent-workbook.png#lightbox)

To identify these machines by using Azure Resource Graph Explorer, follow these steps:

1. Sign in to the [Azure portal](https://portal.azure.com).
2. Search for and select **Azure Resource Graph Explorer**.
3. Copy and paste the following query into the query window:

    ```kusto
        securityresources
        | where type =~ "microsoft.security/assessments"
        | extend scanner = (// AssessmentsQueryBuilder.columnDefinitions.scanner
                (tostring(
            coalesce(bag_keys(parse_json(tostring(properties.additionalData.ScannersDetails)))[0], bag_keys(parse_json(tostring(properties.additionalData.ScannersDetails)))[0],
            properties.additionalData.scanner, properties.additionalData.scanner, 
            properties.additionalData.Scanner, properties.additionalData.Scanner, 
            properties.additionalData.SecretScannerName, properties.additionalData.SecretScannerName,
            properties.additionalData.ToolName, properties.additionalData.ToolName,
            properties.additionalData.ScannerName, properties.additionalData.ScannerName,
            "N/A"))))
                        | where scanner in~ ("SQL Vulnerability Assessment")
        | extend source = (// AssessmentsQueryBuilder.columnDefinitions.source
                (trim(' ', tolower(coalesce(tostring(properties.resourceDetails.Source), tostring(properties.resourceDetails.source))))))
        | extend resourceId = (// AssessmentsQueryBuilder.columnDefinitions.resourceId
                (tolower(trim(" ", tostring(case(source =~ "azure", coalesce(properties.resourceDetails.Id, properties.resourceDetails.id),
            (// AssessmentsQueryBuilder.predicates.newAwsAssessmentIndicator
            (source =~ "aws" and isnotempty(tostring(properties.resourceDetails.ConnectorId)))), coalesce(properties.resourceDetails.Id, properties.resourceDetails.id),
            (// AssessmentsQueryBuilder.predicates.newGcpAssessmentIndicator
            (source =~ "gcp" and isnotempty(tostring(properties.resourceDetails.ConnectorId)))), coalesce(properties.resourceDetails.Id, properties.resourceDetails.id),
            source =~ "aws", properties.resourceDetails.AzureResourceId,
            source =~ "gcp", properties.resourceDetails.AzureResourceId,
            split(id, "/providers/Microsoft.Security/assessments/")[0]
            ))))))
        | where resourceId contains "microsoft.operationalinsights"
        | extend workspaceId = tostring(properties.resourceDetails.WorkspaceId) 
        | extend machineName = tostring(properties.resourceDetails.MachineName) 
        | extend machineUuid = tostring(properties.resourceDetails.VMUUID)
        | distinct workspaceId, machineName, machineUuid 
    
    ```
4. Select **Run query**.

    [![Screenshot that shows the pasted query and where to find the Run query button.](media/identify-sql-servers-protected-by-mma/run-query.png)](media/identify-sql-servers-protected-by-mma/run-query.png#lightbox)
5. For any results returned, [connect hybrid machines with Azure Arc-enabled servers](/en-us/azure/azure-arc/servers/learn/quick-enable-hybrid-vm). To deploy Azure Arc at scale, [connect machines using a service principal](/en-us/azure/azure-arc/servers/onboard-service-principal?tabs=portal).

## Learn more

- [Upcoming changes to Defender for SQL servers on Machines plan](release-notes-archive#update-to-defender-for-sql-servers-on-machines-plan)
- [Verify SQL machine protection](verify-machine-protection)
- [Verify SQL machine protection in government cloud](verify-machine-protection-gov)
- [Troubleshoot Defender for SQL on Machines configuration](troubleshoot-sql-machines-guide)