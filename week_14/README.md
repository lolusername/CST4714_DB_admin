# Week 14: Polyglot Incident Response and Final Project Clinic

## The Week's Question

When PostgreSQL and MongoDB disagree, how do we identify the authoritative fact,
trace propagation, repair safely, and verify more than one record?

## What You Will Be Able to Do

- identify the authoritative owner of a duplicated fact;
- trace an operation through commit, event, consumer, and projection records;
- distinguish dual-write, outbox, retry, idempotency, and reconciliation concerns;
- write a concise incident update; and
- audit final-project operations work against the canonical rubric.

## Before Class: Assigned Reading

Use [Chapter 14: Multiple Databases Multiply Options and Obligations](../Operating_Cloud_Databases.pdf).

- **Before Day 1:** open the [final project](../week_12/materials/assignments/final_project.md) ([PDF](../week_12/materials/assignments/final_project.pdf)) and its rubric. Read Chapter 14 through the outbox and transaction example.
- **Before Day 2:** read the delivery, version-guard, and reconciliation examples. Review **Identity and Access Cross the Boundary Too**, **Backup and Restore Need an Order**, and **A One-Database Design Is Often the Stronger Decision** for the project clinic.

Bring one point you want clarified. Reading supports the in-class work; it does
not add a separate reading report. Optional textbook practice
unless the weekly lab assigns it.

## Atlas Setup: Reuse Your Week 13 Free Cluster

Use the Free cluster and database user from Week 13. If you did not finish
Week 13, follow the Atlas preparation in
[Week 13](../week_13/README.md#before-the-single-class) (a Free cluster and a
database user with `readWrite` on `cst4714_week13`) before class. The notebook
defaults to `DATABASE_NAME = "cst4714_week13"`; change that value if your
existing user has `readWrite` permission on a different practice database. Do
not create a paid cluster or change the final-project requirements.

Run these four steps at the start of the Day 1 notebook block, in the same Colab
runtime you use in class, and again at the start of Day 2.

1. Save your own Colab copy, or reopen the copy you saved. Run Setup A to install PyMongo and load the supplied helpers.
2. Run Setup B. Add its **runtime IPv4 address with `/32`** to your Atlas project's IP access list, preferably as a temporary entry. The laptop's current IP is not the Colab runtime's IP.
3. Wait until that rule is Active. Run Setup C using your existing `MONGODB_URI` Colab secret or the hidden Drivers-URI prompt. A new Colab copy needs **Notebook access** turned on for the `MONGODB_URI` secret (key icon → Secrets); otherwise use the hidden prompt. Use the database user's login, not your Atlas website login.
4. Require the success message and the four practice collection names before continuing. Setup checks the connection and database access; a ping alone does not establish write permission.

The notebook creates a random `w14_...` prefix and uses only its four named
collections. Week 13 data and final-project collections are separate. Within
one runtime, setup retries keep the same prefix; do not rename it. The core
queries remain visible; helper code is collapsed under its heading. If setup
fails, follow the notebook's safe error label and stop the database exercises
until the connection is repaired. There is no automatic local substitute for
the required Atlas work.

