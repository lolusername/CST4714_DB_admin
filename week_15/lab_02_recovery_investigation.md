# Lab 2 · Who got the wrong ticket? (25 minutes)

Dispatch can see every active ticket after a restore. A supervisor still thinks one agent got someone else’s job. Find the ticket, correct its owner, and show the supervisor how you know the repair worked.

[Open the lab in Colab](https://colab.research.google.com/github/lolusername/CST4714_DB_admin/blob/main/week_15/materials/notebooks/11_recovery_investigation.ipynb). Work individually. If Atlas is ready, save a Drive copy and complete setup A before the timer starts. If you’re waiting on a connection, use the table below for the same exercise.

| Ticket ID | Status in both copies | Owner in saved backup | Owner after restore |
|---:|---|---:|---:|
| 1 | open | 201 | 201 |
| 2 | resolved | 201 | 201 |
| 3 | new | unassigned | unassigned |
| 4 | open | 202 | 201 |

### 1. Predict the dispatch queue · 5 minutes

Run **B** or use the table. Dispatch shows tickets that are `new`, `open`, or `in_progress`, including unassigned requests. Write down the IDs you expect dispatch to see in the recovered copy. Could seeing exactly those IDs tell you whether the right person got each job?

### 2. Find the wrong assignment · 10 minutes

Run the supplied reports in **C**. Compare the backup and recovered lists of active tickets for agents 201 and 202. Which ticket appears under the wrong agent? Before changing anything, predict whose list will lose that ticket and whose will gain it. On paper, make the two agents’ lists from the table.

### 3. Repair it and prove it · 10 minutes

In **D**, replace `None` in `TICKET_TO_FIX` with the ticket ID you diagnosed. Run D once. The supplied update takes the correct owner from the backup. Run **E** to read the ticket and the agent lists again. Check your prediction against that fresh read.

On paper, correct the owner on your copy of the table, trace the two agents’ lists again, and label the results **predicted**.

**Finish with two sentences in your notes.** Name the ticket and its owner before and after the repair. Explain why the dispatch queue looked right even when the assignment was wrong. There is no separate upload.
