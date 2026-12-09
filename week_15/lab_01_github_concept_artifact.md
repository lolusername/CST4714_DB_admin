# Final Lab: Teach One Database Concept in GitHub

[Open in GitHub](https://github.com/lolusername/CST4714_DB_admin/blob/main/week_15/lab_01_github_concept_artifact.md)

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lolusername/CST4714_DB_admin/blob/main/week_15/materials/notebooks/09_synthesis_review.ipynb)

## What you turn in

In **Brightspace**, in the Week 15 lab, submit two things:

1. **The link to your GitHub README**, for example `https://github.com/your-username/week15-concept`
2. **One sentence** saying what you changed and what happened.

No GitHub account, or stuck? Paste your finished README text into the
Brightspace submission box instead. That counts.

## Step 1. Change one thing in the notebook · 10 minutes

In your notebook, pick **one** of these changes and rerun that cell:

- **Cell 05:** change `TARGET_ASSIGNEE = 203` to `201` or `202`.
- **Cell 07:** change `ACTIVE_STATUSES` inside `$match` to `ACTIVE_STATUSES + ["resolved"]`.
- **Cell 08:** in `restored.update_one(...)`, change `{"ticket_id": 1}` to `{"ticket_id": 4}`.

Before you run it, write down what you think will happen. After you run it,
copy the output.

## Step 2. Make the README · 15 minutes

1. Go to <https://github.com/new>. Name the repository `week15-concept`, choose
   **Public**, check **Add a README file**, and select **Create repository**.
2. Select the pencil icon on `README.md`. Delete what is there, paste this
   template, and fill in every bracket:

````markdown
# What happens when I change [the thing you changed]?

I used the Week 15 MongoDB Atlas notebook: four tickets and three staff members.

## What I changed
[The line before and after your change.]

## What I predicted
[One sentence.]

## What happened
```
[Paste the output.]
```

## Why
[Two or three sentences explaining the result.]
````

3. Select **Commit changes**.
4. Copy the page link from your browser's address bar.

## Step 3. Turn it in · 5 minutes

Check that the README has no password or connection string. Then submit the
link and your one sentence in Brightspace.
