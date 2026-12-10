# Day 2 lab: Can dispatch use the recovered ticket queue?

A dispatcher asks, “Can I switch to the recovered queue and keep working?” Two collections each contain four tickets. You have 40 minutes to check whether they would give the dispatcher the same worklist. Work individually. Keep two sentences with your class notes when you finish.

## 1. Predict the queue · 5 minutes

These are the four source documents in `w15_tickets`. One document represents one support ticket. The dispatcher’s queue includes every ticket with status `new`, `open`, or `in_progress`, even when nobody has claimed it yet. List the ticket IDs you expect the dispatcher to see, in ascending order.

| `_id` | `ticket_id` | `assignee_id` | `status` |
|---:|---:|---:|---|
| 1 | 1 | 201 | open |
| 2 | 2 | 201 | resolved |
| 3 | 3 | null | new |
| 4 | 4 | 202 | open |

## 2. Compare the source with the recovered copy · 10 minutes

**In Colab:** Open your Drive copy of the [Week 15 Atlas notebook](https://colab.research.google.com/github/lolusername/CST4714_DB_admin/blob/main/week_15/materials/notebooks/09_synthesis_review.ipynb). If you have a fresh runtime, run Setup A, then choose your own practice database in Setup B. Add B’s runtime IPv4 address with `/32` to your Atlas project’s IP access list, wait for **Active**, then run Setup C using your database login. Cell 01 clears `w15_staff`, `w15_tickets`, and `w15_restored` and reloads the fixture above. Run it if you need the starting records.

Run **Cell 08** with the status in `restored.update_one` set to `"resolved"`. It exports the tickets, restores them into `w15_restored`, compares them with the file, then deliberately edits one ticket in the copy. Find the two times Cell 08 checks the values. What happened between them?

**Using the supplied evidence:** If you are working on paper or the connection is unavailable, use these results from the same exercise. They are enough for every step.

| Check in Cell 08 | Result |
|---|---|
| Initial restore matches saved file | True |
| Ticket counts after the edit (saved, restored) | 4, 4 |
| Complete values match saved file after the edit | False |
| Source ticket 1 | assignee_id = 201, status = open |
| Restored ticket 1 | assignee_id = 201, status = resolved |

Tickets 2, 3, and 4 have the same fields and values in both collections. Which check could have passed even though a request was about to disappear from the dispatcher's queue?

## 3. Check what the dispatcher would actually see · 15 minutes

Apply the queue's status rule to both collections. In Colab, add a code cell immediately below Cell 08 and run the query below. On paper, cross out each row that fails the rule and write the IDs that remain. For the recovered queue, use the edited status for ticket 1. The query reads both collections and prints their ticket IDs in order.

```python
active = {"status": {"$in": ["new", "open", "in_progress"]}}
for collection in (tickets, restored):
    matches = collection.find(active, {"ticket_id": 1, "_id": 0})
    ordered = matches.sort("ticket_id", 1)
    print(collection.name, [row["ticket_id"] for row in ordered])
```

Write down both lists. Which ticket would a dispatcher miss, and which status value explains why? Mark the evidence in your notes as **my Atlas run** or **supplied records**.

Now change the experiment. Predict both lists if the copy of ticket 1 became `in_progress` instead of `resolved`. In Colab, change only the status in Cell 08's `restored.update_one` line, rerun Cell 08, then rerun your queue query. On paper, replace that one value in the copied row and repeat the two checks. Can the queue IDs match while the full documents still differ? Point to the specific field that settles it.

## 4. Make the release decision · 10 minutes

Return to the **first run**, where copied ticket 1 was marked `resolved`. Write two sentences to the dispatcher. In the first, recommend whether to switch to that copy and cite one ticket ID and the two statuses you compared. In the second, name a check you would run after rebuilding the copy and the result you would expect before switching.

Keep the two sentences in your notebook or class notes. This is individual in-class practice with no separate upload. When you finish live work, Cell 09 closes the client. The practice collections stay in your Atlas database.
