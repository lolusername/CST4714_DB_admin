# Optional Extended Lab: Recover the Documents and Their Rules

[Open in GitHub](https://github.com/lolusername/CST4714_DB_admin/blob/main/week_12/reference_mongodb_recovery_extended.md)

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lolusername/CST4714_DB_admin/blob/main/week_12/materials/notebooks/05_mongodb_logical_recovery.ipynb)

A recovery check reports the correct ticket count, IDs, and date types. One
subject is still wrong. Find what those checks missed, recover that document
from the saved artifact, and distinguish its values from the collection's rules.

**Optional reference:** this longer exercise is not required in the condensed 100-minute Week 12 recovery route. Use the [current Atlas lab](lab_02_mongodb_recovery.md), which includes about 20 minutes of individual repair after guided setup. This extension adds no submission.

## 1. Restore and Repair One Ticket

Click **Open in Colab** above and save a working copy in Drive. The
[downloadable notebook](materials/notebooks/05_mongodb_logical_recovery.ipynb) also supports local Jupyter.
Run in order.

The default practice path needs no database account. Colab requires a Google
sign-in. For Atlas, follow the notebook's pause
to add the Colab runtime's temporary `/32` IP rule before entering a hidden URI.
Both paths use `cst4714_recovery_source.tickets` for the source and
`cst4714_recovery_restore.tickets` for the restored copy. Repeating the exercise resets those two practice collections.

Inspect the canonical Extended JSON file, then restore it to `cst4714_recovery_restore.tickets`.
Compare the date representation, expected IDs, and complete document values.
Choose ticket 1001 or 1004 for the supplied incorrect-migration case. In **Your
Repair**, select its saved document, run the replacement, and confirm that all
five documents match the artifact again. Rerun the repair to check that it does
not create an extra ticket. The code around your change is provided and explained.

Continue through the rule-reconstruction cells. Both paths test the unique ticket
key. Atlas also tests the server validator; local mode supplies a clearly labeled
trace for that unsupported feature. Observe what the notebook must rebuild
**separately** from the document file.

## 2. Make a Recovery Recommendation

In the notebook's final explanation, answer this practical question:

> If a colleague handed you only this JSON file, what could you recover, and what
> else would you ask for before reopening the application?

Use the incorrect-subject result to explain why count and type checks alone were
insufficient. Identify an index or validator that would be missing without the
separate reconstruction step. Explain one difference from
the PostgreSQL archive you used in Week 8. Read the supplied tool-comparison
table, but do not write a second table or five-check report.

Use the JSON file to restore the documents. Rebuild indexes and rules separately.
The notebook links the official `mongodump`/`mongorestore` guidance for database-level
recovery.

Run cleanup and remove any temporary Atlas network rule. Remove the printed
runtime-IP output before submission. Keep the synthetic data and query outputs.

**If assigned separately, submit:** a shared, viewable Colab notebook link in Brightspace, with outputs and your recovery recommendation. Do not submit an `.ipynb` attachment.
