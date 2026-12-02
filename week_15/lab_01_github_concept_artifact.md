# Final Lab: Teach One Database Concept in GitHub

[Open in GitHub](https://github.com/lolusername/CST4714_DB_admin/blob/main/week_15/lab_01_github_concept_artifact.md)

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lolusername/CST4714_DB_admin/blob/main/week_15/materials/notebooks/09_synthesis_review.ipynb)

## Purpose

Teach one course concept through a small example another beginner can understand.
One `README.md` containing code and explanation is enough. A separate script or
notebook is optional, and you do not need to build an application.

This is individual work completed in class. Submit one URL.

## 1. Develop One Example

The review notebook uses your existing Atlas Free cluster, three isolated
collections, and Setup A–C before its queries. Its SQL blocks are reference
examples; its Python cells execute MongoDB operations.

Use the [review notebook](materials/notebooks/09_synthesis_review.ipynb) for a starting
example, or choose another concept from work you completed in the course. For
example:

- why a left join keeps a staff member with zero matching tickets;
- what rollback does after a failed change;
- why a document grouping and a staff report include different records; or
- why matching row counts do not prove a correct restore.

Make one small change to the example's records or query. Predict its result,
run it if your example is executable, and explain what happened in your own
words. Keep the example small enough that a reader can check it by following the
data. A carefully reasoned static guide is also valid: label its result as
predicted rather than claiming an execution you did not perform.

## 2. Publish One Concept Guide

On GitHub, choose **New repository**, give the project a descriptive name, and
add a README. You may keep the repository private and give the instructor access.
Use **Add file > Create new file**, or the pencil icon on the README, to edit
online. Put code inside a fenced block labeled `sql`, `python`, `javascript`, or
`json` as appropriate, preview it, and commit the change with a meaningful message.
No terminal or local Git installation is required.

You may instead use a clearly named folder in a repository you own. In the README,
include the question, a code example with the few records it needs, the result,
and an explanation of why that result follows. State the required tool or
environment, safe run order and cleanup, and one limit of the example. These
can be short paragraphs, not separate files or a long report.

For this assignment, credit the course and external sources you adapt so a reader
can trace your work. Credit is optional for general reuse of the author’s CC0
materials. Follow third-party license notices and use synthetic or appropriately
licensed data.

Another beginner should be able to understand what one output demonstrates. Do not
publish an answer key, a copied vendor lesson, or a full final-project repository
unless you independently choose to make your project public.

Before sharing, inspect the files and any saved output for credentials or real
personal data. Check that any change or cleanup affects only the example's
disposable data. For a public repository, open the URL while signed out. For a
private repository, grant the instructor access. A local Markdown/code file is
an equivalent private submission if an account or accessibility barrier prevents
GitHub use; contact the instructor in class rather than create another assignment.

## Submit One Thing

Submit the project URL in Brightspace. In the submission comment, write one
sentence naming the concept and result. No group or partner submission is
permitted.
