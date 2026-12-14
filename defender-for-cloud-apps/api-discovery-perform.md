---
title: Perform file upload - cloud discovery API - Microsoft Defender for Cloud Apps | Microsoft Learn
description: This article describes the perform file upload request in the Defender for Cloud Apps cloud discovery API.
canonicalUrl: https://learn.microsoft.com/en-us/defender-cloud-apps/api-discovery-perform
platformId: 2d3c6189-480b-953d-b863-4b8b844d648a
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
ms.date: 2023-01-29T00:00:00Z
ms.topic: reference
document_id: c7f9c70d-ae33-fe68-93d4-a3e91adcf630
document_version_independent_id: c7f9c70d-ae33-fe68-93d4-a3e91adcf630
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud-apps/api-discovery-perform.md
site_name: Docs
depot_name: Learn.defender-cloud-apps
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: api-discovery-perform
moniker_range_name: ''
source_path: defender-for-cloud-apps/api-discovery-perform.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud-apps/api-discovery-perform.md
---

# Perform file upload - cloud discovery API - Microsoft Defender for Cloud Apps

Upload the file contents by performing an HTTP PUT request. You will be required to use the URL returned by the [Initiate file upload](api-discovery-initiate) request.

Note

- You can upload individual files of up to 5 GB. If you need to upload larger files, break the cloud discovery data into multiple chunks.
- If you do not know which environment you are running, check the [Initiate file upload](api-discovery-initiate) request, which returns this information.

## HTTP request

```rest
PUT https://<initiate_file_upload_response_url>
```

Note

For Azure:

- If your file is under 64 MB, add the header "x-ms-blob-type: BlockBlob" to your request.
- If your file size is greater than 64MB, upload it in chunks. the easiest way to do this is using the [Azure SDK](https://azure.microsoft.com/downloads/).

## Example

### Request

Here is an example of the request for Azure.

```rest
curl --request PUT --upload-file <file_to_upload_full_path> -H "x-ms-blob-type: BlockBlob" "https://<initiate_file_upload_response_url>"
```

Here is an example of the request for Azure Java SDK.

```java
File fileReference = new File("file.name");
// Create a blob using the URI that contains the shared access signature.
CloudBlockBlob sasBlob = new CloudBlockBlob(uri);

// Upload the file to the blob.
sasBlob.upload(new FileInputStream(fileReference), fileReference.length());
```

If you run into any problems, we're here to help. To get assistance or support for your product issue, please [open a support ticket](/en-us/defender-xdr/contact-defender-support).