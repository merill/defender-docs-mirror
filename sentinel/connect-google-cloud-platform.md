---
title: Ingest Google Cloud Platform log data into Microsoft Sentinel | Microsoft Learn
description: Ingest Google Cloud Platform (GCP) audit logs, Security Command Center findings, and Google Kubernetes Engine logs into Microsoft Sentinel using GCP Pub/Sub connectors for multicloud security monitoring.
canonicalUrl: https://learn.microsoft.com/en-us/azure/sentinel/connect-google-cloud-platform
platformId: 737813a3-d844-f048-bcf6-43f375cc4d75
locale: en-us
uhfHeaderId: azure
page_type: conceptual
author: noa-cafri-microsoft
ms.author: noacafri
breadcrumb_path: breadcrumb/toc.json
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
ms.reviewer: noak
ms.topic: how-to
ms.date: 2026-07-02T00:00:00Z
ms.custom: sfi-image-nochange, msecd-doc-authoring-1016
ai-usage: ai-assisted
document_id: 18edf93b-e06d-1c7d-6f40-368aa8c40a5d
document_version_independent_id: b3d3b7eb-d4d1-b1a7-e91b-afa1d4ecd0fd
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/sentinel/connect-google-cloud-platform.md
site_name: Docs
depot_name: Azure.sentinel-azure
schema: Conceptual
toc_rel: toc.json
asset_id: sentinel/connect-google-cloud-platform
moniker_range_name: ''
source_path: sentinel/connect-google-cloud-platform.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/sentinel/connect-google-cloud-platform.md
---

# Ingest Google Cloud Platform log data into Microsoft Sentinel

Organizations are increasingly moving to multicloud architectures, whether by design or due to ongoing requirements. A growing number of these organizations use applications and store data on multiple public clouds, including the Google Cloud Platform (GCP).

This article describes how to ingest GCP data into Microsoft Sentinel to get full security coverage and analyze and detect attacks in your multicloud environment. Before you begin, review the GCP connector prerequisites, including required access permissions for both Azure and GCP.

