---
title: Create custom detections for Microsoft Sentinel solutions | Microsoft Learn
description: Learn how to author, convert, validate, and package custom detections for Microsoft Sentinel solutions as an independent software vendor.
canonicalUrl: https://learn.microsoft.com/en-us/azure/sentinel/isv/sentinel-custom-detections-create
platformId: 0c30218b-a131-3e36-e0c2-d65b9aa07aa5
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
ms.topic: how-to
ms.date: 2026-12-21T00:00:00Z
ai-usage: ai-assisted
document_id: adc019eb-08d0-6620-87fe-e8115a0fac11
document_version_independent_id: cba562f6-0ca1-683b-3d71-7e15ee46a0b9
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/sentinel/isv/sentinel-custom-detections-create.md
site_name: Docs
depot_name: Azure.sentinel-azure
schema: Conceptual
toc_rel: ../toc.json
asset_id: sentinel/isv/sentinel-custom-detections-create
moniker_range_name: ''
source_path: sentinel/isv/sentinel-custom-detections-create.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/sentinel/isv/sentinel-custom-detections-create.md
---

# Create custom detections for Microsoft Sentinel solutions

Custom detections use Kusto Query Language (KQL) queries in Microsoft Defender advanced hunting to identify threats and generate alerts. As an independent software vendor (ISV), you can include custom detection definitions in your Microsoft Sentinel solution alongside connectors, analytics rules, and other content. A solution can contain a Microsoft Sentinel detection (analytics rule), a Defender XDR custom detection, or both. You don't need an existing analytics rule to author a custom detection.

Create custom detection YAML files under `XDR Detections/`, register them in your solution, validate the content, and build a V3.1 solution package. If your solution already contains Microsoft Sentinel analytics rules, you can also mass-migrate existing analytics rules to custom detections by using the repository's migration tools.

For instructions about creating a rule interactively in the Microsoft Defender portal, see [Create custom detection rules](/en-us/defender-xdr/custom-detection-rules).

Important

The YAML in this article is the Azure-Sentinel repository's authoring format. It isn't an XDR detection rule in the Microsoft Defender portal or a Microsoft Graph request body. The packaging tools translate it into deployment content. Package creation alone doesn't establish service availability or successful installation.

## Prerequisites

Before you begin, make sure that you have:

