# Final Lab: Teach One Database Concept in GitHub

[Open in GitHub](https://github.com/lolusername/CST4714_DB_admin/blob/main/week_15/lab_01_github_concept_artifact.md)

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lolusername/CST4714_DB_admin/blob/main/week_15/materials/notebooks/09_synthesis_review.ipynb)

Individual work, done in class today. **Hand in:** one URL in Brightspace with
one sentence naming the concept and result (slide 20).

## 1. Choose one concept and a small example

Start from the review notebook you ran through Cells 07 and 08, or use another
course exercise you completed. Pick one question:

- Why is active ticket 3 missing from the staff report? (Cells 02–03)
- Why do Cell 07's groups show `None: 1` and no Agent 203? (Cell 07)
- What did the aborted transaction leave in ticket 3? (Cells 05–06)
- Why do matching counts not prove a correct restore? (Cell 08)

## 2. Change one input or query, then explain its result

Predict first, then run your change and compare. For example:

- In Cell 05, set `TARGET_ASSIGNEE` to 201 or 202 and rerun it.
- In Cell 07, change the `$match` statuses to `ACTIVE_STATUSES + ["resolved"]`.
- In Cell 08, change a different ticket in the restored copy instead of ticket 1.

Write down your prediction and the actual output. If you explain an example you
did not run, label its result as predicted.

## 3. Put the example and explanation in one README

On GitHub, create a repository with a README, or open one you own. Select the
pencil icon on `README.md`, put code in a fenced block labeled `python` or
`sql`, use **Preview**, then **Commit changes** with a clear message (slide 19).
Follow this outline (slide 18):

    # <The question your example answers>
    One sentence naming the tool and the example.

    ## Example and result
    The few records, the query, and its output.

    ## Explanation
    What the result shows, the change you made, and one limit of the example.

## 4. Review the files before sharing

- No connection string, password, or Colab secret anywhere in the README.
- No real personal data. Keep the credit for any course material you adapt.
- Public repository: open its URL while signed out to check that it works.
  Private repository: give the instructor access.

If an account or accessibility problem prevents GitHub use, ask in class; a
Markdown file uploaded to Brightspace is an equivalent submission.

## Hand in

Submit **one public or instructor-accessible URL in Brightspace** with **one
sentence naming the concept and result**, for example: "Ticket 3 is active but
unassigned, so the staff report totals 2 while 3 tickets are active."
