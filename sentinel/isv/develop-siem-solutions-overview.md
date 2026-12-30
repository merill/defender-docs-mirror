---
title: Develop a SIEM solution for Microsoft Sentinel | Microsoft Learn
description: Learn how to develop a SIEM solution for Microsoft Sentinel.
canonicalUrl: https://learn.microsoft.com/en-us/azure/sentinel/isv/develop-siem-solutions-overview
platformId: ffe1b9d0-6e06-4742-8b7d-9bd23ecbb268
locale: en-us
uhfHeaderId: azure
page_type: conceptual
author: oferInbar
ms.author: oferinbar
breadcrumb_path: ../breadcrumb/toc.json
feedback_help_link_url: https://learn.microsoft.com/answers/tags/423/microsoft-sentinel/
feedback_help_link_type: get-help-at-qna
feedback_product_url: https://feedback.azure.com/d365community/forum/79b1327d-d925-ec11-b6e6-000d3a4f06a4
feedback_system: Standard
learn_banner_products: azure
permissioned-type: public
recommendations: true
recommendation_types:
- Training
- Certification
ms.suite: office
adobe-target: true
ms.service: microsoft-sentinel
ms.subservice: sentinel-siem
search.appverid: met150
ms.reviewer: rmoriarty
ms.topic: concept-article
ms.date: 2026-12-21T00:00:00Z
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1012
document_id: e12ed736-6dce-137c-96c9-1b9fa984efb2
document_version_independent_id: 6f53cfae-e276-c3c6-3c9f-05bc2503d1a5
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/sentinel/isv/develop-siem-solutions-overview.md
site_name: Docs
depot_name: Azure.sentinel-azure
schema: Conceptual
toc_rel: ../toc.json
asset_id: sentinel/isv/develop-siem-solutions-overview
moniker_range_name: ''
source_path: sentinel/isv/develop-siem-solutions-overview.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/sentinel/isv/develop-siem-solutions-overview.md
---

# Develop a SIEM solution for Microsoft Sentinel

Microsoft Sentinel solutions let independent software vendors (ISVs) and partners package data connectors and security content for the Microsoft Sentinel content hub and Azure Marketplace. Content can include Sentinel workbooks, analytic rules, hunting queries, playbooks, parsers, Microsoft Defender XDR Custom Detections (`XDR Detections/`), and Defender Workbooks (`XDR Workbooks/`).

A solution can contain Sentinel content, Defender XDR content, or both in one offer. A solution that contains both is a *hybrid solution*. For custom detection authoring and migration guidance, see [Create and publish custom detections for Microsoft Sentinel solutions](sentinel-custom-detections-create).

Note

If you're an ISV building a Microsoft Sentinel integration, the Microsoft App Assure team might be able to assist throughout the process. To engage the team, send an email to azuresentinelpartner@microsoft.com.

| Phase | Activities |
| --- | --- |
| **Learn** | Learn about Sentinel and Defender XDR content, identify what to build, create publisher accounts, set up your environment |
| **Build** | Choose Authoring or Qualification, build the content, and prepare the draft offer and attribution ID for new XDR offers |
| **Test** | Generate a V3.1 candidate, run official checks, complete approved lab tests, and submit the PR with review evidence |
| **Publish** | Complete the Partner Center offer, test the preview, and go live after PR approval and merge |
| **Preview** | Inform customers, resolve support issues, monitor for four weeks |
| **Go to Market** | Remove the preview flag, listen to customers, enhance your solution |

## Learn

Before you begin building, complete the following steps:

