# Lab: Can We Recover a Working Database?

[Open in GitHub](https://github.com/lolusername/CST4714_DB_admin/blob/main/week_08/lab_01_backup_restore.md)

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lolusername/CST4714_DB_admin/blob/main/week_08/materials/notebooks/03_postgres_backup_restore.ipynb)

A backup file exists. Can it actually recreate the database's records and rules?
Restore it somewhere separate and test the result.

Work individually in class. Submit your saved Colab copy’s sharing link, with output and writing; give the instructor viewer access.

## 1. Perform the Restore

Click **Open in Colab** above and save a working copy in Drive. The
[downloadable notebook](materials/notebooks/03_postgres_backup_restore.ipynb) also supports local Jupyter.
Run it in order. In Colab it starts PostgreSQL and uses two local databases,
`cst4714_recovery_source` and `cst4714_recovery_restore`. Local Jupyter uses an already-running,
disposable local PostgreSQL server. No Supabase password is needed.

The notebook supplies a small three-table recovery fixture, creates a custom-format
`pg_dump` archive, and restores to a **different** database. Inspect the source and
restored results. The expected invalid-status insert should fail: that is a test
that the restored database still enforces the rule.

In **Your Check: Compare One Known Ticket**, run the supplied example for ticket
1001, then adapt it to ticket 1002 or 1003. Compare the subject, status, and
requester with that ticket's original `INSERT`, as well as between source and
restore. Row counts alone would not catch a changed subject or a swapped
requester. You may extend the query to test another meaningful property instead.

## 2. Explain What the Checks Establish

Replace the notebook's recovery-record prompts with a short account of the
restore: where you restored, what the supplied checks showed, what your extra
check showed, and one thing still untested. Explain which connection would change
if the source were Supabase rather than the temporary local service.

Keep the actual output with your explanation, then run the final cleanup cell.
It removes the practice databases and artifact folder. In Colab it also stops
the PostgreSQL service, so finish any other database work in that runtime first.
Do not write a
second report or reproduce the output as screenshots.

**Submit:** your saved Colab copy’s sharing link in Brightspace, with instructor viewer access. The archive is a runtime practice artifact;
you do not need to upload it with the assignment.

**Before working:** use the [complete data reference](DATA_REFERENCE.md) for this week’s fixture and exact field names.
