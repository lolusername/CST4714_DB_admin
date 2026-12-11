# Lab 2 · Recovery investigation (55 minutes)

Dispatch wants to switch to a recovered ticket database. The restored collection has four tickets, and the dispatch screen shows three active requests. A supervisor asks a different question: “Can I trust this copy to tell me who is working on each request?” You have a saved backup and one disposable Atlas collection to investigate.

**Work individually.** Save a copy of the [investigation notebook in Colab](https://colab.research.google.com/github/lolusername/CST4714_DB_admin/blob/main/week_15/materials/notebooks/11_recovery_investigation.ipynb). Keep your predictions, query results, and decision together in that copy. This is in-class practice with no extra upload.

## 1. Decide what the backup promises · 8 minutes

Follow the notebook’s connection and case setup in your own Atlas practice database. Colab runs Python. Atlas stores the recovered collection, `w15_recovery_case`. The trusted backup is a Canonical Extended JSON file in the Colab runtime. Use `print(EXPORT_FILE)` after preparation to see its path. The four original ticket documents are also printed below. If the connection is unavailable, use the evidence at the end of this handout and label your work **paper trace**.

| Ticket ID | MongoDB `_id` | `assignee_id` | `status` in the backup |
|---:|---:|---:|---|
| 1 | 1 | 201 | open |
| 2 | 2 | 201 | resolved |
| 3 | 3 | null | new |
| 4 | 4 | 202 | open |

Each document represents one ticket. Both IDs are integers. An assignee is a staff ID or an explicit null. Staff IDs are **201, 202, and 203**. Dispatch includes tickets with status `new`, `open`, or `in_progress`. A resolved ticket is closed. In your notes, predict the active IDs, each agent’s active workload, and how many active tickets have no owner. Keep the agent with zero on your list.

## 2. Test what the dispatcher sees · 10 minutes

Run a whole-collection count and a status query on the recovered collection. Project the ticket ID and sort the IDs before comparing them with your predictions. Save the two counts and the two ID lists side by side. If both checks pass, write one short claim you can support from those results. Then name one field those checks have told you nothing about.

## 3. Find out what the supervisor would see · 12 minutes

Match each restored ticket to its backup by **ticket_id**, even if the documents arrive in a different order. Compare `status` and `assignee_id` independently. For each discrepancy, record **ticket ID | field | value in the backup | value in the copy**.

Now calculate each agent’s active workload from the recovered records. Include the zero-workload agent and an **unassigned** line. Compare this result with your predictions. Which difference would change a supervisor’s staffing decision? Which difference changes what a ticket says even though it stays on the dispatch screen?

## 4. Repair the copy and try your repair twice · 15 minutes

Choose the two **(ticket ID, field)** pairs your evidence identifies. For each repair, use the backup value as the replacement. Match both the ticket ID and the incorrect value you observed so an intervening edit won't be silently overwritten. Make the change in `w15_recovery_case` with `update_one` and `$set`. Use the repair cell for both attempts.

Record the matched and modified counts for **each update** on the first attempt. Read those tickets back. Predict what the **same filters** should match if you repeat the repair immediately. Run it again, then explain why a zero on the second attempt has a different meaning from an unexpected zero on the first. Keep both outputs. Reinitializing the case between attempts would erase the evidence of your first repair.

## 5. Decide whether to release it · 10 minutes

Read the collection again. Put the **before** and **after** results next to each other for the queue IDs, the staff workloads, and full-document equality with the backup. Which check first caught each fault? Which checks now tell you the repair took effect?

Finish with a short handoff to the next dispatcher. State whether the repaired **records** are ready, cite a specific ticket and a before-and-after value, and name one check still needed before putting a real service back into use. For example, what would you have to inspect to prove that a duplicate business ticket ID would be rejected?

### Evidence for a paper trace

These are the recovered records at the start of the investigation, in storage order. Use the same five steps. For the repair, write the two filters and `$set` operations, cross out only the values each filter would match, and trace the same filters a second time. Mark the resulting counts **predicted**.

| MongoDB `_id` | `ticket_id` | `assignee_id` | Recovered `status` |
|---:|---:|---:|---|
| 4 | 4 | 201 | open |
| 2 | 2 | 201 | resolved |
| 1 | 1 | 201 | in_progress |
| 3 | 3 | null | new |