- **Learn about Microsoft Sentinel and Defender XDR.** Understand how customers discover and install solution content from the content hub. Sentinel analytic rules and Defender XDR Custom Detections have different authoring and runtime requirements. See [What is Microsoft Sentinel?](../overview), [Create and publish custom detections](sentinel-custom-detections-create), and the [solutions catalog](https://aka.ms/sentinelsolutionscatalog).
- **Identify what to build.** Select Sentinel content, Defender XDR content, or both. Use `Workbooks/` for Sentinel workbooks, `XDR Workbooks/` for Defender Workbooks, `Analytic Rules/` for Sentinel analytic rules, and `XDR Detections/` for custom detections. You can also include hunting queries, playbooks, and parsers. Identify the required telemetry and decide whether to build a connector or use existing data sources. See Build a data connector and [Create and publish custom detections](sentinel-custom-detections-create).
- **Review the docs.** Review the [general contribution guidelines for Microsoft Sentinel](https://aka.ms/sentinelgithubcontributionguidelines) and the [Microsoft Sentinel GitHub wiki](https://github.com/Azure/Azure-Sentinel/wiki#get-started).
- **Become a Cloud Partner and create a publisher account.** Solutions are published through the [Microsoft Partner Center](/en-us/partner-center/overview). You need a publisher account before you can submit your solution to Azure Marketplace. For more information, see [Create a commercial marketplace account in Partner Center](/en-us/azure/marketplace/create-account).

## Build

In the build phase, you set up your development environment, then create your connector and solution content.

### Provision your environment

Before building, configure your development environment so you can author, test, and submit solution content. Offline authoring and structural validation don't require a customer tenant or permission to write to Azure. Live qualification requires an approved nonproduction target, data, licenses, and permissions.

Use GitHub Copilot CLI or a Copilot-enabled IDE for the recommended AI-assisted workflow. For XDR authoring and packaging, also install:

- Python 3.11 or 3.12. To run the toolkit CLI directly, install it from the repository root with `pip install -e Tools/SentinelToXDRMigration`.
- PowerShell 7 and the dependencies in the repository's [packaging guidance](https://github.com/Azure/Azure-Sentinel/blob/master/Tools/Create-Azure-Sentinel-Solution/V3/README.md) and [local validation guidance](https://github.com/Azure/Azure-Sentinel/tree/master/.script/local-validation).

Use tools and schemas from the same checkout.

#### Fork and clone the repository

To fork and clone the Azure-Sentinel repository, follow these steps:

1. In GitHub, go to the [Azure-Sentinel repository](https://github.com/Azure/Azure-Sentinel) and select **Fork**.
2. Clone your fork to your local machine:

    ```bash
    git clone https://github.com/<your-github-username>/Azure-Sentinel.git
    cd Azure-Sentinel
    ```
3. Add the upstream remote so you can pull in the latest changes:

    ```bash
    git remote add upstream https://github.com/Azure/Azure-Sentinel.git
    ```

#### Set up a dev/test workspace

For live testing of Sentinel connectors and content, use an approved nonproduction Microsoft Sentinel workspace. You don't need this workspace for offline authoring. See [Onboard Microsoft Sentinel](../quickstart-onboard).

After your workspace is provisioned, assign the following permissions:

- **Microsoft Sentinel Contributor** on the workspace to deploy and manage resources.
- **Log Analytics Contributor** on the workspace to create and manage custom tables and data collection rules (DCRs).
- **Contributor** on the resource group to deploy Azure Resource Manager (ARM) templates during testing.

These Azure roles don't grant Defender XDR permissions. For live Defender testing, verify the licenses for the required workloads, access to the queried tables, and permissions to manage custom detections. See [Required permissions for managing custom detections](/en-us/defender-xdr/custom-detection-rules#required-permissions-for-managing-custom-detections). Obtain explicit approval for the exact target and operations before deployment, data ingestion, or activation.

#### Onboard to the Defender portal

When your content uses Sentinel data in Defender, connect the test workspace to the [Defender portal](https://security.microsoft.com/). Verify that the required tables are available in advanced hunting, then test installation and runtime behavior. Defender-native content still needs the applicable workload licenses and permissions, but offline authoring doesn't require workspace onboarding. For more information, see [Microsoft Sentinel in the Microsoft Defender portal](../microsoft-sentinel-defender-portal).

### Build a solution

A Microsoft Sentinel solution is a folder of connector and content files that the packaging tool assembles into a deployable package.

**AI-assisted workflow (recommended)**

Use GitHub Copilot CLI or a Copilot-enabled IDE to prepare the folder structure, author content, register selected files, and run the repository's deterministic tools. For example:

> 
> Create `Solutions/Contoso` with the selected Sentinel content, Defender XDR Custom Detections, and Defender Workbooks. Register the reviewed files in the solution data file. Verify dependencies, offer identity, attribution, and release notes for version `3.2.2`. Use the V3.1 workflow and official validation. Report failed and skipped checks. Don't deploy, ingest data, activate content, submit a PR, or publish without my approval.

Review generated content against your telemetry and requirements. The following folder and file instructions are a **manual setup reference** for review or use as a fallback.

#### Create your solution folder structure in GitHub

To set up your solution's folder structure, follow these steps:

1. Create and switch to a new branch on your fork. Use a descriptive name such as `add-<YourSolutionName>-solution`:

    ```powershell
    git checkout -b add-<YourSolutionName>-solution
    ```
2. Create a folder with your solution name under `Solutions/`:

    ```text
    Solutions/<YourSolutionName>/
    ├── Data/
    │   └── Solution_<YourSolutionName>.json
    ├── SolutionMetadata.json
    ├── ReleaseNotes.md
    ├── Data Connectors/
    ├── Workbooks/
    ├── XDR Workbooks/
    ├── Analytic Rules/
    ├── XDR Detections/
    ├── Hunting Queries/
    ├── Playbooks/
    └── Parsers/
    ```

    | File / Folder | Required | Contents |
    | --- | --- | --- |
    | `Data/Solution_<YourSolutionName>.json` | Required | Solution manifest that lists every content file in the solution and drives the package creation tool |
    | `SolutionMetadata.json` | Required | Publisher and marketplace metadata: publisher ID, offer ID, categories, and support info |
    | `ReleaseNotes.md` | Required | Versioned change history table, required for every package submission |
    | `Data Connectors/` | Optional | Connector JSON files, or Azure Functions code for function-based connectors |
    | `Workbooks/` | Optional | Microsoft Sentinel workbook JSON files and black/white preview screenshots |
    | `XDR Workbooks/` | Optional | Defender Workbook JSON files with XDR metadata and dependencies |
    | `Analytic Rules/` | Optional | YAML analytic rule templates |
    | `XDR Detections/` | Optional | Defender XDR Custom Detection YAML files |
    | `Hunting Queries/` | Optional | YAML hunting query templates |
    | `Playbooks/` | Optional | Playbook JSON files and Azure Logic Apps custom connector definitions |
    | `Parsers/` | Optional | YAML Kusto function/parser definitions |

    The content subfolders are optional. Only create the folders that apply to your solution. You aren't required to include every content type, but meeting the minimum content requirements improves your quality score.

    For an example of a complete folder structure, open the [Solutions/](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions) folder in the repository and browse some of the existing solutions.

#### Create the solution packaging files

**`Data/Solution_<YourSolutionName>.json`**

This file drives the packaging tool. V3.1 (`createSolutionV3_1.ps1` / `package-v3-1`) is required when a solution includes Defender XDR content (`XDR Detections` or `XDR Workbooks`), and recommended when preparing solutions for hybrid support. The file selects the content to assemble into `mainTemplate.json`. Each content type is an array with one entry per selected file. For more information, see Package your solution.

In the following example, the solution has two analytic rules, one custom detection, and one workbook for each platform. Remove unused Sentinel content keys, such as `"Playbooks"`. An explicitly empty `"XDR Detections"` or `"XDR Workbooks"` array selects no content of that type.

```json
{
  "Name": "Contoso MyProduct",
  "Author": "Contoso - support@contoso.com",
  "Logo": "<img src=\"https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/contoso.svg\" width=\"75px\" height=\"75px\">",
  "Description": "The Contoso MyProduct solution for Microsoft Sentinel enables you to ingest MyProduct logs into Microsoft Sentinel.",
  "BasePath": "C:/GitHub/Azure-Sentinel/Solutions/Contoso MyProduct",
  "Version": "3.2.2",
  "Metadata": "SolutionMetadata.json",
  "TemplateSpec": true,
  "Data Connectors": [
    "Data Connectors/ContosoMyProduct.json"
  ],
  "Workbooks": [
    "Workbooks/ContosoMyProductWorkbook.json"
  ],
  "XDR Workbooks": [
    "XDR Workbooks/ContosoMyProductWorkbook.json"
  ],
  "Analytic Rules": [
    "Analytic Rules/ContosoMyProductSuspiciousLogin.yaml",
    "Analytic Rules/ContosoMyProductDataExfiltration.yaml"
  ],
  "XDR Detections": [
    "XDR Detections/ContosoMyProductSuspiciousLogin.yaml"
  ],
  "Hunting Queries": [
    "Hunting Queries/ContosoMyProductThreatHunt.yaml"
  ],
  "Parsers": [
    "Parsers/ContosoMyProduct.yaml"
  ],
  "Playbooks": [
    "Playbooks/ContosoMyProduct-EnrichIncident/azuredeploy.json"
  ]
}
```

| Field | Notes |
| --- | --- |
| `Name` | Alphanumeric and spaces only. No hyphens, underscores, or symbols. |
| `Author` | Format: `Organization - email@domain.com` |
| `Logo` | HTML `<img>` tag pointing to your logo SVG at the raw GitHub URL under `Logos/`. See Add your logo for file requirements and validation rules. |
| `BasePath` | Your local repo path to the solution folder. Not used at runtime. |
| `Version` | Must match `SolutionMetadata.json` and `mainTemplate.json`. |
| `TemplateSpec` | Check existing solutions in the repo for the correct value for your connector type. |
| Content arrays | One entry per selected file, with paths relative to `BasePath`. Keep Sentinel and XDR content in separate arrays. An explicitly empty XDR array selects no content of that type. |

Keep the solution release version separate from the independent XDR content versions:

| Version | Supported range for V3.1 |
| --- | --- |
| Solution release | `>= 3.2.2` and `< 4.0.0` (required for every solution package built with V3.1, including packages with no selected XDR content). Keep the solution metadata, data file, release notes, generated package, ZIP filename, and Partner Center version consistent. |
| Independent XDR content | `>= 3.1.0` and `< 4.0.0`. Use the detection's `version` or the Defender Workbook's `xdrMetadata.version`. Packaged Defender Workbook Content Hub registrations use the solution release version. |

The sample uses `3.2.2`. Don't downgrade an existing solution to match the sample. These release versions aren't schema versions or ARM API versions.

**`SolutionMetadata.json`**

This file contains the marketplace and publisher metadata used during Partner Center certification.

```json
{
  "publisherId": "contoso",
  "offerId": "contoso-myproduct-sentinel",
  "version": "3.2.2",
  "trackingId": "pid-<guid>-partnercenter",
  "firstPublishDate": "2026-11-18",
  "lastPublishDate": "2026-11-18",
  "providers": [
    "Contoso"
  ],
  "categories": {
    "domains": [
      "Security - Threat Intelligence"
    ]
  },
  "support": {
    "name": "Contoso",
    "email": "support@contoso.com",
    "tier": "Partner",
    "link": "https://support.contoso.com"
  }
}
```

`publisherId` and `offerId` come from your Partner Center offer. `support.tier` should be `"Partner"` for ISV solutions. For valid `categories.domains` values, see the [solutions catalog](../sentinel-solutions#categories-for-microsoft-sentinel-out-of-the-box-content-and-solutions).

When the solution includes Defender XDR content, set `trackingId` to the complete Partner Center Customer Usage Attribution ID (`pid-<guid>-partnercenter`), never a bare GUID, Partner ID, plan ID, or generated placeholder. For Sentinel-only solutions without XDR content, omit placeholder `trackingId` values.

- **Existing published solutions:** V3.1 automatically looks up `trackingId` (`pid-<guid>-partnercenter`) from the public Marketplace catalog using `publisherId` and `offerId` (when a single unambiguous marker resolves) and persists it to `SolutionMetadata.json`. Verify the resolved value.
- **Net-new (cold-start) offers, or when auto-lookup can't resolve a single marker:** Create a draft **Azure Application** offer and **Solution template** plan in Partner Center before packaging, copy the full `pid-<guid>-partnercenter` value from **Plan overview &gt; Technical configuration**, and set `trackingId` in `SolutionMetadata.json`. Creating a draft isn't publication; publish only after PR approval and merge. See [Publish SIEM solutions to Microsoft Sentinel](publish-sentinel-solutions#prerequisites).

| Field | Notes |
| --- | --- |
| `publisherId` | Your Partner Center publisher ID. |
| `offerId` | Your Partner Center offer ID. This value is set when you create the offer in Partner Center and **cannot be changed after creation**. The value must match the Offer ID in Partner Center exactly. A mismatch causes certification failure. See [Create an offer in Partner Center](publish-sentinel-solutions#create-an-offer-in-partner-center). |
| `version` | The approved solution release version, for example, `3.2.2`. |
| `trackingId` | The complete Partner Center Customer Usage Attribution ID (`pid-<guid>-partnercenter`)—never a bare GUID, Partner ID, or plan ID. Required when the solution includes Defender XDR content and recommended when preparing for hybrid support. For existing published solutions, V3.1 automatically looks up and persists `trackingId` from the public Marketplace catalog using `publisherId` and `offerId` when a single unambiguous marker resolves. For net-new (cold-start) offers, or when auto-lookup can't resolve a single marker, create a draft offer and plan in Partner Center and copy `pid-<guid>-partnercenter` from **Plan overview &gt; Technical configuration**. For Sentinel-only solutions without XDR content, omit placeholder `trackingId` values. |
| `firstPublishDate` | ISO 8601 date. Set once and don't change it after initial publishing. |
| `lastPublishDate` | Update to match each new release. |
| `providers` | Array of vendor/product provider names. |
| `categories.domains` | One or more domain categories from the solutions catalog. |
| `categories.verticals` | Optional industry verticals. Omit if not applicable. |
| `support.tier` | `"Partner"` for ISV, `"Microsoft"` for Microsoft, `"Community"` for community. |

**`ReleaseNotes.md`**

The `ReleaseNotes.md` file records the change history for your solution. This file is validated during PR checks. Missing or malformed entries cause PR rejection.

The table must have exactly three columns with these exact header names (including the bold markers):

```markdown
| **Version** | **Date Modified (DD-MM-YYYY)** | **Change History** |
|---|---|---|
| 3.2.2 | 18-11-2026 | Initial solution release with Sentinel content, Custom Detections, and Defender Workbooks. |
```

**Validation rules**

- Version format: `X.Y.Z` Don't include a `v` prefix. All three parts are required.
- Versions are listed in descending order with the newest in the row first
- Date format: `DD-MM-YYYY` with hyphens (not `YYYY-MM-DD`)
- Column headers must match exactly, including the `**bold**` markers
- Change History cell must not be empty
- Add a new row for every version bump, including typo fixes

The version in `ReleaseNotes.md` must match the version in `SolutionMetadata.json`, `Data/Solution_*.json`, and the Package zip filename.

#### Add your logo

Place your logo at `Logos/<YourProductName>.svg` in the root of the repository. Reference it in `Data/Solution_<YourSolutionName>.json` using an HTML `<img>` tag pointing to the raw GitHub URL:

```json
"Logo": "<img src=\"https://raw.githubusercontent.com/Azure/Azure-Sentinel/master/Logos/YourProductName.svg\" width=\"75px\" height=\"75px\">"
```

The SVG file must meet the following requirements:

| Check | Requirement |
| --- | --- |
| File format | `.svg` extension only. PNG, JPEG, or other formats aren't allowed. |
| File size | ≤ 5 KB |
| `style=` attribute | Not allowed. Remove all inline `style="..."` attributes from elements. |
| `cls=` attribute | Not allowed |
| `xmlns:xlink` namespace | Not allowed. Remove from the `<svg>` root element. |
| `data-name` attribute | Not allowed. Illustrator adds these attributes as layer names. They must be removed. |
| `xlink:href` | Not allowed. Use inline SVG paths instead of embedded image references. |
| `<title>` tag | Not allowed. Remove any `<title>...</title>` elements. |
| Embedded PNG | Not allowed. Any `<image>` elements referencing `.png` files are rejected |
| Element `id` values | If any `id="..."` attributes are present, every value must be a valid UUID (for example, `id="a1b2c3d4-e5f6-4789-abcd-0123456789ab"`). Human-readable IDs like `id="Layer_1"` fail. All IDs must be unique within the file. |

Caution

SVG files exported directly from Adobe Illustrator, Figma, or Inkscape without cleanup almost always fail validation. Common export artifacts that must be removed include the following:

- `style="stroke: none; fill: rgb(0,0,0); ..."` on every element: replace with direct `fill` and `stroke` attributes, or remove if default
- `data-name="Layer 1"`: Illustrator layer name attribute; remove from every `<g>` element
- `xmlns:xlink="http://www.w3.org/1999/xlink"`: On the `<svg>` root; remove the entire attribute
- `<title>Layer 1</title>`: Inside the first `<g>`; remove the tag
- Non-GUID IDs like `id="Layer_1"` or `id="cls-1"`: Replace with a UUID or remove the `id` attribute entirely if it isn't referenced

A clean logo uses only `fill` and `stroke` attributes directly on path elements, with no `id` attributes unless referencing a `<defs>` element. For a minimal valid example, see [`Logos/XBOW.svg`](https://github.com/Azure/Azure-Sentinel/blob/master/Logos/XBOW.svg).

#### Build a data connector

If you're building a connector using the AI agent workflow, see [Create custom connectors using AI agent in Microsoft Sentinel](create-custom-connector-builder-agent) instead of following the steps below.

##### Choose your connector type

Microsoft Sentinel supports several connector types, many of which use the Codeless Connector Framework (CCF). Choose the one that best fits your data source and desired customer experience.

| Connector type | Best for | Guidance |
| --- | --- | --- |
| **CCF polling** | REST APIs that your connector calls on a schedule. Fully SaaS, with no agent or VM required. Includes built-in health monitoring and full Microsoft support. | [Create a codeless connector for Microsoft Sentinel](create-codeless-connector) |
| **CCF push** | Data sources that push logs to a Microsoft Sentinel endpoint. | [Microsoft Sentinel CCF push connectors (preview)](create-push-codeless-connector) |
| **CCF blob** | Data sources that write logs to Azure Blob Storage or Azure Data Lake Storage. | [Set up the Azure Storage connector](../setup-azure-storage-connector) |
| **CCF GCP** | Data sources that write logs to Google Cloud Storage. | [GCP data connector reference](../data-connection-rules-reference-gcp) |
| **CEF** | On-premises appliances that emit Common Event Format logs. Data lands in the well-known `CommonSecurityLog` table. | [Connect CEF-formatted logs](/en-us/azure/sentinel/connect-common-event-format) |
| **Syslog** | On-premises appliances that can only emit raw Syslog. Least preferred; queries require KQL parsing. | [Collect syslog data sources](/en-us/azure/sentinel/connect-syslog) |
| **Azure Functions***(legacy)* | REST APIs when CCF isn't viable due to technical limitations. Use only as a last resort. Contact azuresentinelpartner@microsoft.com before building to confirm eligibility. | [Azure Functions connector template](https://github.com/Azure/Azure-Sentinel/blob/master/DataConnectors/Templates/Connector_REST_API_AzureFunctionApp_template/DataConnector_API_AzureFunctionApp_template.json) |

##### Build the connector definition

Detailed build steps are specific to each connector type. Follow the guidance for your chosen type from the connector type table.

Use the following solutions in the Azure-Sentinel repository as references for each connector type.

| Connector type | Reference example |
| --- | --- |
| CCF polling | [SentinelOne CCF polling connector](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/SentinelOne/Data%20Connectors/SentinelOne_ccp) |
| CCF push | [Jamf Protect CCF push connector](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/Jamf%20Protect/Data%20Connectors/JamfProtect_ccp) |
| CCF blob | [Cloudflare CCF blob connector](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/Cloudflare/Data%20Connectors/CloudflareLog_CCF) |
| CCF GCP | [Google Cloud Platform audit logs connector](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/Google%20Cloud%20Platform%20Audit%20Logs/Data%20Connectors/GCPAuditLogs_ccp) |
| CEF / Syslog | [Cisco ISE CEF and Syslog connectors](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/Cisco%20ISE/Data%20Connectors) |

When your connector JSON is complete, place it in the `Data Connectors/` subfolder of your solution folder and name it `ProviderNameApplianceName.json` (no spaces).

For every authored custom-log table declaration (`*_CL`), including new schemas as well as migrated solutions, provide a meaningful, non-empty table description and a description for every declared column (distinct from Microsoft-standard table configuration). Verify that packaging preserves all table and column descriptions without semantic drift.

##### Test your connector

Important

During approved live testing, verify connector ingestion and complete live schema evidence for expected custom-log tables and columns in the approved target before testing dependent workbooks, analytic rules, or custom detections. You can author content offline from a documented schema, but offline checks don't prove data flow. See Test your package for the candidate and approval sequence.

#### Build your content

Use existing telemetry or a data connector to build content that helps customers investigate and detect threats. Select the content types that apply to your solution:

- Sentinel workbooks (`Workbooks/`)
- Defender Workbooks (`XDR Workbooks/`)
- Sentinel analytic rules (`Analytic Rules/`)
- Defender XDR Custom Detections (`XDR Detections/`)
- Hunting queries
- Playbooks
- Parsers

This content is optional but recommended. For minimum requirements and quality scoring, see [Microsoft Sentinel solution quality guidelines](sentinel-siem-solution-quality-guidance).

#### Create workbooks

Workbooks are dashboards and visualizations that help customers understand their data. Keep Microsoft Sentinel workbook JSON in `Workbooks/` and register it in the `Workbooks` array. See [Create workbooks for Microsoft Sentinel](sentinel-workbook-creation).

Keep Defender Workbook JSON in `XDR Workbooks/` and register it in the `XDR Workbooks` array. Ask Copilot to use the repository's current Defender Workbook authoring contract, including metadata and dependencies. Don't assume that moving a Sentinel workbook to this folder converts it. Review Defender Workbook checks and verify installation support in the target environment.

See the following reference examples in the Azure-Sentinel repository for guidance on workbook design and layout:

- [Microsoft Entra ID - AzureActiveDirectorySignins.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Microsoft%20Entra%20ID/Workbooks/AzureActiveDirectorySignins.json)
- [XBOW - XBOW.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/XBOW/Workbooks/XBOW.json)
- [PaloAlto-PAN-OS - PaloAltoOverview.json](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/PaloAlto-PAN-OS/Workbooks/PaloAltoOverview.json)

#### Create analytic rules

Analytic rules are templates that detect threats in your data. Each rule is a YAML file. To create an analytic rule, see [Create analytic rules for Microsoft Sentinel](sentinel-analytic-rules-creation).

See the following reference examples in the Azure-Sentinel repository for guidance on analytic rule design and layout:

- [Microsoft Entra ID - FailedLogonToAzurePortal.yaml](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Microsoft%20Entra%20ID/Analytic%20Rules/FailedLogonToAzurePortal.yaml)
- [CrowdStrike Falcon - CriticalOrHighSeverityDetectionsByUser.yaml](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/CrowdStrike%20Falcon%20Endpoint%20Protection/Analytic%20Rules/CriticalOrHighSeverityDetectionsByUser.yaml)
- [XBOW - XbowCriticalHighFindings.yaml](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/XBOW/Analytic%20Rules/XbowCriticalHighFindings.yaml)

#### Create custom detections

Use GitHub Copilot CLI or a Copilot-enabled IDE to author Defender XDR Custom Detection YAML under `XDR Detections/`, or migrate existing Sentinel analytic rules. Keep Sentinel analytic rules in `Analytic Rules/`; custom detections use a different schema and run in Defender advanced hunting.

For the AI-assisted workflow, manual schema reference, registration, and testing requirements, see [Create and publish custom detections for Microsoft Sentinel solutions](sentinel-custom-detections-create). Keep detections disabled and review dependencies and query behavior before packaging.

#### Create hunting queries

Hunting queries are templates that help customers proactively search for threats in their data. They appear in the **Hunting** blade for analysts to run manually. They share the same YAML structure as analytic rules, but are not automated; scheduled execution fields don't apply and cause a review failure if included. To create a hunting query, see [Create hunting queries for Microsoft Sentinel](sentinel-hunting-rules-creation).

See the following reference examples in the Azure-Sentinel repository for guidance on hunting query design and layout:

- [Okta Single Sign-On - AdminPrivilegeGrant.yaml](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Okta%20Single%20Sign-On/Hunting%20Queries/AdminPrivilegeGrant.yaml)
- [PaloAlto-PAN-OS - Palo Alto - potential beaconing detected.yaml](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/PaloAlto-PAN-OS/Hunting%20Queries/Palo%20Alto%20-%20potential%20beaconing%20detected.yaml)
- [Azure Firewall - Azure Firewall - First Time Source IP to Destination Using Port.yaml](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Azure%20Firewall/Hunting%20Queries/Azure%20Firewall%20-%20First%20Time%20Source%20IP%20to%20Destination%20Using%20Port.yaml)

#### Create playbooks

Playbooks are automated response workflows that help customers respond to threats in their data. Each playbook is an Azure Logic Apps workflow exported as an ARM template. The two required files are `azuredeploy.json` and `readme.md`, placed in `Solutions/<YourSolutionName>/Playbooks/<PlaybookName>/`. To create a playbook, see [Create playbooks for Microsoft Sentinel](sentinel-playbook-creation).

See the following reference examples in the Azure-Sentinel repository for guidance on playbook design and layout:

- [Microsoft Entra ID - Block-AADUser (incident + alert + entity triggers)](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/Microsoft%20Entra%20ID/Playbooks/Block-AADUser)
- [CrowdStrike Falcon - CrowdStrike_Base (Key Vault + base playbook pattern)](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/CrowdStrike%20Falcon%20Endpoint%20Protection/Playbooks/CrowdStrike_Base)
- [Okta Single Sign-On - OktaCustomConnector (custom connector ARM template)](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/Okta%20Single%20Sign-On/Playbooks/OktaCustomConnector)

#### Create parsers

A parser is a Kusto function saved to your Log Analytics workspace that sits in front of raw log data and normalizes it into clean, queryable fields. Instead of writing field extraction logic in every query, customers call the parser alias once and get structured results. Parsers are defined as YAML files and deployed automatically when a customer installs your solution. To create a parser, see [Create parsers for Microsoft Sentinel](sentinel-parsers-creation).

See the following reference examples in the Azure-Sentinel repository for guidance on parser design and layout:

- [Cloudflare CCF - Cloudflare.yaml](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/Cloudflare%20CCF/Parsers/Cloudflare.yaml)
- [CrowdStrike Falcon - CrowdStrikeReplicatorV2.yaml](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/CrowdStrike%20Falcon%20Endpoint%20Protection/Parsers/CrowdStrikeReplicatorV2.yaml)

## Package your solution

Use V3.1 (`createSolutionV3_1.ps1` / `package-v3-1`) to package reviewed Sentinel content, Defender XDR content (`XDR Detections` or `XDR Workbooks`), or both. V3.1 is required when a solution includes Defender XDR content, and recommended when preparing solutions for hybrid support. The legacy V3 packager skips XDR detections, and V4 isn't supported for XDR content—don't use either route for an XDR-containing solution.

Before packaging, install Python 3.11 or 3.12, the migration CLI, PowerShell 7, and the packaging dependencies described in Provision your environment. Register the selected content in `Data/Solution_*.json`, resolve review findings, and verify dependencies, offer identity, attribution (`trackingId`), and the approved release version and notes (see Create the solution packaging files).

### Package with AI assistance (recommended)

Open the Azure-Sentinel checkout in a coding agent that supports the repository's [XDR Solution Manager](https://github.com/Azure/Azure-Sentinel/blob/master/.github/agents/xdr-solution-manager.agent.md), such as GitHub Copilot CLI. Select that agent and specify the solution, release, and workflow profile. For example:

> 
> Package `Solutions/Contoso` at the approved version `3.2.2` with V3.1 in the profile I selected. Verify selected Sentinel and XDR content, dependencies, attribution, and release notes. Run the official checks without legacy repackaging. Present the artifacts, full validation report, and failed or skipped checks for review. Don't deploy, activate content, submit a PR, or publish without my approval.

The workflow uses `sentinel-xdr-migration package-v3-1` to invoke the V3.1 packager and produce a run-bound package report. Preserve the report and workflow state so that official validation can be tied to the exact candidate. AI assistance doesn't replace the deterministic tools or approval gates.

The generated artifacts include:

- `mainTemplate.json`: The Azure Resource Manager (ARM) template for the selected content.
- `createUiDefinition.json`: The content hub installation wizard definition.
- `testParameters.json`: The parameter-definition schema file for automated validation (not an ARM `@parameters` value file).
- A versioned ZIP containing the deployment template and UI definition for Partner Center.

Review the selected content, versions, attribution, and installation options, then follow Test your package.

### Manual V3.1 packaging reference

For Qualification or any validation that must identify the exact package tested, use the workflow command below. Run it from the repository root after content validation and release review. Use the run ID returned at workflow initialization and your approved version:

```powershell
sentinel-xdr-migration package-v3-1 --solution "Solutions/Contoso" --run-id "<run-id>" --version-bump none --target-version "3.2.2"
```

Keep the `packageReport` path returned by this command for local validation.

**Standalone artifact reproduction only:** To reproduce package files outside the workflow, use the underlying PowerShell script. It doesn't emit the workflow's `packaging.v3_1.json` report or establish workflow acceptance. If you need qualification evidence, use `package-v3-1` instead.

```powershell
pwsh Tools/Create-Azure-Sentinel-Solution/V3/createSolutionV3_1.ps1 `
  -SolutionDataFolderPath "Solutions/Contoso/Data" `
  -VersionMode local `
  -VersionBump none `
  -TargetVersion "3.2.2"
```

Replace the solution name and version with the approved values. Don't downgrade an existing solution to match the sample. Don't hand-edit generated package files; fix source content and regenerate them.

## Test your package

Testing follows this sequence: **Package candidate → official checks → approved installation/runtime testing → review evidence**. Use the AI-assisted V3.1 workflow for XDR-containing solutions. A generated package is a candidate, not proof of successful installation or runtime behavior.

Repeat the cycle as you add content. If your solution includes a connector, verify ingestion and schema before testing dependent content. Review passed, failed, and skipped checks. Don't describe offline validation as proof of alert behavior or parity between migrated detections.

Note

**CCF polling connectors only:** Before packaging, you can validate your connector polling configuration without deploying to a live workspace. In the Microsoft Sentinel extension for Visual Studio Code, right-click your connector definition file and select **Test Connector**. See [Step 4: Validate the connector configuration](create-custom-connector-builder-agent#validate-the-connector-configuration) for details.

### Choose Authoring or Qualification

Choose the profile **before** starting the workflow. **Authoring** lets you inventory the content, check dependencies and schemas, and prepare a candidate without a lab. **Qualification** adds tests of the selected content in an approved nonproduction environment. Packaging tells you what you built; `trackingId` identifies the Marketplace attribution; Qualification tells reviewers what actually worked. For example, a valid template can register the wrong content, or a valid query can miss an alert because a column, time window, threshold, or entity mapping differs in the service.

Ask **XDR Solution Manager**:

> 
> Qualify `Solutions/Contoso` in my nonproduction lab. Show me the selected and excluded content, expected results, target, and required reads before you start. Use the same candidate for official checks and installation. Ask immediately before each write. Record what you observe and stop any check that lacks approval or a supported provider. If I choose offline Authoring instead, don't access the lab.

For a new solution workflow, choose **one** initialization command below. Replace the sample release with your approved version. For Qualification, review the configured tenant and workspace shown by `sentinel-xdr-migration doctor --solution "Solutions/Contoso"` and approve the exact target and read operations. Don't use `--confirm-configured-target` if the target is missing or incorrect.

```powershell
sentinel-xdr-migration workflow-init --solution "Solutions/Contoso" --workflow-profile qualification --confirm-configured-target --version-bump none --target-version "3.2.2"
```

```powershell
sentinel-xdr-migration workflow-init --solution "Solutions/Contoso" --workflow-profile authoring --arm-validation-method arm-ttk --version-bump none --target-version "3.2.2"
```

Keep the returned run ID. For Qualification, generate the proposed scope locally before discovery:

```powershell
sentinel-xdr-migration plan-deployment --solution "Solutions/Contoso" --run-id "<run-id>"
```

Use the [repository qualification walkthrough](https://github.com/Azure/Azure-Sentinel/blob/master/Tools/SentinelToXDRMigration/docs/qualification-flow-readme.md) to identify the applicable stages. Check each command's `--help` for required arguments, including current plan hashes and approval references. Choosing Qualification or approving a plan doesn't authorize deployment, ingestion, or activation.

### Run local validations

Ask the agent to run the official checks against the candidate it just packaged, without rebuilding it. For the manual equivalent, install the dependencies in the repository's [local validation guidance](https://github.com/Azure/Azure-Sentinel/tree/master/.script/local-validation). Replace the report placeholder below with the `packageReport` path returned by `package-v3-1` for **this candidate**, then run the wrapper from the repository root. If you ran only the standalone PowerShell script, return to workflow packaging first; don't substitute an older report.

```powershell
pwsh .script/local-validation/build-and-validate.ps1 `
  -SolutionName "Contoso" `
  -ContentRoot "." `
  -SkipPackaging `
  -PackageReportPath "<path-to-current-V3.1-package-report>" `
  -ArmValidationMethod lab-deployment `
  -VersionBump none `
  -ValidationSkip ""
```

`-SkipPackaging` is required after V3.1 packaging because the wrapper otherwise invokes the legacy V3 packager. `-VersionBump none` preserves the approved candidate version, and `-ValidationSkip ""` requests the applicable checks without the default skip list.

Use the exact report produced by `package-v3-1`. The wrapper accepts a full path or a path relative to `Solutions/<SolutionName>/`. The `lab-deployment` method runs the applicable static validators and leaves ARM acceptance dependent on a separately approved deployment. The wrapper doesn't perform that deployment. For offline Authoring, use `-ArmValidationMethod arm-ttk` instead. Neither method establishes runtime behavior.

| Area | Validation scope |
| --- | --- |
| JSON and YAML files | Syntax validity in all solution files |
| Data connector | Schema structure, `id` uniqueness, data type name format, permissions block match against connector type template, and non-empty table and declared column descriptions for authored custom logs (`*_CL`) preserved through packaging |
| Logo | SVG format, file size ≤5 KB, no illegal attributes, GUID-format element IDs |
| Sentinel workbook | `fromTemplateId` and `$schema` fields present, `WorkbooksMetadata.json` schema, unique keys, matching preview image filenames |
| Defender XDR content | Applicable custom detection and Defender Workbook schema, metadata, dependencies, selection, and package checks |
| Playbook | ARM template schema, `PlaybookName` parameter present, metadata block present |
| Solution metadata | Valid `categories.domains`, support object, branding |
| Analytic rules and hunting queries | YAML schema structure, KQL syntax, non-ASCII characters |
| ARM templates | ARM-TTK best practices for the offline method, or separate deployment evidence for the lab method |

Investigate every failure, including **IDs Should Be Derived From ResourceIDs**—don't assume a failure is a false positive or ignore it without a documented, applicable exception. Review the full report and resolve blocking findings before opening your PR. Report passed, failed, and skipped checks separately. Official checks don't replace approved installation tests, complete live schema qualification in the approved target, workbook UI checks, or detection runtime evidence.

### Verify Defender Workbooks

Ask **XDR Solution Manager**: “Test each selected Defender Workbook. Show the planned queries and browser interactions first, then compare actual values with the expected ones. Check first installation, repeated installation, and update separately. Report anything you couldn't observe.”

For manual testing, start with `sentinel-xdr-migration workbook-query-plan --help` and `sentinel-xdr-migration workbook-ui-plan --help`. The query plan needs a selected workbook and a fixed test time. The browser plan also needs the exact portal URL and reviewed interaction steps. Verify each selected Defender Workbook separately from Sentinel workbooks:

- The JSON file is under `XDR Workbooks/` and is selected in the `XDR Workbooks` array of `Data/Solution_*.json`.
- Metadata, stable identity, workload and connector dependencies, and content pass the repository's current Defender Workbook validation contract.
- `xdrMetadata.version` is `>= 3.1.0` and `< 4.0.0`. Keep it distinct from the solution version used for packaged Content Hub registrations.
- The V3.1 package includes the selected workbook and its registration, with `DeployDefenderWorkbook` defaulting to `false`.
- Installation and Content Hub registration are verified in the approved target. Queries, parameters, dependent refresh, filters, drill-down, layout, and conditional visibility work.
- Repeated installation and updates preserve the intended managed identity and don't overwrite separate personalized copies.
- Evidence records the tested candidate and any checks not run. ARM template checks alone don't prove installation or workbook behavior.

For a workbook-only solution, test workbook queries and browser interactions; don't create a detection pair to obtain an alert result. Browser checks need a reviewed configuration for the target portal. If the default ARM installation route can't verify the Defender Workbook provider, record installation as blocked.

#### Test a selected workbook through Microsoft Graph

The opt-in Graph lab test answers a different question: can Graph create or update this workbook and return the expected content? A successful PATCH followed by verified GET readback doesn't prove ARM package installation, Content Hub registration, portal rendering, or full Qualification.

Ask **XDR Solution Manager**: “Plan the Graph lab test for this workbook in my locked nonproduction target. Show the workbook identity and scope hash. Wait for my approval immediately before the write, then verify the readback. Report it separately from package installation.”

For the manual equivalent, use a Qualification run with a locked target, a selected workbook from the candidate, and workbook-specific deployment authentication. If sign-in is needed, obtain separate approval and use `sentinel-xdr-migration setup-workbook-deployment --help` to select the appropriate authentication method.

1. Set the solution, run ID, and solution-relative workbook path. Generate the local plan; it doesn't write to the lab.

    ```powershell
    $solution = "Solutions/Contoso"
    $runId = "<qualification-run-id>"
    $workbook = "XDR Workbooks/<selected-workbook>.json"
    sentinel-xdr-migration plan-workbook-deployment --solution $solution --run-id $runId --workbook $workbook
    ```
2. Verify the target and workbook in the plan. Immediately before deployment, obtain explicit approval to create or replace that workbook. Only then record the decision using the plan's `scopeSha256`, the approver, and the approval reference:

    ```powershell
    sentinel-xdr-migration review-workbook-deployment --solution $solution --run-id $runId --workbook $workbook --expected-scope-sha256 "<scopeSha256>" --actor "<approver>" --reference "<approval-reference>" --decision approved
    ```
3. After the review command succeeds, deploy the same selection and inspect the readback result. If the scope changed, stop and obtain approval for a new plan.

    ```powershell
    sentinel-xdr-migration deploy-workbooks --solution $solution --run-id $runId --workbook $workbook
    ```

### Deploy and enable

Install and test only in an explicitly approved nonproduction target. Verify the target tenant, subscription, resource group, workspace, applicable licenses, and permissions. Obtain approval for the exact deployment scope immediately before the write. Deployment approval doesn't authorize ingestion, activation, or other environment changes.

Review the generated installation parameters for the included content types:

| Parameter | Default | Purpose |
| --- | --- | --- |
| `DeployAnalyticsRule` | `true` | Include Sentinel analytic rule content. |
| `DeployCustomDetection` | `false` | Deploy and register selected Defender XDR Custom Detections. |
| `DeployWorkbook` | `true` | Include Sentinel workbook content. |
| `DeployDefenderWorkbook` | `false` | Deploy and register selected Defender Workbooks. |

`DeployCustomDetection=true` controls installation and Content Hub registration, not activation. It doesn't change `properties.status: disabled`. Installing custom detections doesn't disable or remove existing Sentinel analytic rules.

Important

Confirm installation support for XDR content in the target environment with the Microsoft Sentinel team. Package generation and ARM template checks don't prove provider support or successful registration. Don't proceed with an unsupported or unverified deployment.

If manual portal installation is supported for your content and explicitly approved for this test, deploy `mainTemplate.json` using the Azure portal:

1. In the [Azure portal](https://portal.azure.com), search for **Deploy a custom template** and select it.
2. Select **Build your own template in the editor**, paste the contents of `mainTemplate.json`, and save.
3. Select the approved subscription, resource group, and workspace. Set the installation options to include only the selected content, even when other options default to `true`.
4. Select **Review + create**, then **Create**.

For a workflow-managed deployment, ask the agent to present the exact resource list and installation settings, including any options that default to `true`. For the command-line alternative, follow the approved deployment route in the [canonical workflow](https://github.com/Azure/Azure-Sentinel/blob/master/Tools/SentinelToXDRMigration/agent-workflows/end-to-end-migration.md). Don't use a portal or CLI deployment to bypass a blocked provider or a missing approval.

After deployment, verify installation and registration before testing runtime behavior. Run only the following steps that apply to your content and approvals. Obtain separate approval before connector activation, data ingestion, rule activation, or automated response actions. Keep custom detections disabled unless an approved controlled test requires temporary activation, then disable them again.

1. **Data connector**: Go to **Data Connectors**, find your connector, open the connector page, and enable it. Follow the configuration steps to start sending data to your workspace.
2. **Verify data ingestion**: After enabling the connector, query `<YourTable_CL> | take 10` to confirm records arrive (initial ingestion can take up to 30 minutes). If no data appears, check the connector status page and review any error messages before continuing.
3. **Analytic rules**: Go to **Analytics**, find your rules under **Rule templates**, and enable them. Confirm the rules generate alerts or incidents with your test data.
4. **Hunting queries**: Go to **Hunting**, find your queries, and run them against your ingested data. Confirm results are returned and entity mappings surface correctly.
5. **Playbooks**: Deploy any playbooks, authorize the Logic App connections, and attach to an automation rule or analytics rule. Trigger a test incident to verify end-to-end execution.
6. **Sentinel workbooks**: Go to **Workbooks**, find your workbook template, and save an instance. Confirm all visualizations populate with your ingested data.
7. **Defender Workbooks**: Verify installation and Content Hub registration in the Defender portal. Check queries, parameters, filters, visualizations, and navigation. Verify repeated installation and updates as well as the first installation.
8. **Custom detections**: Verify the installed identities, dependencies, and disabled status. Test the exact queries with positive and negative cases. During an approved activation test, verify alerts and entities. For migrated pairs, compare behavior with the source analytic rule. See [Validate the detection](sentinel-custom-detections-create#validate-the-detection).
9. **Parsers**: Run `<YourParserAlias> | take 10` directly in Log Analytics to confirm field extraction is correct.

Use Sentinel health monitoring to observe connector activity and diagnose ingestion issues. Go to **Settings** &gt; **Health** or query the `SentinelHealth` and `SentinelAudit` tables. See [Auditing and health monitoring in Microsoft Sentinel](../health-audit) for details.

### Prepare qualification evidence for your pull request

Ask **XDR Solution Manager**: “Summarize the checks for this release. For each applicable check, show what you tested, what you expected, what you observed, and where a reviewer can verify it. Identify excluded content, missing evidence, and decisions that need human review. Draft the PR without submitting it.”

For the manual equivalent, evaluate the collected evidence and export the selected run:

```powershell
sentinel-xdr-migration pr-qualify --solution "Solutions/Contoso" --mode full
sentinel-xdr-migration export-evidence --solution "Solutions/Contoso" --run-id "<run-id>"
```

Use `--mode validation` instead of `--mode full` for offline-only results. Use `--is-migration` only for actual source-to-target migrations. These commands evaluate existing evidence; they don't deploy, run queries, or reproduce a test.

In the [Azure-Sentinel PR template](https://github.com/Azure/Azure-Sentinel/blob/master/.github/pull_request_template.md), include:

- The source revision, release version, package identity (such as its digest), and selected and excluded content.
- A link to the reviewed `Evidence/pr-qualification/qualification-summary.md` or `qualification-report.html`, and relevant sanitized evidence from `Evidence/<run-id>/`. Record expected and observed values, such as the number of matching synthetic rows or the installed content identity.
- Passed, failed, skipped, and nonapplicable checks, with reasons. Identify missing permissions, unsupported providers, remaining limitations, and any allowed author exception with its original result and supporting evidence. Neither a skip nor an exception is a pass.

Review every file before sharing it. Omit tenant and workspace identifiers, personal data, tokens, raw responses, and private logs. Keep existing manual checks unless the review team agrees to use current passing evidence for the specific duplicate check the report identifies. This lets reviewers reproduce findings and focus feedback; it doesn't replace CI, human approval, or Marketplace certification.

## Go to market

When you select **Go live**, the solution goes through a final certification check before becoming publicly available. After certification, the solution is listed in the **Microsoft Sentinel content hub** and visible in every customer tenant's Sentinel workspace under **Content hub**. It's also discoverable in the **Azure Marketplace**. The solution is now available to all Microsoft Sentinel customers. For more information, see [Publish SIEM solutions to Microsoft Sentinel](publish-sentinel-solutions).

From this point, any update to the solution, such as content changes, bug fixes, and version bumps requires a new GitHub PR, a new package version, and a new Partner Center submission with the updated zip. For tracking post-publish status and support issues, see [Track your solution after publishing in Partner Center](sentinel-solutions-post-publish-tracking).