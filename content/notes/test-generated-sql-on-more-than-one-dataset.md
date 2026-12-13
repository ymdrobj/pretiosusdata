---
title: "Test generated SQL on more than one dataset"
date: 2026-12-13
slug: "test-generated-sql-on-more-than-one-dataset"
description: "Use small, deliberately varied database fixtures to expose SQL mistakes that a single correct-looking result can conceal."
tags: ["ai", "data-engineering", "sql", "evaluation", "testing"]
draft: false
---

A sales analyst asks an AI assistant to list every customer and their number of paid orders, including customers with none. The assistant translates the request into SQL. In this hypothetical pilot, its result matches the analyst's reference query on the test database, so the team marks the question as passed.

Every customer in that database has a paid order. A query that silently drops customers with none can pass the comparison too. I would test important generated queries against several small datasets designed to separate correct logic from plausible mistakes.

Keep the question and candidate SQL fixed while changing the data. Asking the model to generate a fresh query for each dataset would mix two measurements: whether this query is correct and whether the model generates it consistently.

For the customer request, start with one customer and two paid orders. Then add a customer with no orders, followed by one with only a canceled order. The expected counts are two, zero, and zero. These are constructed expectations, not benchmark results.

The following illustrative, untested query is deliberately wrong for that request:

```sql
SELECT c.customer_id, COUNT(o.order_id) AS paid_orders
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.customer_id
WHERE o.status = 'paid'
GROUP BY c.customer_id;
```

The `WHERE` condition removes both zero-count customers. PostgreSQL's [join documentation](https://www.postgresql.org/docs/current/queries-table-expressions.html) explains why filtering in `ON` and filtering after an outer join produce different results. Here, putting the paid-status condition in the join allows customers without qualifying orders to remain.

That fix still needs a useful test. If someone changes the aggregate to `COUNT(*)`, the unmatched customer gets counted as one joined row. PostgreSQL distinguishes [counting rows from counting non-null values](https://www.postgresql.org/docs/current/functions-aggregate.html). Counting the non-null order ID gives zero for the unmatched row, assuming order IDs are required and the join has not multiplied orders.

I would deliberately introduce those two mistakes into the reviewed reference query and confirm that the fixtures reject them. If the wrong variants still pass, expand the data before trusting the evaluation score. Add cases because they expose a specific failure, rather than making a large random copy of production and hoping it contains the right distinctions.

This approach has a research basis. Zhong, Yu, and Klein's [work on distilled test suites for text-to-SQL](https://arxiv.org/abs/2010.02840) evaluates queries across multiple constructed databases to approximate semantic correctness. A small hand-built suite applies that idea locally; it does not inherit the paper's measured results or prove equivalence for every possible database.

Run the comparisons on the target database engine, with the intended types and constraints. Compare customer IDs and counts, preserving duplicate rows. Ignore row order unless the request requires ordering. Otherwise, the comparison itself can hide missing customers or report harmless ordering differences as failures.

The cost is maintaining fixtures and expected results as business definitions change. A narrowly scoped assistant can justify that work for recurring, consequential questions. Small fixtures also say little about performance on a large warehouse, which needs separate testing.

For this pilot, keep the zero-order cases outside the examples supplied to the model. After a model or prompt change, run each generated candidate across the same fixtures and inspect failures before release. The analyst's question should pass only when all customers remain present with the agreed counts, including the ones the original test data never represented.