A new Colab runtime gets a new IP address and new collection names. At the
start of Day 2, or after any runtime restart, run Setup A, run Setup B and add
its new runtime IPv4 address with `/32` in Atlas, wait until the rule is Active,
run Setup C, then rerun Cells 01–04 before Cell 05. Cells 01–04 rebuild the
same starting documents. The earlier run's collections stay in Atlas under their
old prefix; leave them for now (the optional cleanup only removes the current
run's four collections).

## Class Materials

- [Week 14 student deck](week_14_polyglot_incident.pptx)
- [Week 14 PDF handout](week_14_polyglot_incident.pdf)
- [Week 14 transcript](week_14_polyglot_incident_transcript.md)
- [Guided incident notebook](materials/notebooks/08_polyglot_incident.ipynb), using PyMongo to read and write real MongoDB Atlas Free collections
- [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lolusername/CST4714_DB_admin/blob/main/week_14/materials/notebooks/08_polyglot_incident.ipynb) for Lab 1; save a working copy in Drive.

<!-- videos:start -->
## Videos

Short silent animations with captions (3 for this week). Each has a subtitle file; see [all Week 14 videos](videos/README.md).

- [Polyglot persistence: one owner per fact](videos/01_one_owner_per_fact.mp4) (1:30): Two healthy databases can still show two different ticket statuses. Naming one authoritative owner for each fact tells you which copy is derived, how it is refreshed, and which direction a repair must go.
- [Keeping two databases consistent: outbox and version guard](videos/02_outbox_and_versions.mp4) (1:42): A dual write can commit in PostgreSQL and fail in MongoDB. A transactional outbox records the change and its event together, and a version-checked consumer ignores duplicate and late deliveries.
- [Triage a cross-database incident](videos/03_incident_triage.mp4) (1:24): Follow ticket 1008 from commit to event to consumer to projection, find where progress stopped, and repair in the owner's direction. Then check more than one record, because equal counts can hide missing, extra, and wrong values.

<!-- videos:end -->

## Day 1: Final Project Walkthrough, Then Transactions

**First 50 minutes: the [final project](../week_12/materials/assignments/final_project.md) ([PDF](../week_12/materials/assignments/final_project.pdf)).** Follow slides **1–13**
with the assignment open. Review the platform choices, small data model, seed
data, four queries, operational decisions, recovery plan, package, demonstration,
and 100-point rubric. Students may create realistic sample records or use a
small public dataset with its source cited. One platform is a complete project
path. The project is due **Tuesday, December 22, 2026**; presentation slots come from Brightspace.

| Minutes | Work | Slides |
|---|---|---|
| 0–5 | Purpose and what the project demonstrates | 1–2 |
| 5–12 | Platform, workload, scope, and seed data | 3–5 |
| 12–22 | Model and four useful queries | 6–7 |
| 22–34 | Index, access, logical recovery, and reliability | 8–9 |
| 34–43 | One organized package and the 5–7 minute demonstration | 10–11 |
| 43–50 | Rubric, questions, and the next project task | 12–13 |
| 50–65 | Authoritative status, a derived copy, and the outbox | 14–19 |
| 65–75 | Setup A–C and Cell 01: connect to Atlas and inspect the practice documents | 20 |
| 75–95 | Cells 02–04: real transaction rollback and committed updates | 21–23 |
| 95–100 | Explain what committed and what has not yet been delivered | 23 |

Read the [complete data reference](DATA_REFERENCE.md) before running the notebook.
The supplied incident describes PostgreSQL and MongoDB. The executable lesson
uses **real MongoDB Atlas Free** for four collections: authoritative tickets,
outbox events, a resident projection, and a separate rebuild candidate. PyMongo
sends the transactions and queries from Colab to Atlas. This exercise uses one
Atlas cluster; it does not establish a live PostgreSQL-to-MongoDB integration.
Local Jupyter can run the same Atlas connection.

## Day 2: Delivery, Incident Lab, and Project Clinic

| Minutes | Work | Slides |
|---|---|---|
| 0–10 | Reconnect in the new runtime: new runtime IP, Setup A–C, Cells 01–04 | 24 |
| 10–40 | Duplicate and delayed events, the version guard, incident evidence, and reconciliation; guided Cells 05–07 | 24–35 |
| 40–60 | Individual [incident lab](lab_01_polyglot_incident.md): change the delivery order, compare the broken and repaired runs, and write the response | 36–37 |
| 60–95 | Final-project operations clinic in the existing project package | 38–44 |
| 95–100 | One verified result, one remaining risk, and the next action | 45 |

For the incident lab, submit **one Brightspace text update** that includes the
broken and repaired results. The notebook is working material; no notebook
attachment or Colab-link submission is required for this lab. Follow the lab
page for the response contents.

For the clinic, use the [same final-project assignment and rubric](../week_12/materials/assignments/final_project.md).
Work individually on the highest-risk unfinished area: model, query, index,
access, backup/restore, verification, reliability, or reproducibility. Keep the
checkpoint inside your existing project package. It adds no separate Week 14
project submission.

## When to Show the Videos

All three videos are embedded on **slide 46**. In desktop PowerPoint, jump to
that slide, play the relevant thumbnail, then return to the next lesson slide.
The PDF and GitHub previews show still images. The MP4 links above also open the
videos separately.

| Lesson moment | Video | Return to |
|---|---|---|
| Day 1, after slide 15: who owns the status? | One owner per fact, 1:30 | Slide 16 |
| Day 1, after slide 19: what commits together? | Outbox and version guard, 1:42; the version guard previews Day 2 | Slide 20 |
| Day 2, after slide 31: where did progress stop? | Triage a cross-database incident, 1:24 | Slide 32 |

Use these clips within the explanation blocks above. If discussion runs long,
keep the worked example and offer the corresponding clip for review.

## Optional industry extension: Coordinating versions across writers

This activity is optional, ungraded, and does not add a submission.

The required lab uses complete-state events for one ticket. Now imagine version
17 says "add one item" and version 18 says "add two items." If 18 arrives first,
explain why ignoring 17 loses an effect even with a monotonic version guard.
Propose an ordered replay or reconciliation strategy and a missing-version alert.
The atomic update runs on Atlas. This short exercise does not implement a production relay, queue, or consumer service.

## Industry/Career Connection — Netflix: changes and snapshots must agree

Netflix's 2019 DBLog account explains propagating committed database changes and combining log processing with chunks of a table dump. Keeping downstream stores current requires controlling the interaction between past snapshot rows and newer changes. We use small Atlas collections to execute transactions, version checks, and reconciliation; the cross-engine architecture remains the discussion case. A platform engineer should identify the authoritative source, replay behavior, and reconciliation evidence before calling a derived view repaired.

Read the [company's own account](https://netflixtechblog.com/dblog-a-generic-change-data-capture-framework-69351fb9099b).

## Notebook route and data

Read the [complete data reference](DATA_REFERENCE.md) before the first query. Notebook code cells now have stable numbered titles. Expand setup code when you want its mechanics; keep student changes and query results visible. The [static illustration and editable Manim source](illustrations/README.md) show the lesson's actual record relationships. Embedded PowerPoint videos and separate subtitle files remain available; the PDF and GitHub previews show still images.

## End-of-Week Self-Check

For every fact duplicated across systems, name its owner, propagation direction,
acceptable lag, reconciliation check, and recovery order.

## Reuse

See the [licenses](materials/LICENSE.md) and [source attributions](materials/ATTRIBUTIONS.md). External resources retain their own terms.
