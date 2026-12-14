---
title: List continuous report categories - cloud discovery API - Microsoft Defender for Cloud Apps | Microsoft Learn
description: This article describes the list continuous report categories request in the Defender for Cloud Apps cloud discovery API.
canonicalUrl: https://learn.microsoft.com/en-us/defender-cloud-apps/api-discovery-list-categories
platformId: f2e12c27-8a32-3360-7e2f-149c8c039e91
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
document_id: c92b6c94-00fe-f9fb-ac17-5c9f5d8b2cbe
document_version_independent_id: c92b6c94-00fe-f9fb-ac17-5c9f5d8b2cbe
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-for-cloud-apps/api-discovery-list-categories.md
site_name: Docs
depot_name: Learn.defender-cloud-apps
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: api-discovery-list-categories
moniker_range_name: ''
source_path: defender-for-cloud-apps/api-discovery-list-categories.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-for-cloud-apps/api-discovery-list-categories.md
---

# List continuous report categories - cloud discovery API - Microsoft Defender for Cloud Apps

Run the POST request to fetch a list of categories associated with a continuous report.

## HTTP request

```rest
POST api/v1/discovery/discovered_apps/categories/
```

## Request BODY parameters

| Parameter | Description |
| --- | --- |
| filters (*optional*) | Filter objects with all the search filters for the request by category id |
| sortDirection (*optional*) | The sorting direction. Possible values are: `asc` and `desc` |
| sortField (*optional*) | Fields used to sort entities. Possible values are:- **score**: The total number of apps in this category |
| skip (*optional*) | Skips the specified number of records |
| limit (*optional*) | Maximum number of records returned by the request |
| streamId | Filter records by continuous report ID |
| timeFrame (*optional*) | Filter records by the number of days since the continuous report was last used |

## Example

### Request

Here is an example of the request.

```rest
curl -XPOST -H "Authorization:Token <your_token_key>" -H "Content-Type: application/json" "https://<tenant_id>.<tenant_region>.portal.cloudappsecurity.com/api/v1/discovery/discovered_apps/categories/" -d '{
  "filters": {
    // some filters
  },
  "skip": 5,
  "limit": 10,
  "streamId": <continuous_report_id>
}'
```

### Response

Returns a list of app tags in JSON format.

```json
[
  {
    "id": "SAASDB_CATEGORY_PRODUCT_DESIGN",
    "total": 2
  }
]
```

The response object defines the following properties.

| Field name | Field type | Field description |
| --- | --- | --- |
| id | string | The id of the category |
| total | int | The total number of services in the category |

## Supported log types

The following category IDs are currently supported:

| ID | Name |
| --- | --- |
| SAASDB\_CATEGORY\_ACCOUNTING\_AND\_FINANCE | Accounting and finance |
| SAASDB\_CATEGORY\_ADVERTISING | Advertising |
| SAASDB\_CATEGORY\_ALL | All categories |
| SAASDB\_CATEGORY\_BUSINESS\_INTELLIGENCE | Business intelligence |
| SAASDB\_CATEGORY\_BUSINESS\_MANAGEMENT | Business management |
| SAASDB\_CATEGORY\_CLOUD\_COMPUTING\_PLATFORM | Cloud computing platform |
| SAASDB\_CATEGORY\_CLOUD\_STORAGE | Cloud storage |
| SAASDB\_CATEGORY\_CODE\_HOSTING | Code hosting |
| SAASDB\_CATEGORY\_COLLABORATION | Collaboration |
| SAASDB\_CATEGORY\_COMMUNICATIONS | Communications |
| SAASDB\_CATEGORY\_CONSUMER | Consumer |
| SAASDB\_CATEGORY\_CONTENT\_MANAGEMENT | Content management |
| SAASDB\_CATEGORY\_CONTENT\_SHARING | Content sharing |
| SAASDB\_CATEGORY\_CRM | CRM |
| SAASDB\_CATEGORY\_CUSTOMER\_SUPPORT | Customer support |
| SAASDB\_CATEGORY\_DATA\_ANALYTICS | Data analytics |
| SAASDB\_CATEGORY\_DEVELOPMENT\_TOOLS | Development tools |
| SAASDB\_CATEGORY\_ECOMMERCE | E-commerce |
| SAASDB\_CATEGORY\_EDUCATION | Education |
| SAASDB\_CATEGORY\_FORUMS | Forums |
| SAASDB\_CATEGORY\_GENERATIVE\_AI | Generative AI |
| SAASDB\_CATEGORY\_HEALTH | Health |
| SAASDB\_CATEGORY\_HOSTING\_SERVICES | Hosting services |
| SAASDB\_CATEGORY\_HUMAN\_RESOURCE\_MANAGEMENT | Human-resource management |
| SAASDB\_CATEGORY\_INTERNET\_OF\_THINGS | Internet of Things |
| SAASDB\_CATEGORY\_IT\_SERVICES | IT services |
| SAASDB\_CATEGORY\_MARKETING | Marketing |
| SAASDB\_CATEGORY\_MEDIA | Media |
| SAASDB\_CATEGORY\_NEWS\_AND\_ENTERTAINMENT | News and entertainment |
| SAASDB\_CATEGORY\_ONLINE\_MEETINGS | Online meetings |
| SAASDB\_CATEGORY\_OPERATIONS\_MANAGEMENT | Operations management |
| SAASDB\_CATEGORY\_PERSONAL\_INSTANT\_MESSAGING | Personal instant messaging |
| SAASDB\_CATEGORY\_PRODUCT\_DESIGN | Product design |
| SAASDB\_CATEGORY\_PRODUCTIVITY | Productivity |
| SAASDB\_CATEGORY\_PROJECT\_MANAGEMENT | Project management |
| SAASDB\_CATEGORY\_PROPERTY\_MANAGEMENT | Property management |
| SAASDB\_CATEGORY\_SALES | Sales |
| SAASDB\_CATEGORY\_SECURITY | Security |
| SAASDB\_CATEGORY\_SOCIAL\_NETWORK | Social network |
| SAASDB\_CATEGORY\_SUPLLY\_CHAIN\_AND\_LOGISTICS | Supply chain and logistics |
| SAASDB\_CATEGORY\_TIME\_TRACKING | Time tracking |
| SAASDB\_CATEGORY\_TRANSPORTATION\_AND\_TRAVEL | Transportation and travel |
| SAASDB\_CATEGORY\_UNCLASSIFIED | Unclassified |
| SAASDB\_CATEGORY\_VENDOR\_MANAGEMENT\_SYSTEM | Vendor management system |
| SAASDB\_CATEGORY\_WEB\_ANALYTICS | Web analytics |
| SAASDB\_CATEGORY\_WEBMAIL | Webmail |
| SAASDB\_CATEGORY\_WEBSITE\_MONITORING | Website monitoring |
| SAASDB\_SUBCATEGORY\_INSURANCE\_AND\_INVESTMENTS | Accounting and finance |

If you run into any problems, we're here to help. To get assistance or support for your product issue, please [open a support ticket](/en-us/defender-xdr/contact-defender-support).