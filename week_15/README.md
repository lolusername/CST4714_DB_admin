# Week 15: Synthesis, Portfolio Writing, and Final Presentations

## The Week's Question

How do you explain database skill through a safe demonstration, reproducible
project, and specific interview story?

## What You Will Be Able to Do

- review a system through its model, queries, access, performance, and recovery;
- present a final project without exposing credentials;
- change one input in the review notebook and explain what happened;
- write a resume bullet and STAR-R interview story from work completed in class; and
- identify one next skill without overstating production experience.

## Before Class: Assigned Reading

Use [Chapter 15: Professional Communication Makes Technical Skill Visible](../Operating_Cloud_Databases.pdf).

- **Before Day 1:** read the system review, worked SQL explanation, and portfolio-concept sections. They prepare you for today's lab: change one line in the review notebook and explain the result.
- **Before Day 2:** read the demonstration and interview sections. Choose an explanation that accurately describes your own completed work.

Bring one point you want clarified. Reading supports the in-class work; it does
not add a separate reading report. Textbook practice is optional unless the
weekly lab assigns it.

## Class Materials

- [Canonical final project](../final_project/README.md) ([PDF with rubric](../final_project/final_project.pdf)) — due **Tuesday, December 22, 2026**
- [Week 15 student deck](week_15_synthesis_careers.pptx)
- [Week 15 PDF handout](week_15_synthesis_careers.pdf)
- [Week 15 transcript](week_15_synthesis_careers_transcript.md)
- [Review notebook: Four Tickets, Two Different Totals](materials/notebooks/09_synthesis_review.ipynb)
- [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lolusername/CST4714_DB_admin/blob/main/week_15/materials/notebooks/09_synthesis_review.ipynb) for the review and today's lab; save a working copy in Drive.

Click **Open in Colab** above, or download the notebook for local Jupyter.
Use your existing **MongoDB Atlas Free cluster** from Weeks 13–14. Colab runs
Python and PyMongo; the queries, transactions and restore target use real Atlas
collections. SQL examples are included as reference. Run Setup A–C before
Cell 01: install the driver, allow the current runtime IPv4 `/32` in Atlas,
wait for its rule to become Active, then connect with your permitted
`MONGODB_URI` Colab Secret or the hidden URI prompt. The database user needs
`readWrite` on the selected database. Setup displays the three practice collections `w15_staff`, `w15_tickets` and `w15_restored`. A new runtime reconnects to the same collections. Cell 01 resets their practice data.

<!-- videos:start -->
## Videos

Short silent animations with captions (3 for this week). Each has a subtitle file; see [all Week 15 videos](videos/README.md).

- [SQL reference: four tickets, two totals](videos/01_four_tickets_two_totals.mp4) (1:32): This SQL comparison explains why three active tickets and staff counts totaling two can both be correct. Trace the LEFT JOIN and its counting conditions, then compare the populations with the required Atlas notebook.
- [From lab evidence to a portfolio bullet](videos/02_evidence_to_bullet.mp4) (1:11): Use the Atlas review query, its zero-inclusive counts, and an assignment transaction that is read back and aborted to write a portfolio bullet and a STAR-R story. Name the classroom environment and the results you observed.
- [Presenting a technical decision](videos/03_presenting_a_decision.mp4) (1:19): Answer "why did you add that index?" with decision, result, and tradeoff, reason through "PostgreSQL or MongoDB?" from stated assumptions, and plan a demonstration with a safe, non-live fallback.

<!-- videos:end -->

## Day 1: Integrated Review and Lab

Use **slides 1-20** alongside the review notebook and today's lab.

We start with four tickets and a dashboard whose staff counts do not equal its
backlog. In the review notebook, we compare an Atlas ticket query with a
zero-inclusive staff aggregation, test an assignment and transaction rollback,
and restore a document file into a separate Atlas collection. A comparison
then shows why the right document count can conceal a wrong value. SQL reference
examples connect these results to earlier relational work. Reuse one existing
Free cluster; no additional cloud platform is needed.

Complete the [Week 15 Lab: Explain one change in the ticket reports](lab_01_github_concept_artifact.md).

**Turn in one link** in Brightspace — your Colab notebook link **or** your GitHub README link —
and **one sentence** saying what you changed and what happened. Either link counts.

## Day 2: Show What Your Project Does

Use **slides 21–28**. On slide 22, practice explaining a result to the person who will act on it. Slides 23–26 show how to use a result in a short professional explanation and answer a follow-up question. Slide 29 contains the three captioned videos for both days.

**[Lab 2 — Rehearse a six-minute database demonstration](lab_02_demo_rehearsal.md).** Bring your project, one query you can explain, and a saved result. Rehearse the demonstration, practice switching to that result if the connection fails, and write two sentences about a decision and its evidence. Keep the notes with your project.

Check Brightspace for your assigned presentation slot. If you present today, give the [required 5–7 minute demonstration](../final_project/README.md) once at that slot. If your slot is later, today is rehearsal. Slots can span Week 15 and final-examination meetings. Day 2 adds no separate submission.

The [writing example](materials/assessments/critical_writing.md) shows how to explain what one result establishes and what you still need to test.

## Optional Industry Extension: Sixty-Second Interview Recording

This activity is optional, ungraded, and does not add a submission.

Record or write a sixty-second answer to: "Tell me about a database problem you
investigated." Use situation, your task, one technical action, observable result,
and reflection. Name one query, plan, policy test, restore check, or incident
result. Listen or reread once and remove unsupported claims such as
"production scale," "zero downtime," or "fully secure" unless your work
actually establishes them.

## Industry/Career Connection — Cloudflare: explain an incident with evidence

Cloudflare's published account of its July 2019 outage separates observed impact, the deployed rule, its expensive behavior, mitigation, and corrective work. The case concerns a web-security incident. Use its evidence structure when explaining your own query or restore investigation: show the input, observation, action, and limit. In a portfolio or interview, describe only work you actually performed; a four-ticket classroom result is useful evidence without being called production-scale experience.

Read the [company's own account](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/).

## Notebook route and data

Read the [complete data reference](DATA_REFERENCE.md) before the first query. Notebook code cells now have stable numbered titles. Expand setup code when you want its mechanics; keep student changes and query results visible. The [static illustration and editable Manim source](illustrations/README.md) show the lesson's actual record relationships. Embedded PowerPoint videos and separate subtitle files remain available; the PDF and GitHub previews show still images.

## Final Self-Check

You should be able to answer:

1. What did you build or investigate?
2. Which result shows it worked?
3. Which failure or bad state did you consider?
4. Which tradeoff did you accept?
5. What would you inspect next in production?

## Reuse

See the [licenses](materials/LICENSE.md) and [source attributions](materials/ATTRIBUTIONS.md). External resources retain their own terms.
