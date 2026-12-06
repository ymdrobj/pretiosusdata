---
title: "Tell your data agent when the result is incomplete"
date: 2026-12-06
slug: "tell-your-data-agent-when-the-result-is-incomplete"
description: "Make SQL result completeness explicit in AI tool responses, so a page of rows cannot quietly become a business total."
tags: ["ai", "data-engineering", "athena", "agents", "sql"]
draft: false
---

Suppose a finance analyst asks an AI assistant for November refunds by reason. The assistant generates SQL against Amazon Athena, reads the returned rows, and explains where refunds increased. In this hypothetical application, the query tool sends only the first page of refund records to keep the model's context small. The assistant adds them up and presents the result as the monthly total.

The SQL completed successfully. The error appeared when the tool passed a partial result to the model without saying what was missing. I would make result completeness an explicit part of the tool contract before using this assistant for reconciliation.

Athena's [GetQueryResults API](https://docs.aws.amazon.com/athena/latest/APIReference/API_GetQueryResults.html) returns results from an existing query execution. Its `MaxResults` parameter accepts at most 1,000 rows per request, and `NextToken` identifies where pagination can continue. A successful API response therefore does not establish that the tool has retrieved the whole result.

The adapter should track two separate boundaries: whether it fetched all result pages, and whether it included all fetched data in the model response. A framework that retrieves every page and then clips the serialized output has still delivered an incomplete result. Put the completeness metadata inside a bounded response that downstream serialization preserves.

For the refunds assistant, I would return the query execution ID, delivered row count, completeness state, and reason for stopping. This illustrative application response is untested; these are proposed fields, not Athena's response schema:

```json
{
  "query_execution_id": "example-query-id",
  "delivery": "partial",
  "rows_delivered": 200,
  "stop_reason": "tool_row_budget",
  "continuation_available": true
}
```

Keep the actual continuation token in application state, bound to the execution and authorized caller. The assistant can request another page through that handle. If fetching a later page fails, preserve the partial state rather than returning the accumulated rows as a successful complete result.

For a monthly total, I would usually avoid transferring individual refunds. Have Athena calculate the aggregates over the full filtered population, then return the small result:

```sql
SELECT reason, COUNT(*) AS refund_count, SUM(amount) AS refund_amount
FROM refunds
WHERE refund_date >= DATE '2026-11-01'
  AND refund_date < DATE '2026-12-01'
GROUP BY reason;
```

This untested example assumes one row per refund, a date-typed reporting field, and amounts in one agreed currency. Those assumptions still need validation. Complete delivery cannot repair the wrong grain or reporting definition.

SQL limits introduce another boundary. Athena documents that [LIMIT restricts the query's result set](https://docs.aws.amazon.com/athena/latest/ug/select.html); without `ORDER BY`, the selected results are arbitrary. Fetching every page of a query containing `LIMIT 200` delivers that query completely, but does not establish coverage of November's refunds. Record any tool-added limit and retain the executed SQL for review. A limited preview must remain labeled as a preview.

Pagination adds state and latency. Aggregation reduces transfer volume but gives the model fewer individual records to inspect. I would separate the summary from an explicitly labeled drill-down, and require another query when the analyst wants examples.

Test this with a fixed refund dataset whose largest refund appears beyond the first page. Force both a tool row cap and a later-page failure. The assistant should obtain a complete aggregate or state that it cannot establish the total. Compare its answer with reference SQL before allowing finance to use it for reconciliation.
