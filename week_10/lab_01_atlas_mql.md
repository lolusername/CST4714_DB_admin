# Lab 1: Find and Change the Right Document

[Open in GitHub](https://github.com/lolusername/CST4714_DB_admin/blob/main/week_10/lab_01_atlas_mql.md)

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lolusername/CST4714_DB_admin/blob/main/week_10/materials/notebooks/04_atlas_mql_modeling.ipynb)

A support tool must update one request without changing everybody else's data.
Practice the filters and write operators that make that possible.

Work individually in class. Submit your saved Colab copy’s sharing link, with output and writing; give the instructor viewer access.

## 1. Query the Supplied Tickets

Click **Open in Colab** above and save a working copy in Drive. The
[downloadable notebook](materials/notebooks/04_atlas_mql_modeling.ipynb) also supports local Jupyter.

The default practice path needs no database account. Colab requires a Google
sign-in. The Atlas path uses your own Free cluster,
a hidden connection-URI prompt, a temporary runtime-IP rule, and the `cst4714_mql` practice
database. Follow the notebook’s numbered Atlas setup steps: the IP rule must
allow the Colab runtime, and the URI must use a database user rather than your
Atlas website login. Setup C reports a safe diagnostic label if it fails;
share that label and numeric code only. Keep certificate verification enabled.

First read **Section 1: Read the Complete Ticket Data Model** in the notebook,
or use the [complete ticket data reference](ticket_data_reference.md). It lists
all field names, nested paths, types, value meanings, and all six supplied
records. In particular, every ticket has a `priority` field; an omitted field
in a query's projection is still present in the stored document.

Static Manim diagrams illustrate the query and update concepts in the notebook.
Optional inline video players appear after the related examples. No media upload
is needed; if a player is missing, run its titled video cell. These media cells
do not require a database connection and do not add submission requirements.

Run the SQL-to-MongoDB comparison in Section 2. Both queries ask for active
high/urgent tickets and return the same ticket ID and status. The SQL example
uses a temporary SQLite table made from these six documents, so it needs no
second account. Notice how WHERE, selected columns, and ORDER BY become a filter,
a projection, and a sort.

Then complete **Your Turn: The Crew's Work Queue**. The lighting and sanitation
crews need **active streetlight or sanitation tickets, newest first**, with each
ticket's priority displayed. Add the active-status condition and priority field
to the working starter. Medium-priority work belongs in this queue too.

Predict the ticket IDs from the six documents before running your query. Compare
the output with that prediction, and explain why ticket 1005 should be absent
even though it is a high-priority sanitation request. Continue with the worked
nested-field and array queries.

Compare the separate array conditions with `$elemMatch`. Use the actual event
objects to explain why one query can match conditions in different elements and
the other cannot.

## 2. Update, Repeat, and Read Back

Run the test-ticket setup once, then run the same `$set` update cell twice without
rerunning the setup between updates. Compare the matched and modified counts,
then inspect the saved document. Continue through the expected-state and event
examples. Run the narrowly targeted test deletion and its verification.

Complete the notebook's one explanation cell, using your results. Then run
cleanup. Later weeks supply fresh fixtures, so you do not need to retain this
database or pay for a service.

**Submit:** your saved Colab copy’s sharing link in Brightspace, with instructor viewer access, query changes, output, and short explanation.
No additional model report or Atlas screenshot is required. Chapter 10 and the
optional Day 2 reading response develop the embedding/referencing design.

**Before working:** use the [complete data reference](DATA_REFERENCE.md) for this week’s fixture and exact field names.