- A working branch in the [Azure-Sentinel repository](https://github.com/Azure/Azure-Sentinel) with your solution under `Solutions/<SolutionName>/`.
- A data connector and documented telemetry schema for your product, or identified Microsoft Defender data sources. The required tables and columns must be available in the customer's advanced hunting environment. When a detection queries an authored custom-log table (`*_CL`), ensure the table and all declared columns have meaningful, non-empty descriptions preserved through packaging and verified in live schema qualification.
- The current [XDR detection schema](https://github.com/Azure/Azure-Sentinel/blob/master/Tools/SentinelToXDRMigration/schema/xdr-detection.schema.json) and authoring tools from the same repository checkout.
- Python `3.11` or `3.12` and the `sentinel-xdr-migration` CLI installed from `Tools/SentinelToXDRMigration` (`pip install -e Tools/SentinelToXDRMigration`) when you run migration or validation CLI commands directly.
- PowerShell 7 and the dependencies listed in the repository's packaging and local validation documentation when you're ready to package.
- An agreed solution release version and release notes that follow the [solution and XDR content version rules](develop-siem-solutions-overview#create-the-solution-packaging-files).

Offline authoring doesn't require a customer tenant or permission to write to Azure. For live testing, use an approved nonproduction environment with the required data, licenses, and permissions. When a detection uses Microsoft Sentinel data, connect the relevant workspace to the Microsoft Defender portal. See [Required permissions for managing custom detections](/en-us/defender-xdr/custom-detection-rules#required-permissions-for-managing-custom-detections).

## Use AI assistance for authoring

Open the Azure-Sentinel checkout in GitHub Copilot CLI or a compatible IDE and select **XDR Solution Manager**. Ask it to draft the YAML, map entities and MITRE ATT&CK details, declare dependencies, validate the schema, and register the file. For example:

> 
> Create a new Defender XDR custom detection YAML in `Solutions/Contoso/XDR Detections` that detects repeated failed sign-ins in `ContosoSignIn_CL`. Map account and IP entities, declare workload and connector dependencies, and register the file in `Solutions/Contoso/Data/Solution_Contoso.json`.

Copilot can also help you mass-migrate existing Microsoft Sentinel analytics rules to custom detections in a solution.

The sections below describe the **manual authoring reference** format and rules. In the recommended flow, GitHub Copilot performs these authoring steps for you; use this reference when you review AI-generated detections or author a file manually as a fallback. Always verify generated content against your telemetry, and run the repository's packaging tools, official validation, and testing in an approved environment.

## Author the custom detection YAML (manual reference)

When you author or review a custom detection YAML file directly, create one YAML file per detection under your solution's `XDR Detections` folder. Use a descriptive filename, such as `RepeatedFailedSignIns.yaml`.

```text
Solutions/
  Contoso/
    Data/
      Solution_Contoso.json
    XDR Detections/
      RepeatedFailedSignIns.yaml
    SolutionMetadata.json
    ReleaseNotes.md
```

Use the repository's [XDR detection schema](https://github.com/Azure/Azure-Sentinel/blob/master/Tools/SentinelToXDRMigration/schema/xdr-detection.schema.json) and structural validator as the authoring contract. Existing files, such as the [Okta Single Sign-On custom detections](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/Okta%20Single%20Sign-On/XDR%20Detections), show the nested format. Examples can contain review findings; copying a file doesn't make those findings resolved.

### Sample custom detection

The following YAML sample defines a custom detection for repeated failed sign-ins for an account and source IP address. Packaging tools add deployment-specific identity metadata when building the solution package. `ContosoSignIn_CL` and `ContosoSignIn` are illustrative table and connector names. Replace them with your actual connector ID and schema, review the threshold, generate your own stable identity, and update the provenance.

The example assumes that `EventType`, `Result`, `AccountUpn`, and `SrcIpAddr` are string columns and `TimeGenerated` is a datetime column. It uses a scheduled query, not Continuous (NRT), because it aggregates events.

```yaml
schemaVersion: 1.0.0
version: 3.1.0
kind: CustomDetection
resourceType: Microsoft.Security/detectionRules
apiVersion: 2026-06-01-preview
contentProvenance:
  requiredWorkloads:
    - workload: sentinel
      dataTypes:
        - ContosoSignIn_CL
  requiredDataConnectors:
    - connectorId: ContosoSignIn
      dataTypes:
        - ContosoSignIn_CL
properties:
  id: xdr-8aca2c1f-2403-4ad5-9fa0-7ba4012f8688
  displayName: Repeated failed sign-ins
  status: disabled
  queryCondition:
    queryText: |-
      ContosoSignIn_CL
      | where EventType == "SignIn" and Result == "Failure"
      | summarize FailedAttempts = count(), TimeGenerated = max(TimeGenerated) by AccountUpn, SrcIpAddr
      | where FailedAttempts >= 10
      | project TimeGenerated, AccountUpn, SrcIpAddr, FailedAttempts
  schedule:
    frequency: PT1H
    queryPeriod: PT1H
  detectionAction:
    alertTemplate:
      title: Repeated failed sign-ins
      description: Identifies repeated failed sign-ins for an account from one IP address. Review the account activity and investigate possible password guessing.
      severity: medium
      entityMappings:
        accounts:
          - id: account1
            upnColumn: AccountUpn
        ips:
          - id: ip1
            addressColumn: SrcIpAddr
      tactics:
        - tactic: CredentialAccess
          techniques:
            - technique: T1110
              subTechniques:
                - T1110.001
      customDetails:
        FailedAttempts: FailedAttempts
```

Directly authored (native) detections include `requiredWorkloads` and `requiredDataConnectors` in `contentProvenance` and omit both `source` and `conversion`. During qualification, tools hash target queries from `queryText` in memory rather than writing target-query hashes into authored YAML. Migrated files must include both `contentProvenance.source`, including `querySha256` for the source query, and `contentProvenance.conversion`. See Mass-migrate existing Microsoft Sentinel analytics rules to custom detections.

### Required fields and versions

| Field | Guidance |
| --- | --- |
| `schemaVersion` | Use `1.0.0` for the current authoring schema. |
| `version` | The independent XDR content release version. Follow the [solution and XDR content version rules](develop-siem-solutions-overview#create-the-solution-packaging-files). |
| `kind` | Use `CustomDetection`. |
| `resourceType` | Use `Microsoft.Security/detectionRules`. |
| `apiVersion` | Use `2026-06-01-preview` for the current custom detection resource contract. |
| `contentProvenance` | Supply `requiredWorkloads` and `requiredDataConnectors`. Migrated files must also include `source` (including `querySha256`) and `conversion`. Native files omit both. |
| `properties.id` | Use a stable, unique `xdr-<guid>` identifier for every custom detection, whether migrated or directly authored (native). This is the `xdr-<uuid>` convention and must match `^xdr-[0-9a-fA-F]{8}(?:-[0-9a-fA-F]{4}){3}-[0-9a-fA-F]{12}$`. The prefix doesn't indicate Sentinel lineage. |
| `properties.displayName` | Give the detection a concise, sentence-case name. The converter limits generated names to 120 characters. |
| `properties.status` | Use `disabled`. Publishing a template must not activate detections. |
| `properties.queryCondition.queryText` | Supply the KQL query that produces the detection results. |
| `properties.schedule` | Specify the execution frequency and, where supported, the lookback. |
| `properties.detectionAction.alertTemplate` | Define the alert title, description, severity, entity mappings, and applicable MITRE ATT&CK classification. |

Keep the schema version, XDR content version, source analytics rule version, and solution package version distinct. For migrated content, don't change `contentProvenance.source.version` to increment the XDR release.

### Query and data sources

Use tables and column names that are available in advanced hunting, not only in a Log Analytics query editor. Microsoft Defender native tables and Microsoft Sentinel tables can be available through the unified hunting experience, but availability depends on the connected workspace, connectors, permissions, and required workloads.

- Use explicit table references. Redesign cross-workspace `workspace()` queries rather than assuming that advanced hunting executes them unchanged.
- Preserve the detection's security meaning. Don't substitute a similarly named table or identifier without checking its schema and semantics.
- Keep thresholds in KQL. Sentinel fields such as `triggerOperator`, `triggerThreshold`, and `eventGroupingSettings` aren't interchangeable with the custom detection property model.
- Project the columns required by your entity mappings and custom details. Check the final output after `summarize`, `project`, joins, and other transformations.
- Use synthetic positive and negative test cases. A query that runs and returns zero rows hasn't demonstrated that the detection identifies the intended behavior.

For advanced hunting query guidance, see [Advanced hunting overview](/en-us/defender-xdr/advanced-hunting-overview).

#### TimeGenerated and Timestamp

Advanced hunting provides a virtual mapping between `TimeGenerated` and `Timestamp`. A reference to `TimeGenerated` isn't, by itself, a reason to reject a detection or replace every occurrence with `Timestamp`.

Retain the time semantics of the query and verify the actual output, especially in queries that combine Sentinel and Defender tables or use aliases. The toolkit has table-aware rewriting and compatibility logic; review generated changes instead of applying an independent global rename.

Project an event-time column when you want alerts to reflect event times. If neither `Timestamp` nor `TimeGenerated` is returned, the service uses the detection lookback for the alert's first and last event times. Their absence isn't a blanket structural-validation failure.

For Defender data, also preserve the event identifiers recommended for the source table. For example, `DeviceId` and `ReportId` support device scope and investigation context for Defender for Endpoint events. Don't manufacture these identifiers for custom Sentinel tables. See [Required columns in the query results](/en-us/defender-xdr/custom-detection-rules#required-columns-in-the-query-results).

#### ASIM parsers and custom functions

Standard built-in Advanced Security Information Model (ASIM) parsers with `_ASim_*` and `_Im_*` names, such as `_ASim_NetworkSession` and `_Im_WebSession`, are supported in advanced hunting. The converter recognizes standard built-in ASIM parser families; an underscore-prefixed name doesn't automatically make a parser unsupported.

Verify the exact parser, arguments, underlying data, and output columns for the target environment. A custom function that merely uses a similar name isn't necessarily a built-in parser.

Distinguish built-in parsers from Sentinel workspace functions. Functions imported from a Log Analytics workspace can be used in advanced hunting queries and workbooks, but not in custom detection rules. For these functions, use a supported advanced hunting function or a reviewed inline equivalent. Functions created and saved in advanced hunting have a different support contract. See [Use custom functions in advanced hunting](/en-us/defender-xdr/advanced-hunting-custom-functions).

### Schedule and lookback

Use ISO 8601 durations in `properties.schedule`, rather than the Sentinel shorthand `1h` or `1d`.

| `schedule.frequency` | Meaning |
| --- | --- |
| `PT0S` | Continuous (NRT). This value doesn't mean disabled or a zero-length lookback. |
| `PT1H` | Run every hour. |
| `PT3H` | Run every three hours. |
| `PT12H` | Run every 12 hours. |
| `P1D` | Run every 24 hours. |

Frequency and lookback aren't the same setting. For example, the native hourly Defender schedule uses a four-hour lookback. Microsoft Sentinel-only detections support custom frequency and lookback settings; the sample uses `queryPeriod: PT1H` because it targets a Sentinel-only table. Don't assume that this custom lookback is available for a Defender-native or mixed-data query.

Avoid adding an event-time filter merely to repeat the service lookback. Add one only when the detection needs a narrower event-time window, and evaluate late-arriving events and repeated alerts. When converting a rule, compare the original `queryFrequency` and `queryPeriod` with the effective target window, particularly for aggregations.

Continuous (NRT) queries must use an eligible table and supported streaming operators. The toolkit checks for a single supported table and rejects constructs such as joins, unions, `externaldata`, comments, and aggregation in its NRT eligibility assessment. A source NRT rule can require a scheduled fallback or review. Don't force `PT0S` to suppress the finding. See [Continuous (NRT) frequency](/en-us/defender-xdr/custom-detection-rules#continuous-nrt-frequency) and [Lookback](/en-us/defender-xdr/custom-detection-rules#lookback).

### Alert details and entity mappings

Write a clear alert title and a description that explains the detected behavior, its potential impact, and the recommended investigation. Use lowercase severity values: `informational`, `low`, `medium`, or `high`.

Custom detection entity mappings use collections under `alertTemplate.entityMappings`. They don't use the Sentinel analytics rule `entityType` and `fieldMappings` structure.

| Collection | Example binding |
| --- | --- |
| `accounts` | `upnColumn: AccountUpn`, `aadUserIdColumn: AccountObjectId`, or `sidColumn: AccountSid`. |
| `hosts` | `deviceIdColumn: DeviceId` or `nameColumn: DeviceName`. |
| `ips` | `addressColumn: SrcIpAddr`. |
| `mailboxes` | `primaryAddressColumn: RecipientEmailAddress`. |

Include at least one supported host, account, mailbox, or IP mapping. Each binding names a column in the query's final output, not a literal account or address. Prefer strong identifiers. A bare account name without a domain isn't equivalent to a UPN.

Additional mappings depend on the target entity contract. Don't map a process ID or command line to a process hash field, and don't generate a synthetic hash to satisfy validation. If information can't be represented as an entity, retain appropriate investigation context in `customDetails` and disclose the limitation.

`customDetails` maps alert detail names to output column names. It supports at most 20 pairs, with a combined runtime limit of 4 KB per alert. Structural validation can't prove that all runtime values fit this limit.

### MITRE ATT&CK classification

Use the nested `alertTemplate.tactics` format shown in the sample:

- Specify a tactic, such as `CredentialAccess`, and techniques that belong to that tactic.
- Use a parent technique such as `T1110` under `technique`.
- Put subtechniques such as `T1110.001` in the parent's `subTechniques` array.
- Verify the actual technique and subtechnique against [MITRE ATT&CK](https://attack.mitre.org/); syntactically valid identifiers aren't sufficient.

The converter, V3.1 Azure Resource Manager packager, and direct Graph deployment path preserve all authored tactics and their compatible techniques in the generated payloads.

Important

Review tactic and technique mappings against MITRE ATT&CK before packaging. Passing structural validation isn't proof that all classifications or alert behavior are supported identically at runtime.

### Content provenance and dependencies

Determine Sentinel lineage strictly from `contentProvenance.source` and `contentProvenance.conversion`, not from the `xdr-` ID prefix. Migrated detections must include both blocks; directly authored (native) detections omit both. All custom detections use `xdr-<guid>` IDs, regardless of lineage.

Declare runtime dependencies in these two arrays:

- `contentProvenance.requiredWorkloads`: workload and underlying data types.
- `contentProvenance.requiredDataConnectors`: connector ID and underlying data types.

The toolkit's workload vocabulary is `mde`, `mdo`, `mdi`, `mda`, `mdc`, `entraid`, `purview`, `appgovernance`, `sentinel`, and `mtp`. These are repository authoring values, not a public Microsoft service enumeration.

Use an empty connector array only when no connector dependency applies. For parser-based queries, identify the underlying telemetry; a function name or a query result schema isn't proof of its input tables. Resolve `dependencyReviewRequired` findings with evidence rather than simply changing the flag.

For converted rules, a top-level `requiredDataConnectors` array preserves the original Sentinel metadata separately. Don't confuse it with the resolved dependency arrays under `contentProvenance`.

The package tools add resolved package and content identity/version records to deployment copies. Don't insert deployment-only identities, credentials, tenant IDs, or private review evidence into authored YAML.

## Register the detection in the solution

Register your reviewed custom detection files in `Data/Solution_*.json` so that the packager and validators include them in the solution.

### Register with AI assistance (recommended)

Ask GitHub Copilot to register your reviewed `XDR Detections/` files in the solution data file while preserving all existing content arrays:

> 
> Register the reviewed custom detection YAML files under `Solutions/Contoso/XDR Detections` in the `XDR Detections` array of `Solutions/Contoso/Data/Solution_Contoso.json`. Preserve all existing properties and content arrays, including `Analytic Rules`.

### Manual registration reference

Add the file path to the `XDR Detections` array in `Data/Solution_*.json`. Paths are relative to the solution folder.

```json
{
  "XDR Detections": [
    "XDR Detections/RepeatedFailedSignIns.yaml"
  ]
}
```

This fragment is part of the existing solution data file, not a replacement for it. Preserve its other properties and existing content lists. Keep analytics rules registered under `Analytic Rules`; don't put custom detection files in that array.

The registration list defines the selected custom detection content. Keep it consistent with the reviewed files and package counts. File presence alone isn't evidence that a detection is included in a package.

## Validate the detection

Validate the YAML against the current repository schema. Check identities, disabled status, dependency declarations, and supported mappings. Structural validation isn't live KQL execution or proof of service acceptance.

### Validate with AI assistance (recommended)

You can ask GitHub Copilot to run structural validation, generate synthetic mock data, and guide approved nonproduction testing for your solution:

> 
> Check the schema, identities, dependencies, and entity mappings in `Solutions/Contoso`. For Qualification, show the target and proposed reads for approval. Prepare positive and negative synthetic cases for review. Ask immediately before deployment, ingestion, or activation. For native detections, compare results with the expected alerts and entities. For migrated pairs, compare both rules using the same inputs. Report failures and tests not run.

### Manual validation checklist

For a migrated pair, prepare a local inventory of the exact source and target queries after conversion. This command doesn't execute or approve them:

```powershell
sentinel-xdr-migration plan-runtime-query-consent --solution "Solutions/Contoso" --run-id "<run-id>"
```

Complete the applicable checks:

1. Account for all selected content and resolve blocking review findings.
2. Provide reviewed, schema-valid synthetic data. For a migrated pair, ingest one shared fixture once through the real source path, then verify both exact queries against its marked rows. Don't create separate data sets for the two rules.
3. Validate positive cases, negative cases, entity output, thresholds, and time boundaries.
4. Record which queries and tests ran, their results, and any checks that weren't run.
5. After packaging, run the official validation suite and review the repository's pull request checklist.

For live testing, use an approved nonproduction environment. Validate the exact queries, ingest only reviewed synthetic data, and test the resulting alerts. For directly authored content, verify its expected alert behavior and entity output; for migrated pairs, also compare behavior and entities between the source analytics rule and the custom detection.

Obtain approval before deployments, data ingestion, or activation. Keep deployed detections disabled unless a controlled test requires temporary activation, then restore and verify their disabled state. For the matching CLI and evidence steps, see [Choose Authoring or Qualification](develop-siem-solutions-overview#choose-authoring-or-qualification) and [Prepare qualification evidence for your pull request](develop-siem-solutions-overview#prepare-qualification-evidence-for-your-pull-request).

## Package and publish the solution

Solutions that contain custom detections must be packaged with the V3.1 packager (`createSolutionV3_1.ps1`). The legacy V3 packager skips XDR detections, and V4 isn't the supported route for this content.

### Package and validate with AI assistance (recommended)

Ask GitHub Copilot to coordinate deterministic packaging and validation:

> 
> Package `Solutions/Contoso` using V3.1 at the approved release version. Verify prerequisites and the selected detection count, run official validation without legacy repackaging, and present the full report and draft PR for approval. Don't submit, deploy, activate content, or publish.

### Manual V3.1 packaging and validation

Follow [Package your solution](develop-siem-solutions-overview#package-your-solution) for prerequisites, attribution, and the canonical V3.1 commands. Use the [version table](develop-siem-solutions-overview#create-the-solution-packaging-files) to distinguish solution and XDR content releases, and [Run local validations](develop-siem-solutions-overview#run-local-validations) for the official validation command and package-report binding.

Verify the selected detection count, identities, disabled status, and installation options in the generated artifacts. `DeployCustomDetection` controls installation and Content Hub registration, not activation. See [Deploy and enable](develop-siem-solutions-overview#deploy-and-enable) for controlled testing. Don't hand-edit generated package files.

Review the complete validation report and resolve blocking findings before publishing. Report failed and skipped checks as well as successful checks. Official validation doesn't replace installation testing or establish that a detection generates the expected alerts.

When ready, submit a pull request using the repository template and include:

- The custom detection YAML and updated solution data registration.
- The approved release notes and generated package artifacts.
- Applicable validation reports and an explicit statement of any checks not run.
- Known conversion, scheduling, classification, or runtime limitations.

Keep operational logs, raw provider responses, credentials, and tenant-specific evidence out of the PR. Review any public evidence export before sharing it. Follow [Publish SIEM solutions to Microsoft Sentinel](publish-sentinel-solutions) for the solution publication process.

## Mass-migrate existing Microsoft Sentinel analytics rules to custom detections

If your solution already contains Microsoft Sentinel analytics rules under `Analytic Rules/`, you can batch-convert them into custom detection YAML files under `XDR Detections/` while preserving source provenance. Conversion accelerates authoring, but it doesn't prove that the source and target rules are behaviorally equivalent.

### AI-assisted migration (recommended)

Use GitHub Copilot as your primary workflow to orchestrate conversion, review-packet triage, dependency resolution, and solution registration throughout your solution:

> 
> Migrate the analytics rules in `Solutions/Contoso` to custom detection YAML. Preserve the source rules, summarize review-packet findings (queries, schedules, entities, and dependencies), help resolve review blockers, and register the reviewed detections in `Solutions/Contoso/Data/Solution_Contoso.json`. Report any checks that weren't run.

### Manual CLI fallback

If you aren't using Copilot, run the migration CLI commands directly from the repository root:

```powershell
sentinel-xdr-migration inspect --solution "Solutions/Contoso"
sentinel-xdr-migration convert --solution "Solutions/Contoso"
sentinel-xdr-migration review-packet --solution "Solutions/Contoso"
sentinel-xdr-migration validate --solution "Solutions/Contoso"
```

- `inspect` inventories the recursive `Analytic Rules/` folder and existing `XDR Detections/` files.
- `convert` generates custom detection YAML drafts under `XDR Detections/` and records per-rule diagnostics in the run manifest.
- `review-packet` builds a consolidated, hash-bound summary of outstanding detection and dependency review items.
- `validate` checks the authored and converted YAML files against the repository schema and conversion rules.

Common CLI options include:

- `convert --config <path>`: Apply a reviewed conversion configuration, such as table, column, or dependency overrides. `validate` checks the resulting files and doesn't accept `--config`.
- `convert --overwrite`: Replace differing generated content. In a solution-wide run that includes workbooks, this option can also regenerate workbook drafts. Don't use it for the whole solution when only one detection needs repair.
- `--run-id <id>`: Bind `inspect`, `convert`, `review-packet`, and `validate` to a specific resumable run state directory.

For a single-rule repair, ask **XDR Solution Manager**: “Refresh only the detection for this source template GUID using my reviewed configuration. Confirm the selected output before replacing it. Leave other detections and workbook drafts unchanged.”

For the manual equivalent, use the full GUID from the source analytics rule's `id`, not a deployed instance ID. Replace the run ID and configuration path with your reviewed values. Use `--overwrite` only after approving replacement of that one draft:

```powershell
sentinel-xdr-migration convert --solution "Solutions/Contoso" --run-id "<run-id>" --rule-id "<source-template-guid>" --config "<reviewed-config.json>" --overwrite
```

### Provenance and identity rules

When converting existing analytics rules, the toolkit enforces strict provenance and identity rules:

- **Source preservation**: The converter writes detections under `XDR Detections/` (preserving nested subfolder paths) and leaves all files under `Analytic Rules/` untouched.
- **Canonical identity**: Generated `properties.id` values use `xdr-<full-source-template-GUID>`, and `contentProvenance.source.id` retains the originating Sentinel template GUID without the `xdr-` prefix. Don't substitute a deployed rule instance ID, a name slug, or a shortened GUID.
- **Independent versioning**: Keep `contentProvenance.source.version` set to the original analytics rule version while managing the top-level XDR `version` independently.
- **Required provenance**: Migrated files must include both `contentProvenance.source` (including the source query's `querySha256`) and `contentProvenance.conversion`. Omit these blocks only for native detections.
- **Source connector metadata**: A top-level `requiredDataConnectors` array preserves the original Sentinel connector metadata separately from the resolved `contentProvenance.requiredWorkloads` and `contentProvenance.requiredDataConnectors` arrays.

### Review and triage converted rules

Review the generated YAML files, `review-packet` output, and each detection's `contentProvenance` block before packaging:

- **Query mappings**: Verify table and column renames, cross-surface `SecurityAlert` or `SecurityIncident` rewrites, and function dependencies.
- **Schedule and lookback differences**: Check Continuous (`PT0S`) eligibility and NRT-to-scheduled fallback (for example, behavioral aggregations falling back to `PT1H`), as well as fixed native Defender lookback windows versus original Sentinel `queryPeriod` values.
- **Entity mappings**: Verify mapped target collections and check `alertTemplate.customDetails` for supplemental columns retained when a source entity field has no direct target equivalent.
- **Review flags and blockers**: Resolve `status: needsReview`, `reviewRequired: true`, `reviewReasons`, `dependencyReviewRequired: true`, conversion errors, missing source-to-target pairs, or duplicate identities.
- **Solution registration**: Generating YAML files doesn't automatically select them for packaging. Add the reviewed detection paths to the `XDR Detections` array in `Data/Solution_*.json` while keeping the source rules registered under `Analytic Rules`.

After resolving findings, rerun `convert` (when source or config changes apply) and `validate`, then follow Validate the detection and Package and publish the solution.

## Troubleshoot common issues

When validation, conversion, or packaging fails, resolve the underlying content issue with evidence. Don't bypass failures by modifying repository tooling, schemas, or validators, and don't clear `reviewRequired` or `dependencyReviewRequired` flags without fixing the root cause.

### Troubleshoot with AI assistance (recommended)

Ask GitHub Copilot to diagnose validation, conversion, or packaging errors using the run artifacts and validation output:

> 
> Diagnose the custom detection validation and packaging findings in `Solutions/Contoso`. Inspect the validation report, `review-packet` output, and YAML definitions, explain the root cause of each blocker with evidence, and propose content fixes without modifying repository tooling or clearing review flags prematurely.

### Manual troubleshooting reference

| Issue | Action |
| --- | --- |
| YAML parses, but validation fails | Check the XDR schema and nested `properties` structure. An analytics rule YAML file isn't a custom detection definition. |
| A mapped column is missing | Inspect the final query output. Restore a real identifier or correct the binding; don't fabricate values. |
| A parser works in hunting but not in a detection | Determine whether it's built-in, saved in advanced hunting, or imported from a Sentinel workspace. Apply the correct function contract. |
| NRT validation fails | Check the table and streaming operators. Review a supported scheduled alternative rather than forcing `PT0S`. |
| Converted results differ from the source | Compare time windows, aggregation, thresholds, entities, and classification. A successful conversion isn't parity evidence. |
| The package omits a detection | Check the `XDR Detections` registration array, selected content, generated package, and use of V3.1. |
| PR checks report missing evidence | Complete the applicable check or document a permitted exception. Don't relabel a skipped check as passed. |
| A tool or schema failure blocks progress | Record the error and contact the repository maintainers. Don't patch or bypass repository scripts or schemas. |