With the **GCP Pub/Sub** connectors, based on our [Codeless Connector Framework (CCF)](isv/create-codeless-connector?tabs=deploy-via-arm-template,connect-via-the-azure-portal), you can ingest logs from your GCP environment using the GCP [Pub/Sub capability](https://cloud.google.com/pubsub/docs/overview):

- The **Google Cloud Platform (GCP) Pub/Sub Audit Logs connector** collects audit trails of access to GCP resources. Analysts can monitor these logs to track resource access attempts and detect potential threats across the GCP environment.
- The **Google Cloud Platform (GCP) Security Command Center connector** collects findings from Google Security Command Center, a robust security and risk management platform for Google Cloud. Analysts can view these findings to gain insights into the organization's security posture, including asset inventory and discovery, detections of vulnerabilities and threats, and risk mitigation and remediation.
- The **Google Kubernetes Engine connector** collects Google Kubernetes Engine (GKE) Logs. Analysts can monitor these logs to track cluster activity, workload behavior, and security events, allowing analysts to monitor Kubernetes workloads, analyze performance, and detect potential threats across GKE clusters.

Important

Use a dedicated log routing sink, Pub/Sub topic, and Pub/Sub subscription for each connector. We recommend the Terraform scripts linked from each data connector page and in the [Azure-Sentinel repository](https://github.com/Azure/Azure-Sentinel/tree/master/DataConnectors/GCP/Terraform/sentinel_resources_creation). Before applying a script, compare the `name` value in their block with your existing GCP sinks/topics/subscriptions and Sentinel connector settings. If another data connector uses the same resource, choose an unused name for the new one.

## Prerequisites

Before you begin, verify that you have the following:

- The Microsoft Sentinel solution is enabled.
- A defined Microsoft Sentinel workspace exists.
- A GCP environment exists and contains resources producing one of the following log type you want to ingest:
    - GCP audit logs
    - Google Security Command Center findings
- Your Azure user has the Microsoft Sentinel Contributor role.
- Your GCP user has access to create and edit resources in the GCP project.
- The GCP Identity and Access Management (IAM) API and the GCP Cloud Resource Manager API are both enabled.

## Set up GCP environment

There are two things you need to set up in your GCP environment:

1. Set up Microsoft Sentinel authentication in GCP by creating the following resources in the GCP IAM service:

    - Workload identity pool
    - Workload identity provider
    - Service account
    - Role
2. Set up log collection in GCP and ingestion into Microsoft Sentinel by creating the following resources in the GCP Pub/Sub service:

    - Topic
    - Subscription for the topic

You can set up the environment in one of two ways:

- [Create GCP resources via the Terraform API](?tabs=terraform): Terraform provides APIs for resource creation and for Identity and Access Management (see GCP connector prerequisites). Microsoft Sentinel provides Terraform scripts that issue the necessary commands to the APIs.
- [Set up GCP environment manually](?tabs=manual), creating the resources yourself in the GCP console.

    Note

    There is no Terraform script available for creating GCP Pub/Sub resources for log collection from **Security Command Center**. You must create these resources manually. You can still use the Terraform script to create the GCP IAM resources for authentication.

    Important

    If you're creating resources manually, you must create *all* the authentication (IAM) resources in the **same GCP project**, otherwise it won't work. (Pub/Sub resources can be in a different project.)

### Set up GCP authentication

Required for all GCP connectors.

# [Terraform API Setup](#tab/terraform)
Use the following steps to set up GCP authentication resources by using Terraform scripts.

1. Open [GCP Cloud Shell](https://cloud.google.com/shell/).
2. Select the **project** you want to work with, by typing the following command in the editor:

    ```bash
    gcloud config set project {projectId}  
    ```
3. Copy the Terraform authentication script provided by Microsoft Sentinel from the Sentinel GitHub repository into your GCP Cloud Shell environment.

    1. Open the Terraform [GCPInitialAuthenticationSetup script](https://github.com/Azure/Azure-Sentinel/blob/master/DataConnectors/GCP/Terraform/sentinel_resources_creation/GCPInitialAuthenticationSetup/GCPInitialAuthenticationSetup.tf) file and copy its contents.

        Note

        For ingesting GCP data into an **Azure Government cloud**, use the [GCPInitialAuthenticationSetupGov Terraform script](https://github.com/Azure/Azure-Sentinel/blob/master/DataConnectors/GCP/Terraform/sentinel_resources_creation_gov/GCPInitialAuthenticationSetupGov/GCPInitialAuthenticationSetupGov.tf) instead.
    2. Create a directory in your Cloud Shell environment, enter it, and create a new blank file.

        ```bash
        mkdir {directory-name} && cd {directory-name} && touch initauth.tf
        ```
    3. Open *initauth.tf* in the Cloud Shell editor and paste the contents of the script file into it.
4. Initialize Terraform in the directory you created by typing the following command in the terminal:

    ```bash
    terraform init 
    ```
5. When you receive the confirmation message that Terraform was initialized, run the script by typing the following command in the terminal:

    ```bash
    terraform apply 
    ```
6. When the script prompts for your Microsoft tenant ID, copy and paste it into the terminal.

    Note

    You can find and copy your tenant ID on the **GCP Pub/Sub Audit Logs** connector page in the Microsoft Sentinel portal, or in the **Portal settings** screen (accessible anywhere in the Azure portal by selecting the gear icon along the top of the screen), in the **Directory ID** column. [![Screenshot of portal settings screen.](media/connect-google-cloud-platform/find-tenant-id.png)](media/connect-google-cloud-platform/find-tenant-id.png#lightbox)
7. When asked if a workload Identity Pool has already been created for Azure, answer *yes* or *no* accordingly.
8. When asked if you want to create the resources listed, type *yes*.

When the output from the script is displayed, save the resources parameters for later use.

# [Manual setup](#tab/manual)
Create and configure the following items in the Google Cloud Platform [Identity and Access Management (IAM)](https://cloud.google.com/iam/docs/overview) service.

#### Create a custom role

Create a custom IAM role for Microsoft Sentinel with the permissions needed to access GCP Pub/Sub resources.

1. Follow the instructions in the Google Cloud documentation to [**create a role**](https://cloud.google.com/iam/docs/creating-custom-roles#creating). Per those instructions, create a custom role from scratch.
2. Name the role so it's recognizable as a Sentinel custom role.
3. Fill in the relevant details and add permissions as needed:

    - **pubsub.subscriptions.consume**
    - **pubsub.subscriptions.get**

    You can filter the list of available permissions by roles. Select the **Pub/Sub Subscriber** and **Pub/Sub Viewer** roles to filter the list.

For more information about creating roles in Google Cloud Platform, see [Create and manage custom roles](https://cloud.google.com/iam/docs/creating-custom-roles) in the Google Cloud documentation.

#### Create a service account

Create a service account that Microsoft Sentinel uses to access the configured GCP Pub/Sub resources.

1. Follow the instructions in the Google Cloud documentation to [**create a service account**](https://cloud.google.com/iam/docs/service-accounts-create#creating).
2. Name the service account so it's recognizable as a Sentinel service account.
3. Assign the custom role you created in Create a custom role to the service account.

For more information about service accounts in Google Cloud Platform, see [Service accounts overview](https://cloud.google.com/iam/docs/service-account-overview) in the Google Cloud documentation.

#### Create the workload identity pool and provider

Create a workload identity pool and provider so that Microsoft Sentinel can authenticate to GCP without using long-lived keys.

1. Follow the instructions in the Google Cloud documentation to [**create the workload identity pool and provider**](https://cloud.google.com/iam/docs/workload-identity-federation-with-other-clouds#create_the_workload_identity_pool_and_provider).
2. For the **Name** and **Pool ID**, enter your Azure **Tenant ID**, with the dashes removed.

    Note

    You can find and copy your tenant ID on the **Portal settings** screen, in the **Directory ID** column. The portal settings screen is accessible anywhere in the Azure portal by selecting the gear icon along the top of the screen. [![Screenshot of portal settings screen.](media/connect-google-cloud-platform/find-tenant-id.png)](media/connect-google-cloud-platform/find-tenant-id.png#lightbox)
3. Add an identity provider to the pool. Choose **Open ID Connect (OIDC)** as the provider type.
4. Name the identity provider so it's recognizable for its purpose.
5. Enter the following values in the provider settings (these aren't samples—use these actual values):

    - **Issuer (URL)**: `https://sts.windows.net/33e01921-4d64-4f8c-a055-5bdaffd5e33d`
    - **Audience**: the application ID URI: `api://2041288c-b303-4ca0-9076-9612db3beeb2`
    - **Attribute mapping**: `google.subject=assertion.sub`

    Note

    To set up the connector to send logs from GCP to the **Azure Government cloud**, use the following alternate values for the provider settings instead of those above:

    - **Issuer (URL)**: `https://sts.windows.net/cab8a31a-1906-4287-a0d8-4eef66b95f6e`
    - **Audience**: `api://e9885b54-fac0-4cd6-959f-a72066026929`

For more information about workload identity federation in Google Cloud Platform, see [Workload identity federation](https://cloud.google.com/iam/docs/workload-identity-federation) in the Google Cloud documentation.

#### Grant the identity pool access to the service account

Grant the workload identity pool principal permission to impersonate the service account so that Microsoft Sentinel can authenticate to GCP.

1. Locate and select the service account you created earlier.
2. Locate the **permissions** configuration of the service account.
3. **Grant access** to the principal that represents the workload identity pool and provider that you created in the previous step.

    - Use the following format for the principal name:

        ```http
        principalSet://iam.googleapis.com/projects/{PROJECT_NUMBER}/locations/global/workloadIdentityPools/{WORKLOAD_IDENTITY_POOL_ID}/*
        ```
    - Assign the **Workload Identity User** role and save the configuration.

For more information about granting access in Google Cloud Platform, see [Manage access to projects, folders, and organizations](https://cloud.google.com/iam/docs/granting-changing-revoking-access) in the Google Cloud documentation.

---

### Set up GCP audit logs

The instructions in this section are for using the Microsoft Sentinel **GCP Pub/Sub Audit Logs** connector.

See GCP Security Command Center setup for using the Microsoft Sentinel **GCP Pub/Sub Security Command Center** connector.

See GKE Logs setup for using the Microsoft Sentinel **Google Kubernetes Engine** connector.

# [Terraform API Setup](#tab/terraform)
Use the following steps to create the GCP Pub/Sub resources required for audit log collection by using Terraform.

1. Copy the Terraform audit log setup script provided by Microsoft Sentinel from the Sentinel GitHub repository into a different folder in your GCP Cloud Shell environment.

    1. Open the Terraform [GCPAuditLogsSetup script](https://github.com/Azure/Azure-Sentinel/blob/master/DataConnectors/GCP/Terraform/sentinel_resources_creation/GCPAuditLogsSetup/GCPAuditLogsSetup.tf) file and copy its contents.

        Note

        For ingesting GCP data into an **Azure Government cloud**, use the [GCPAuditLogsSetup script for Azure Government](https://github.com/Azure/Azure-Sentinel/blob/master/DataConnectors/GCP/Terraform/sentinel_resources_creation_gov/GCPAuditLogsSetup/GCPAuditLogsSetup.tf) instead.
    2. Create another directory in your Cloud Shell environment, enter it, and create a new blank file.

        ```bash
        mkdir {other-directory-name} && cd {other-directory-name} && touch auditlog.tf
        ```
    3. Open *auditlog.tf* in the Cloud Shell editor and paste the contents of the script file into it. Check the filter values of the sink if they help ingest logs that you are interested in.
2. Initialize Terraform in the new directory by typing the following command in the terminal:

    ```bash
    terraform init 
    ```
3. When you receive the confirmation message that Terraform was initialized, run the script by typing the following command in the terminal:

    ```bash
    terraform apply 
    ```

    To ingest logs from an entire organization using a single Pub/Sub, type:

    ```bash
    terraform apply -var="organization-id= {organizationId} "
    ```
4. When asked if you want to create the resources listed, type *yes*.

When the output from the script is displayed, save the resources parameters for later use.

Wait five minutes before proceeding to set up the GCP Pub/Sub connector in Microsoft Sentinel.

# [Manual setup](#tab/manual)
Use the following steps to manually configure GCP Pub/Sub resources for audit log collection, they can be reused for other GCP data connectors to collect other log types using GCP Pub/Sub. Please use a dedicated log routing sink, Pub/Sub topic, and Pub/Sub subscription for each Google Cloud data connector.

#### Create a publishing topic

Use the [Google Cloud Platform Pub/Sub service](https://cloud.google.com/pubsub/docs/overview) to set up export of audit logs.

Follow the instructions in the Google Cloud documentation to [**create a topic**](https://cloud.google.com/pubsub/docs/create-topic) for publishing logs to.

- Choose a Topic ID that reflects the purpose of log collection for export to Microsoft Sentinel.
- Add a subscription in Pull mode (since Sentinel will pull messages) and descriptive name (e.g. sentinel-audit-sub for audit logs data connector), dedicate one topic per data connector. You can leave the default settings (ack deadline, retention) as is, or extend retention if you want messages to persist longer in case of downtime.
- Use a **Google-managed encryption key** for encryption.

#### Create a log sink

Use the [Google Cloud Platform Log Router service](https://cloud.google.com/logging/docs/export/configure_export_v2) to set up collection of audit logs.

**To collect logs for resources in the current project only:**

1. Verify that your project is selected in the project selector.
2. Follow the instructions in the Google Cloud documentation to **[set up a sink](https://cloud.google.com/logging/docs/export/configure_export_v2#creating_sink)** for collecting logs.

    - Choose a Name that reflects the purpose of log collection (log type, e.g. audit-logs-sentinel-sink) for export to Microsoft Sentinel.
    - Select "Cloud Pub/Sub topic" as the destination type, and choose the topic you created in the previous step.
    - **Scope and filters:** Decide which logs to include. For Audit Logs, you might include ALL audit logs in the project (the sink can be set to include admin activity, data access, etc., by default for the whole project or even entire organization if created at org level). For other log types like VPC Flow Logs or DNS, you’d set an inclusion filter for those specific log names, take a look at filters in [terraform scripts](https://github.com/Azure/Azure-Sentinel/tree/master/DataConnectors/GCP/Terraform/sentinel_resources_creation) for reference, and customize the filter to fit into your interest.

**To collect logs for resources throughout the entire organization:**

1. Select your **organization** in the project selector.
2. Follow the instructions in the Google Cloud documentation to **[set up a sink](https://cloud.google.com/logging/docs/export/configure_export_v2#creating_sink)** for collecting logs. One sink per log type/data connector, as filters in the sink apply to all downstream dataflows, each destination/topic gets same logs. You don't want your GKE logs to come to VPN data connector.

    - Choose a Name that reflects the purpose of log collection (log type, e.g. audit-logs-sentinel-sink) for export to Microsoft Sentinel.
    - Select "Cloud Pub/Sub topic" as the destination type, and choose the default "Use a Cloud Pub/Sub topic in a project".
    - **Scope and filters:** Decide which logs to include. For Audit Logs, you might include ALL audit logs in the project (the sink can be set to include admin activity, data access, etc., by default for the whole project or even entire organization if created at org level). For other log types, you’d set an inclusion filter for those specific log names, take a look at filters in [terraform scripts](https://github.com/Azure/Azure-Sentinel/tree/master/DataConnectors/GCP/Terraform/sentinel_resources_creation) for reference, and customize the filter to fit into your interest.
    - Enter the destination in the following format: `pubsub.googleapis.com/projects/{PROJECT_ID}/topics/{TOPIC_ID}`.
3. Under **Choose logs to include in the sink**, select **Include logs ingested by this organization and all child resources**.

#### Verify that GCP can receive incoming messages

1. In the GCP Pub/Sub console, navigate to **Subscriptions**.
2. Select **Messages**, and select **PULL** to initiate a manual pull.
3. Check the incoming messages.

---

If you're also setting up the **GCP Pub/Sub Security Command Center** connector, continue with the next section.

Otherwise, skip to Set up the GCP Pub/Sub connector in Microsoft Sentinel.

### Set up GCP Security Command Center

The instructions in this section are for using the Microsoft Sentinel **GCP Pub/Sub Security Command Center** connector.

See Set up GCP audit logs for using the Microsoft Sentinel **GCP Pub/Sub Audit Logs** connector.

See GKE Logs setup for using the Microsoft Sentinel **Google Kubernetes Engine** connector.

#### Configure continuous export of findings

Follow the instructions in the Google Cloud documentation to [**configure Pub/Sub exports**](https://cloud.google.com/security-command-center/docs/how-to-export-data#configure-pubsub-exports) of future SCC findings to the GCP Pub/Sub service.

1. When asked to select a project for your export, select a project you created for this purpose, or [create a new project](https://cloud.google.com/resource-manager/docs/creating-managing-projects#creating_a_project).
2. When asked to select a Pub/Sub topic where you want to export your findings, follow the instructions in Create a publishing topic to create a new topic.

### Set up the Google Kubernetes Engine connector

The instructions in this section are for using the Microsoft Sentinel **Google Kubernetes Engine** connector.

See GCP Security Command Center setup for using the Microsoft Sentinel **GCP Pub/Sub Security Command Center** connector.

See GCP Audit Logs setup for using the Microsoft Sentinel **GCP Pub/Sub Audit Logs** connector.

# [Terraform API Setup](#tab/terraformgke)
Use the following steps to create the GCP Pub/Sub resources required for GKE log collection by using Terraform.

1. Copy the Terraform audit log setup script provided by Microsoft Sentinel from the Sentinel GitHub repository into a different folder in your GCP Cloud Shell environment.

    1. Open the Terraform [GoogleKubernetesEngineLogSetup script](https://github.com/Azure/Azure-Sentinel/blob/master/DataConnectors/GCP/Terraform/sentinel_resources_creation/GoogleKubernetesEngineLogsSetup/GoogleKubernetesEngineLogSetup.tf) file and copy its contents.
    2. Create another directory in your Cloud Shell environment, enter it, and create a new blank file.

        ```bash
        mkdir {other-directory-name} && cd {other-directory-name} && touch gkelog.tf
        ```
    3. Open *gkelog.tf* in the Cloud Shell editor and paste the contents of the script file into it.
2. Initialize Terraform in the new directory by typing the following command in the terminal:

    ```bash
    terraform init 
    ```
3. When you receive the confirmation message that Terraform was initialized, run the script by typing the following command in the terminal:

    ```bash
    terraform apply 
    ```

    To ingest logs from an entire organization using a single Pub/Sub, type:

    ```bash
    terraform apply -var="organization-id= {organizationId} "
    ```
4. When asked if you want to create the resources listed, type *yes*.

When the output from the script is displayed, save the resources parameters for later use.

Wait five minutes before proceeding to set up the GCP Pub/Sub connector in Microsoft Sentinel.

---

## Set up the GCP Pub/Sub connector in Microsoft Sentinel

After you set up your GCP environment, install the connector solution in Microsoft Sentinel and configure a collector for your GCP project. Select the tab for the connector you want to set up.

# [GCP Audit Logs](#tab/auditlogs)
Perform the following steps to install and connect the GCP Pub/Sub Audit Logs connector in Microsoft Sentinel.

1. Open the [Azure portal](https://portal.azure.com/) and navigate to the **Microsoft Sentinel** service.
2. In the **Content hub**, in the search bar, type *Google Cloud Platform Audit Logs*.
3. Install the **Google Cloud Platform Audit Logs** solution.
4. Select **Data connectors**, and in the search bar, type *GCP Pub/Sub Audit Logs*.
5. Select the **GCP Pub/Sub Audit Logs** connector.
6. In the details pane, select **Open connector page**.
7. In the **Configuration** area, select **Add new collector**.

    [![Screenshot of GCP connector configuration](media/connect-google-cloud-platform/add-new-collector.png)](media/connect-google-cloud-platform/add-new-collector.png#lightbox)
8. In the **Connect new collector** panel, type the resource parameters you created when you set up the GCP environment.

    ![Screenshot of new collector side panel.](media/connect-google-cloud-platform/new-collector-dialog.png)
9. Make sure that the values in all the fields match their counterparts in your GCP project (the values in the screenshot are samples, not literals), and select **Connect**.

# [Google Security Command Center](#tab/scc)
Perform the following steps to install and connect the Security Command Center connector in Microsoft Sentinel.

1. Open the [Azure portal](https://portal.azure.com/) and navigate to the **Microsoft Sentinel** service.
2. In the **Content hub**, in the search bar, type *Google Security Command Center*.
3. Install the **Google Security Command Center** solution.
4. Select **Data connectors**, and in the search bar, type *Google Security Command Center*.
5. Select the **Google Security Command Center** connector.
6. In the details pane, select **Open connector page**.
7. In the **Configuration** area, select **Add new collector**.
8. In the **Connect new collector** panel, type the resource parameters you created when you set up the GCP environment.
9. Make sure that the values in all the fields match their counterparts in your GCP project (the values in the screenshot are samples, not literals), and select **Connect**.

# [GKE Logs](#tab/gkelogs)
Perform the following steps to install and connect the Google Kubernetes Engine connector in Microsoft Sentinel.

1. Open the [Azure portal](https://portal.azure.com/) and navigate to the **Microsoft Sentinel** service.
2. In the **Content hub**, in the search bar, type *Google Cloud Platform Audit Logs*.
3. Install the **Google Kubernetes Engine** solution.
4. Select **Data connectors**, and in the search bar, type *Google Kubernetes Engine (via Codeless Connector Framework)*.
5. Select the **Google Kubernetes Engine (via Codeless Connector Framework)** connector.
6. In the details pane, select **Open connector page**.
7. In the **Configuration** area, select **Add new collector**.
8. In the **Connect new collector** panel, type the resource parameters you created when you set up the GCP environment.
9. Make sure that the values in all the fields match their counterparts in your GCP project (the values in the screenshot are samples, not literals), and select **Connect**.

---

## Verify that the GCP data is in the Microsoft Sentinel environment

Use the following steps to confirm that Microsoft Sentinel is receiving data from GCP.

1. To ensure that the GCP logs were successfully ingested into Microsoft Sentinel, run the following query 30 minutes after you finish the steps in Set up the GCP Pub/Sub connector in Microsoft Sentinel.

# [GCP Audit Logs](#tab/auditlogs)
```kusto
    GCPAuditLogs 
    | take 10 
    ```

# [Google Security Command Center](#tab/scc)
```kusto
    GoogleSCC 
    | take 10 
    ```

# [GKE Logs](#tab/gkelogs)
```kusto
    GKEAudit 
    | take 10 
    ```

---
2. Enable the [Microsoft Sentinel health feature](enable-monitoring) for data connectors.

## Troubleshooting

Use the following guidance to resolve common issues when setting up the GCP Pub/Sub connectors.

1. **"Error 409: Requested entity already exists"** when running Terraform scripts: Terraform state is the file Terraform uses to track the resources it manages. If the resources already exist in GCP, import them into Terraform state so Terraform tracks them instead of trying to recreate them. For example, with error message: "Error creating WorkloadIdentityPool: googleapi: Error 409: Requested entity already exists", import the existing workload identity pool into Terraform state so Terraform can manage it declaratively. Find the pool ID and project ID, then use the following command to import the existing workload identity pool into your local Terraform state:

```bash
terraform import google_iam_workload_identity_pool.<POOL_RESOURCE_NAME> projects/<PROJECT_ID>/locations/global/workloadIdentityPools/<POOL_ID>
```

1. **"HTTP 400: `invalid_grant` with `invalid_rapt`"** If Terraform reports `oauth2: cannot fetch token: 400 Bad Request` with `invalid_rapt`, refresh your credentials according to your organization's [Google Cloud reauthentication requirements](https://cloud.google.com/docs/authentication/reauthentication). For local Application Default Credentials, run `gcloud auth application-default login`. If `gcloud` is signed in with the account you intend to use for Terraform, the provider can use its short-lived access token directly. This does not bypass reauthentication requirements. **Option 1: Supply a token for one command (recommended).**

```
```bash
GOOGLE_OAUTH_ACCESS_TOKEN=$(gcloud auth print-access-token) terraform plan
```

**Option 2: Export the token for several commands.**

```bash
unset GOOGLE_OAUTH_ACCESS_TOKEN
GOOGLE_OAUTH_ACCESS_TOKEN=$(gcloud auth print-access-token) && export GOOGLE_OAUTH_ACCESS_TOKEN
```

Bypassing Terraform's Credential Fetcher: When you run terraform plan/apply normally, Terraform attempts to fetch its own fresh token using Google's SDK libraries. This independent fetch request triggers the Google API to demand a fresh re-authentication challenge (generating the invalid\_rapt error). Access Token carries the Verification: gcloud auth print-access-token extracts the actual, short-lived OAuth 2.0 token currently active in your Cloud Shell terminal. Because you already passed the security checks to open Cloud Shell, this token already has the valid RAPT status attached to it. By exporting GOOGLE\_OAUTH\_ACCESS\_TOKEN, you force the Google Terraform Provider to completely skip its normal authentication flow. It takes your pre-authenticated token and passes it directly to the GCP APIs, which accept it because it is already valid and verified.

1. Seeing unwanted logs or Logs loss in Sentinel:

    - Check if a subscription is shared across multiple data connectors, use a dedicated (log routing sink, Pub/Sub topic, subscription) combination for each Google Cloud data connector. When different connectors (e.g. GCP Pub/Sub Audit Logs and Google Kubernetes Engine (via Codeless Connector Framework) are two different connectors) share a subscription, they compete for messages rather than each receiving a copy. If one connector acknowledges a message intended for another, that message may be missing from your Sentinel logs. If your Log Router Sink is configured to write to one Pub/Sub Topic, you can attach multiple Subscriptions to that single topic. In this setup, if you use each subscription for different data connector, they receive the same logs that allowed by the filters in the same sink. A sink configured with filters only allow audit logs data should not be shared for other subscriptions that are used for other data connectors.
    - Check the configuration of inclusion filter and exclusion filter in the Log Router Sink that you are using in Google Cloud for the data connector, preview logs and change it with Cloud Assist so you determine which logs are included in logs routing sink.