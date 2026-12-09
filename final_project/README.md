# Final Cloud Database Project

**[Download this page as a PDF](final_project.pdf).** The project is due
**Tuesday, December 22, 2026**. The submission link and presentation slots are in Brightspace.

## At a Glance

- **What it is:** one small cloud database system that you design, build,
  query, and explain. This is individual work.
- **Weight:** 40% of your course grade, scored out of 100 points with the
  [rubric](#rubric-100-points) at the end of this page.
- **Platform:** Supabase PostgreSQL, MongoDB Atlas, or both only when each
  platform has one clear job. Free tiers only.
- **What you submit:** your project in Brightspace, in **any format the
  instructor can open**: a Colab link, a GitHub repository link, a .zip file, a
  script file, or another URL. **A ZIP is not required.** It needs runnable code
  or a notebook (the model/setup and at least four queries), a small seed
  dataset, and one project guide of normally 400-600 words.
- **What you present:** one 5-7 minute demonstration in your assigned slot
  during the Week 15 or final-examination meetings.
- **Due:** Tuesday, December 22, 2026, submitted in Brightspace.
- **Not part of the project:** weekly labs, the Week 14 incident response, and
  the checkpoints below are classwork. They add no extra project deliverables.

## Purpose

Design, build, query, and document one small cloud database system. The project
is graded on database decisions, working queries, and operational reasoning.
A web application is optional.

This is an individual project.

## Choose One Platform Path

### PostgreSQL with Supabase

Use this path when your data has stable entities, relationships, integrity rules,
SQL reporting needs, or row-level access concerns.

### MongoDB with Atlas

Use this path when your workload benefits from nested documents, flexible fields,
changing event details, document-oriented access patterns, or aggregation
pipelines.

### Both Platforms

Use both only when each system has one clear responsibility. For example,
PostgreSQL might own authoritative users and tickets while MongoDB stores flexible
event details. The split must solve a real modeling or operational problem. More
technology does not automatically earn more credit.

## Project Ideas

- campus club event tracker;
- small inventory and restock tracker;
- tutoring or appointment scheduler;
- support ticket tracker;
- course resource library;
- book lending tracker;
- personal expense tracker;
- cybersecurity finding tracker; or
- another small scenario approved by the instructor.

## Keep the Scope Small

- PostgreSQL path: 3-5 related tables.
- MongoDB path: 2-4 collections.
- Two-platform path: the smallest defensible split, with one source of truth for
  each kind of record.
- At least 20 realistic records total for a single-platform project, or at least
  10 records in each platform for a two-platform project.

### Where Your Seed Data Can Come From

You may create realistic sample records yourself or use a small public dataset.
For a public dataset, cite its source in your project guide. For records you
create, identify them as synthetic sample data. Choose values that let your
queries demonstrate useful results, such as different statuses, categories,
dates, or relationships. The record minimum above applies to either option.

Choose one focused workflow that fits these limits and runs entirely on free
cloud features. For example, track club event registrations or inventory
restocking rather than an entire organization’s software system.

## Required Project Work

### Data Model

- PostgreSQL: tables, columns and types, primary keys, foreign keys, integrity
  constraints, and at least one justified index.
- MongoDB: collections, representative documents, an embedding or referencing
  decision, optional validation where useful, and at least one justified index.
- Both: a diagram or explanation of what each platform owns, how identifiers
  cross the boundary, and why the split is worth its operational cost.

### Queries

Provide at least four meaningful queries that answer realistic questions. At
least one must summarize or aggregate data, and at least one must support an
operational or administrative question.

### Operations

Provide:

- one index decision tied to a real query or workload;
- one access-control or permission concern and your response;
- one logical backup and restore plan that works with your platform's free tier;
- one restore verification checklist; and
- one reliability limitation or tradeoff.

Use a logical recovery route that works without paid backup features. Use
platform-appropriate tools such as
[mongodump/mongorestore](https://www.mongodb.com/docs/database-tools/mongodump/),
[mongoexport/mongoimport](https://www.mongodb.com/docs/database-tools/mongoexport/),
[pg_dump](https://www.postgresql.org/docs/current/backup-dump.html), or an
instructor-approved equivalent.

Explain the scope of your chosen route. A JSON/CSV export preserves selected
records; keep the model and index definitions separately so you can recreate
them. It does not constitute a complete backup of a deployment.

### Written Explanation

Write one concise project guide, normally 400-600 words excluding code and
output. Explain the purpose, platform choice, model, useful query results,
administrative decisions, recovery procedure, and one tradeoff. Use results
from your own project rather than a generic product comparison. This same guide
serves as your operations runbook; do not write two overlapping reports.

### Presentation

Prepare a 5-7 minute demonstration that shows the system's purpose, model, one
query, one operational decision, and one lesson learned. You may present directly
from your notebook or code and results. A separate slide deck is optional.
Keep a saved-output fallback, and do not show live credentials.

The instructor will post individual presentation slots in Brightspace across the
available Week 15 and final-examination meetings. Follow your assigned slot;
presentations for the whole section need not fit into Week 15's second meeting.
Only one demonstration is required.

## Submission

Submit your project in Brightspace in **whichever format is easiest for you**.
Any one of these works, and you may upload more than one file:

- a **Colab notebook link** (choose **Share** and give the instructor viewer access);
- a **GitHub repository link** (public, or private with the instructor added);
- a **.zip file**;
- a **script file**, such as `.sql` or `.py`, with its seed data; or
- **another URL** the instructor can open.

A ZIP is not required, and a public GitHub repository is not required. Whatever
you submit must contain your runnable code or notebook, its small seed dataset
(embedded or in a file), and the project guide as a README, notebook text cells,
or a separate document. The code must contain the model/setup and four required
queries. The guide includes the operational decisions and recovery steps.

You do not need separate schema, seed, query, explanation, and runbook documents
when a clearly organized notebook or script already contains them. Include a
separate presentation only if you chose to make one.

Use reproducible files as the default verification path; instructor access is an
alternative only when specifically arranged:

- reproducible local or cloud-safe files that let the instructor rebuild and
  inspect the work; or
- time-limited, read-only instructor access to the relevant cloud project.

For Atlas, add the instructor to the Atlas project only if the instructor has
provided an account and requested that review method. For Supabase Free, use the
reproducible-files path: a read-only Dashboard invitation requires a paid plan
and is not required for this course. Do not share your administrator password or
service-role key. Any alternative database access must be specifically arranged
by the instructor. Follow the course-specific review instructions in Brightspace.

## Checkpoints

| Week | Checkpoint |
|---:|---|
| 12 | choose a platform and scenario; write a one-paragraph workload statement |
| 13 | create the model, load seed data, and run the first two queries |
| 14 | add index, access, recovery, and reliability work; review the rubric and address the highest-risk unfinished area |
| 15 | present in your assigned slot and submit your project in any format, due Tuesday, December 22 |

Checkpoints are practice toward this assignment, not additional deliverables with
different requirements.

## Before You Submit: Checklist

Every item below comes from the requirements on this page.

- [ ] One platform path within the scope limits: 3-5 related tables, 2-4
  collections, or the smallest defensible two-platform split.
- [ ] At least 20 realistic records (at least 10 in each platform for a
  two-platform project), labeled as synthetic sample data or with the public
  dataset's source cited.
- [ ] The full data model for your path, as listed under **Data Model**.
- [ ] At least one index, justified by a real query or workload.
- [ ] At least four meaningful queries with their results, including one that
  summarizes or aggregates data and one that answers an operational or
  administrative question.
- [ ] One access-control or permission concern and your response.
- [ ] One logical backup and restore plan that works on your free tier, with the
  scope of that route explained.
- [ ] One restore verification checklist.
- [ ] One reliability limitation or tradeoff.
- [ ] One project guide, normally 400-600 words excluding code and output, that
  covers purpose, platform choice, model, query results, administrative
  decisions, recovery procedure, and one tradeoff.
- [ ] No passwords, connection strings, API keys, or service-role keys anywhere
  in what you submit.
- [ ] Files that let the instructor rebuild and inspect the work, unless
  instructor access was specifically arranged.
- [ ] A 5-7 minute demonstration with a saved-output fallback.
- [ ] Submitted in Brightspace in any format the instructor can open: a Colab
  link, GitHub link, .zip, script, or other URL.

## Rubric: 100 Points

| Area | Points | What strong work shows |
|---|---:|---|
| Data model | 25 | structure matches the workload; relationships or document boundaries are coherent; integrity choices are explicit |
| Meaningful queries | 20 | four correct queries answer real questions and include aggregation and an administrative question |
| Operations and reliability | 20 | index, access, recovery, verification, and tradeoff decisions are specific and technically plausible |
| Seed data and reproducibility | 15 | data is realistic; files or approved access allow verification; secrets are absent |
| Written explanation | 10 | decisions use project results and acknowledge tradeoffs |
| Presentation | 10 | demonstration is focused, understandable, and technically accurate |

### How Each Area Is Scored

Each area is scored on the evidence in your submission and your demonstration.

**Data model (25 points).** Full credit: the structure fits your workload and
records; every model element for your path is present; relationships or
document boundaries make sense; integrity choices are stated; at least one
index is justified by a real query. Credit is reduced when a required element is
missing, the structure does not fit the workload, or a choice is not explained.

**Meaningful queries (20 points).** Full credit: at least four correct queries
answer realistic questions and show their results, including one aggregation
or summary and one operational or administrative question. Credit is reduced
when there are fewer than four queries, a query fails or returns wrong results,
results are not shown, or the aggregation or administrative query is missing.

**Operations and reliability (20 points).** Full credit: all five operational
items (index decision, access concern and response, logical backup and restore
plan, restore verification checklist, and reliability tradeoff) are specific to
your project and technically plausible. Credit is reduced when an item is
missing, is generic enough to describe any project, depends on paid features,
or presents a plan as tested when it was not.

**Seed data and reproducibility (15 points).** Full credit: enough realistic,
varied records; the data source is identified; the instructor can rebuild and
inspect the work from your files or specifically arranged access; no secrets
appear. Credit is reduced when records are too few or unrealistic, the source is
not identified, the work cannot be rebuilt, or the submission exposes a password,
connection string, or key.

**Written explanation (10 points).** Full credit: one guide explains purpose,
platform choice, model, query results, administrative decisions, recovery
procedure, and one tradeoff, using your own project's results. Credit is reduced
when topics are missing, the guide is a generic product comparison, or the
explanation is split across overlapping reports.

**Presentation (10 points).** Full credit: a focused 5-7 minute demonstration
of purpose, model, one query, one operational decision, and one lesson learned
that is technically accurate, uses a saved-output fallback when needed, and
shows no live credentials. Credit is reduced when a required element is missing,
the demonstration is much shorter or longer than 5-7 minutes, a statement is
inaccurate, or a credential is shown.
