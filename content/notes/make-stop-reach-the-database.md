---
title: "Make Stop reach the database"
date: 2026-12-15
slug: "make-stop-reach-the-database"
description: "An AI data assistant needs a cancellation path that reaches the running query and safely releases its database connection."
tags: ["ai", "data-engineering", "postgresql", "agents", "reliability"]
draft: false
---

Consider a hypothetical data engineer using an AI assistant to investigate a delayed load. The assistant submits a read-only PostgreSQL query comparing source and destination counts. The engineer spots a missing date filter and presses Stop. The chat stops updating, but the query keeps running and occupying a database connection.

An assistant that submits SQL needs a cancellation path through its application worker to the database driver. Stopping generation or abandoning an HTTP response does not, by itself, establish that the database work has stopped. I would make cancellation part of the query tool's contract before giving the assistant access to a shared database.

The worker needs to retain ownership of the execution after the chat request ends. Associate the investigation with its active query and connection, and make Stop prevent further submissions. A queued query should be rejected before execution if its investigation has already been canceled. An active query needs the driver's supported cancellation mechanism.

PostgreSQL's [libpq cancellation documentation](https://www.postgresql.org/docs/current/libpq-cancel.html) makes a useful distinction: successfully dispatching a cancellation request does not guarantee that it had an effect. The query may already have finished. An effective cancellation produces an error result on the original connection.

That distinction should survive in application state. Record when cancellation was requested and when the query's outcome became known. The interface can acknowledge Stop immediately while cleanup continues. It should not report the database query as canceled merely because the cancel call returned successfully.

Connection pooling makes the ordering consequential. Suppose the worker returns its connection to the pool while a separate cancellation task is still pending. Another investigation borrows it and starts a query. A late cancellation targets work on that connection, creating a risk for the new borrower.

I would keep the connection checked out until the cancellation path and result processing have finished. In libpq's ordinary asynchronous query flow, [results must still be read until completion after cancellation](https://www.postgresql.org/docs/current/libpq-async.html). Higher-level drivers may handle that internally; verify the driver's behavior before adding application cleanup around it. If the query ran inside an explicit transaction that is now failed, end that transaction with [ROLLBACK](https://www.postgresql.org/docs/current/sql-rollback.html) before reuse. If cleanup cannot establish a usable connection, discard it from the pool.

A server-side timeout provides a fallback when the worker disappears or cancellation cannot get through. PostgreSQL's [statement_timeout](https://www.postgresql.org/docs/current/runtime-config-client.html#GUC-STATEMENT-TIMEOUT) aborts statements that exceed the configured duration. It starts measuring at the server, so it does not cover time spent waiting in the application's queue. Apply an application deadline as well, and avoid submitting work whose deadline has expired.

There is a cost to waiting for cleanup: the pool slot remains occupied after the user has moved on. Bound that wait and record cleanup failures. Returning a connection early makes the interface appear responsive while leaving the next request to discover its condition.

For the delayed-load assistant, test Stop during a deliberately slow read and again just as it finishes. Check that no follow-up query launches, the original query reaches a known outcome, and the next borrower can execute normally. Also test a lost connection: the outcome may remain unknown, but that connection must not return to service. Measure the interval between Stop and confirmed completion. That gives the team evidence about how much abandoned work remains after the engineer corrects the filter.
