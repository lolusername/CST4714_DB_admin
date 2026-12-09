# Week 15 Lab: Explain One Change in the Ticket Reports

[Open in Colab](https://colab.research.google.com/github/lolusername/CST4714_DB_admin/blob/main/week_15/materials/notebooks/09_synthesis_review.ipynb)

**One class, one lab, one submission.** Work individually. The instructor
demonstrates Cells 01–08; you change one line, rerun that cell, and write a
short explanation under it. You submit your saved Colab link, the same way as
in Weeks 10–13.

## Your one-line change

Work in the notebook you already have open; you do not need to reconnect. Pick
**one** change and rerun that cell. Before you run it, predict what will happen.

- **Cell 05:** change `TARGET_ASSIGNEE = 203` to `201` or `202`.
- **Cell 07:** change `ACTIVE_STATUSES` inside `$match` to `ACTIVE_STATUSES + ["resolved"]`.
- **Cell 08:** in `restored.update_one(...)`, change `"resolved"` to `"in_progress"`.

## Explain what you found

Under the cell you changed, select **+ Text** and write 3–4 sentences, like
the concept guide on slide 18:

- **What I changed:** the line before and after.
- **What I predicted:** one sentence.
- **What happened:** the part of the output that matters.
- **Why:** one or two sentences explaining the result.

## Submit your saved Colab link

If this notebook is not in your Drive yet, choose **File → Save a copy in
Drive** now; the copy keeps your output and explanation. In that copy, give the
instructor viewer access through **Share**, then paste its URL into Brightspace
with one sentence saying what you changed and what happened. Check that no
password or connection string appears in the notebook.

**Optional:** for your portfolio, put the same explanation in a GitHub README
(slides 18–19). If you already made a GitHub README today, you may submit that
link instead.
