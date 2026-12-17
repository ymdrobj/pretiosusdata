---
title: "Keep a late S3 event from replacing newer data"
date: 2026-12-17
slug: "keep-a-late-s3-event-from-replacing-newer-data"
description: "Protect event-driven ingestion from stale publication by binding each result to its S3 object version and checking order when it becomes visible."
tags: ["aws", "s3", "data-engineering", "pipelines", "reliability"]
draft: false
---

A supplier uploads a replacement price list to the same S3 key twice. In this hypothetical pipeline, each upload triggers a worker that validates the file and publishes prices for purchasing analysts. The second file finishes processing first. Then the slower worker publishes the first file, and the analysts see old prices again.

Both workers succeeded. Duplicate detection alone would also let both through, because these are different uploads. I would make publication conditional on source order, with each processed result tied to the exact object version it came from.

S3 [event notifications are designed for at-least-once delivery](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html), so a consumer needs to tolerate repeat delivery. Ordering is a separate concern. AWS's [event message documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-content-structure.html) says notifications can arrive out of order and provides a hexadecimal `sequencer` for object creation and deletion events. Larger values represent later events for the same object key. Values from different keys cannot establish a shared order.

For the price-list pipeline, keep publication state per bucket and decoded object key. Compare sequencers correctly: AWS specifies left-padding the shorter string with zeros before a lexicographical comparison. Do not assume ordinary string comparison works for unequal lengths.

The worker also needs the right bytes. In a versioned bucket, retain the event's `versionId` and request that version with [GetObject](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetObject.html). A request without a version ID retrieves the current version. By the time an old notification arrives, that may be a different upload. Version-specific retrieval requires `s3:GetObjectVersion` permission. Keep source versions available for the intended retry window.

I would write each validated result to an immutable location, then update a small publication record containing its location, source version and sequencer. Consumers resolve that record to find the published prices. The update must atomically check that the candidate sequencer is greater than the currently published one. Equal values leave the existing publication unchanged.

An early check can save processing, but the decisive check belongs at publication. Two workers can both pass a check against yesterday's state before either finishes. If the older worker completes last, its conditional update must fail. Its staged output can be removed later; it must never overwrite the result already referenced by the publication record.

This design makes the pointer update the point at which new data becomes visible. It assumes consumers actually read through that pointer. A separate, unconditional overwrite of a warehouse table would reintroduce the race, even if the publication record itself were correct.

There are limits. This example handles complete replacement files for one key. A feed of incremental changes may require every change to be applied, and a delivery spread across several keys needs an explicit batch protocol. If the newest file fails validation, the last valid prices remain published; expose that failure and the published source version so analysts can see that prices are stale.

Before releasing this pipeline, upload two distinguishable price lists and deliberately delay the first worker until the second publishes. Redeliver both notifications. The second list should remain visible without another publication for a duplicate. Then make the newest file invalid and verify that purchasing sees the previous valid list together with a clear freshness failure. Those outcomes test the behavior analysts depend on when deliveries overlap.
