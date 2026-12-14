---
title: Rerun queries in query history - Microsoft Defender XDR | Microsoft Learn
description: View previously run advanced hunting queries in the Query history tab and rerun them even after closing the original query tab.
canonicalUrl: https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-query-history
platformId: 69f51fd8-567f-64bd-5113-0911175c1140
locale: en-us
uhfHeaderId: MSDocsHeader-MicrosoftDefender
page_type: conceptual
author: yohasson
ms.author: yohasson
breadcrumb_path: /defender-xdr/breadcrumb/toc.json
permissioned-type: public
feedback_system: Standard
feedback_product_url: https://techcommunity.microsoft.com/t5/microsoft-365-defender/bd-p/MicrosoftThreatProtection
ms.service: defender-xdr
ms.subservice: adv-hunting
ms.localizationpriority: medium
ms.collection:
- m365-security
- tier3
ms.custom:
- msecd-doc-authoring-1014
- cx-ti
- cx-ah
ms.topic: how-to
ms.date: 2026-07-02T00:00:00Z
ai-usage: ai-assisted
document_id: 9301f020-ae29-7224-9eb5-c90e25d8e86b
document_version_independent_id: 9301f020-ae29-7224-9eb5-c90e25d8e86b
original_content_git_url: https://github.com/MicrosoftDocs/defender-docs-pr/blob/live/defender-xdr/advanced-hunting-query-history.md
site_name: Docs
depot_name: MSDN.defender-xdr
schema: Conceptual
toc_rel: toc.json
feedback_help_link_type: ''
feedback_help_link_url: ''
asset_id: advanced-hunting-query-history
moniker_range_name: ''
source_path: defender-xdr/advanced-hunting-query-history.md
github_feedback_content_git_url: https://github.com/MicrosoftDocs/defender-docs/blob/public/defender-xdr/advanced-hunting-query-history.md
---

# Rerun queries in query history - Microsoft Defender XDR

## Query history overview

Important

Some information relates to prereleased product which may be substantially modified before it's commercially released. Microsoft makes no warranties, express or implied, with respect to the information provided here.

Your previous queries appear in the **Query history** tab in the lower half of the advanced hunting page. You can rerun past queries even after closing the tab where they ran.

## View the query history tab

To view your query history, select the **Query history** tab.

[![Screenshot of the query history pane in advanced hunting](media/advanced-hunting-query-history/advanced-hunting-query-history.png)](media/advanced-hunting-query-history/advanced-hunting-query-history.png#lightbox)

Recent queries appear with the newest first. The list keeps up to 30 queries from the last 28 days.

By default, **Query history** shows these columns:

- Time - when the query started
- Query
- Query time - how long the query took
- State - whether the query finished, failed, or was throttled

To hide columns, select **Customize columns**.

## Rerun queries from query history

To reuse a previous query, select it. The **Run query** and **Use in editor** options appear.

[![Screenshot of the query history functions in advanced hunting](media/advanced-hunting-query-history/advanced-hunting-query-history-functions.png)](media/advanced-hunting-query-history/advanced-hunting-query-history-functions.png#lightbox)

Select **Run query** to run it right away, or select **Use in editor** to edit it first.