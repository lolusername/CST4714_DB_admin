# Week 15 data reference

## Complete Atlas review fixture

A staff document represents one staff member; a ticket document represents one request. Setup B displays this run's names: `<prefix>_staff`, `<prefix>_tickets`, and `<prefix>_restored`, where the prefix starts `w15_`. All three are real Atlas collections. `restored` is a separate, disposable recovery target.

| Staff `_id` = `agent_id` (integer) | `name` (string) |
|---:|---|
| 201 | Agent 201 |
| 202 | Agent 202 |
| 203 | Agent 203 |

| Ticket `_id` = `ticket_id` (integer) | `assignee_id` (integer or null) | `status` (string) |
|---:|---:|---|
| 1 | 201 | open |
| 2 | 201 | resolved |
| 3 | null | new |
| 4 | 202 | open |

These tables show every field in the starting documents. Every field is present; ticket 3 has an explicit BSON null, represented as Python `None` and JSON `null`. Its missing assignment does not create a fourth staff member. Allowed statuses are `new`, `open`, `in_progress`, and `resolved`. Active means the first three values.

Setup creates unique business-ID indexes and a ticket validator for required fields, types and status values. MongoDB does not enforce a foreign key from `assignee_id` to `staff.agent_id`; the assignment cell checks that the selected staff member exists. That application check alone is not a general concurrency-safe referential-integrity guarantee.

The active-ticket query should return IDs **1, 3, 4**. The staff report should return **201: 1, 202: 1, 203: 0**. Ticket 3 is active but unassigned, so it is outside the assigned staff workload. The two reports answer different questions.
