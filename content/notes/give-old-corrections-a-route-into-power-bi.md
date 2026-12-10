---
title: "Give old corrections a route into Power BI"
date: 2026-12-10
slug: "give-old-corrections-a-route-into-power-bi"
description: "A successful incremental refresh can leave historical corrections behind. Define how changed source periods reach the semantic model."
tags: ["power-bi", "data-engineering", "incremental-refresh", "reliability"]
draft: false
---

A finance analyst corrects an October transaction in December. The warehouse shows the revised amount, but the Power BI report still shows the original. Its morning refresh completed successfully.

In this hypothetical model, incremental refresh retains five years of transactions and refreshes only the most recent seven days, using transaction date to partition the table. That saves repeated source reads and model processing. It also means the October correction sits outside the work requested by the normal refresh.

I would define the historical correction path when configuring the policy. Otherwise, a routine source update becomes a reporting incident with no agreed repair procedure.

The distinction between retention and refresh matters. Power BI's [partition documentation](https://learn.microsoft.com/en-us/power-bi/connect-data/incremental-refresh-xmla) explains that rows older than the refresh period stop being refreshed. Keeping five years available for analysis does not mean those five years are reread each morning.

Turning on Detect data changes does not automatically solve this. The standard setting evaluates the maximum value of a separate audit timestamp for each period in the incremental range. Microsoft's [configuration guide](https://learn.microsoft.com/en-us/power-bi/connect-data/incremental-refresh-configure) describes that scope explicitly. Updating an October row's audit timestamp in December does not move its transaction date into the seven-day refresh window.

There are two reasonable operating choices. If corrections routinely arrive within a predictable period, widen the refresh window to cover that period and measure the additional work. If old corrections are rare and scattered, keep the daily window small and build a targeted repair process. The latter needs an owner and durable tracking; it should not depend on someone remembering which report uses the corrected table.

For the October transaction, I would have the warehouse correction process record the affected transaction period and a correction ID. After the source change commits, the repair process identifies the corresponding current model partition, refreshes it, and checks the corrected transaction in the semantic model.

On models with XMLA read/write access, Microsoft documents selective historical partition refresh through tools such as SQL Server Management Studio. Confirm that the workspace supports that access before choosing this approach. Historical partitions can be consolidated as time passes, so resolve the current partition boundaries rather than assuming one partition per day. Where targeted processing is unavailable, agree on a broader supported refresh procedure and its operating window.

Changing the partition date itself needs special care. Microsoft's [troubleshooting guide](https://learn.microsoft.com/en-us/power-bi/connect-data/incremental-refresh-troubleshoot) explains that this behaves as an insertion and deletion across partitions. Refreshing only the destination can leave the old copy behind. Track both the original and corrected dates, then ensure the repair covers both locations.

Hard deletes also need an explicit signal. The standard change-detection setting does not detect deleted rows. I would retain the affected period in the correction record before deleting the source row, so the repair process can reload the relevant partition even though the row has disappeared.

A wider daily window spends more resources repeatedly. Targeted repairs spend engineering effort and can leave reports stale while queued. Choose based on how often corrections occur, how far back they reach, and how quickly finance needs them visible.

Before relying on the process, correct an amount outside the normal window, move a transaction across periods, and delete a historical row in a test dataset. Verify the affected IDs and totals in the model after repair. Close the correction record only when those checks pass; a successful refresh status alone would have missed the opening problem.
