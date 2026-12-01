# Final Cloud Database Project

## Purpose

Design, build, query, and document one small cloud database system. The project
is beginner-friendly and is graded on database decisions, working queries, and
operational reasoning, not on building a polished web application.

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

## Beginner-Friendly Ideas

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

Do not build a full social network, e-commerce platform, learning management
system, multi-tenant SaaS product, or anything that depends on paid cloud
features.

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

GitHub is encouraged for weekly practice and portfolio work, but a public
GitHub repository is not required for the final project.

Submit one package containing your runnable code/notebook, its small seed dataset
(embedded or in a file), and the project guide as `README.md` or Markdown cells
inside the notebook. The code must contain the model/setup and four required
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
| 15 | submit the package and present the project |

Checkpoints are practice toward this assignment, not additional deliverables with
different requirements.

## Rubric: 100 Points

| Area | Points | What strong work shows |
|---|---:|---|
| Data model | 25 | structure matches the workload; relationships or document boundaries are coherent; integrity choices are explicit |
| Meaningful queries | 20 | four correct queries answer real questions and include aggregation and an administrative question |
| Operations and reliability | 20 | index, access, recovery, verification, and tradeoff decisions are specific and technically plausible |
| Seed data and reproducibility | 15 | data is realistic; files or approved access allow verification; secrets are absent |
| Written explanation | 10 | decisions use project results and acknowledge tradeoffs |
| Presentation | 10 | demonstration is focused, understandable, and technically accurate |
