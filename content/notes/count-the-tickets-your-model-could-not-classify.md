---
title: "Count the tickets your model could not classify"
date: 2026-11-26
slug: "count-the-tickets-your-model-could-not-classify"
description: "Preserve the full input population when loading AI batch results, so missing classifications do not quietly distort reports."
tags: ["ai", "data-engineering", "bedrock", "batch-inference", "data-quality"]
draft: false
---

Imagine a support manager using a weekly report to decide which product problems need engineering time. An overnight AI job reads closed tickets and assigns each a problem category, saving analysts from labeling them manually. In this hypothetical pipeline, the warehouse loader keeps only successful classifications.

The report can now hide part of the workload. If complex tickets fail more often than short ones, the category distribution may understate the problems that consume the most support effort. That is a possibility to investigate, not an assumption about how the model behaves.

I would keep every selected ticket in the reporting population and store classification status separately from category. A ticket without an accepted label still counts toward the workload the manager is trying to understand.

Amazon Bedrock batch inference provides a concrete example. Its [output format](https://docs.aws.amazon.com/bedrock/latest/userguide/batch-inference-results.html) contains an `error` object instead of `modelOutput` when inference fails for a record. The output manifest distinguishes successful records from errors; its processed count includes both. A loader that reads only `modelOutput` discards evidence the service already supplies.

There can also be records without results. Bedrock documents a [PartiallyCompleted status](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_GetModelInvocationJob.html) for jobs where not all records could be processed in time. The submitted population therefore needs its own durable record, independent of whatever comes back.

Before submission, I would write an input manifest with one row per request: run ID, record ID, ticket ID, source revision, and classification configuration version. The latter identifies the model, prompt, and category definitions used. This is application metadata I would maintain alongside the batch.

Supply the record IDs explicitly. Bedrock's [input documentation](https://docs.aws.amazon.com/bedrock/latest/userguide/batch-inference-data.html) warns that output order is not guaranteed to match input order. Match results by ID within the run, and reject unexpected or duplicate IDs. Pairing lines by position could attach a valid category to the wrong ticket.

Reconcile that manifest into one outcome per request. Distinguish inference errors, missing results, rejected outputs, and accepted labels. A returned response only becomes accepted after parsing and checking the category against the allowed values. Those checks establish a usable format; a separate human-reviewed sample is still needed to measure classification accuracy.

For the report, start from the manifest. This illustrative, untested SQL assumes one reconciled outcome per run and record, and one selected revision per ticket:

```sql
SELECT
    COUNT(*) AS selected_tickets,
    SUM(CASE WHEN o.status = 'accepted' THEN 1 ELSE 0 END)
        AS classified_tickets
FROM classification_input i
LEFT JOIN classification_outcome o
  ON o.run_id = i.run_id
 AND o.record_id = i.record_id
WHERE i.run_id = :run_id;
```

Show coverage beside the category chart, and label whether percentages use all selected tickets or only classified tickets. Check coverage by channel and ticket length as well; a healthy overall percentage can conceal a poorly covered group.

This adds reconciliation work and makes an incomplete report visibly incomplete. It also gives the support manager a basis for deciding whether to act. Before using the report to allocate engineering time, inspect a sample of unclassified tickets. If their inclusion changes which problem deserves attention, repair or manually complete that group before making the allocation.

