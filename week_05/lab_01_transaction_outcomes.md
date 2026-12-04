# Lab 1: Assign a Ticket and Record Its History Together

[Open in GitHub](https://github.com/lolusername/CST4714_DB_admin/blob/main/week_05/lab_01_transaction_outcomes.md)

Assigning a ticket changes its current state and creates a history event. If one
change persists without the other, the current record and history disagree.
Use a transaction to make the pair one unit of work.

Work individually in class. Submit one SQL file in Brightspace.

In the Supabase SQL editor, select and run **one complete SQL block at a time**.
Run the dataset setup and practice-copy setup separately from the experiments.
Keep each transaction together in one run. The expected-error block stops at its
failing INSERT; run its cleanup block next. Do not run the entire lab as one batch.

**Seeing every result:** a web editor may display only the last result of a
batch. A final `ROLLBACK` can therefore hide the SELECTs you need to observe.
Use the Colab helper below for those experiments, or run the SQL through a
persistent `psql` session. Do not split a transaction across separate SQL Editor
requests to reveal a result: those requests may use different connections.

### Show Transaction Results in Colab

Open a blank [Colab notebook](https://colab.research.google.com/) and run this
setup cell once. Enter your personal Supabase **Connect > Session pooler** URI
at the hidden prompt, with its database password in place of the placeholder.
Encode special characters in the password as described in the
[connection guide](https://supabase.com/docs/guides/database/connecting-to-postgres).
The helper requires encrypted transport and prints each result in order.

```python
%pip -q install "psycopg[binary]>=3.2,<4"
from getpass import getpass
import psycopg

connection = psycopg.connect(
    getpass("Session-pooler URI (hidden): "),
    sslmode="require", connect_timeout=10, autocommit=True,
)

def run_sql(sql_text):
    try:
        with connection.cursor() as cursor:
            cursor.execute(sql_text, prepare=False)
            while True:
                if cursor.description:
                    print([column.name for column in cursor.description])
                    print(cursor.fetchall())  # [] means a result with zero rows.
                else:
                    print(cursor.statusmessage)
                if not cursor.nextset():
                    break
    except psycopg.Error as error:
        connection.execute("ROLLBACK")
        print("SQLSTATE", error.sqlstate, error.diag.message_primary)
```

For each numbered step, put its complete SQL block between triple quotes in a
new cell: `run_sql("""paste the complete SQL block here""")`. Keep `BEGIN` and
its `COMMIT` or `ROLLBACK` together. The expected duplicate-key test prints
SQLSTATE `23505`; the helper rolls back the failed transaction automatically.
Run the lab's verification block next. Other errors require investigation.

After all experiments, run `connection.close()`. This display notebook is not
another submission. Save the SQL and your observations as comments in a plain
text file named `week_05_transaction_outcomes.sql`, and submit that file.

## 1. Make an Isolated Practice Copy

Use your personal PostgreSQL/Supabase course database. If Metro Support is missing,
run its [setup](materials/datasets/metro_support/postgres_setup.sql) first.

```sql
DROP SCHEMA IF EXISTS transaction_lab CASCADE;
CREATE SCHEMA transaction_lab;
CREATE TABLE transaction_lab.tickets AS
SELECT * FROM metro_support.tickets;
CREATE TABLE transaction_lab.ticket_events AS
SELECT * FROM metro_support.ticket_events;
ALTER TABLE transaction_lab.tickets ADD PRIMARY KEY (ticket_id);
ALTER TABLE transaction_lab.ticket_events ADD PRIMARY KEY (event_id);

SELECT ticket_id, assignee_id, status
FROM transaction_lab.tickets WHERE ticket_id = 1004;
```

Expect ticket 1004 to be unassigned and `new`. CREATE TABLE AS copies the rows returned by the query. The two PRIMARY KEY declarations above add the keys to the new tables.
These disposable tables are separate from the source data.

## 2. Rehearse One Assignment

The proposed assignee is agent **201**. Here is the complete state change:

```sql
BEGIN;
UPDATE transaction_lab.tickets
SET assignee_id = 201, status = 'in_progress'
WHERE ticket_id = 1004 AND status = 'new'
RETURNING ticket_id, assignee_id, status;

INSERT INTO transaction_lab.ticket_events
    (event_id, ticket_id, actor_id, event_type, old_status, new_status, note, event_at)
VALUES
    (5999, 1004, 201, 'status_changed', 'new', 'in_progress',
     'Assigned to Agent 201 for follow-up', now());

SELECT ticket_id, assignee_id, status
FROM transaction_lab.tickets WHERE ticket_id = 1004;
SELECT event_id, ticket_id, new_status
FROM transaction_lab.ticket_events WHERE event_id = 5999;
ROLLBACK;
```

Before running the whole block together, predict what the two SELECTs inside it
will show: ticket 1004 assigned to 201 and event 5999 present. Those are observations
inside the transaction. After it finishes, run these queries separately:

```sql
SELECT ticket_id, assignee_id, status
FROM transaction_lab.tickets WHERE ticket_id = 1004;
SELECT event_id, ticket_id, new_status
FROM transaction_lab.ticket_events WHERE event_id = 5999;
```

The ticket should be back to its starting state and event 5999 should be absent.

## 3. Keep the Approved Assignment

Run this complete transaction to keep the assignment:

```sql
BEGIN;
UPDATE transaction_lab.tickets
SET assignee_id = 201, status = 'in_progress'
WHERE ticket_id = 1004 AND status = 'new'
RETURNING ticket_id, assignee_id, status;

INSERT INTO transaction_lab.ticket_events
    (event_id, ticket_id, actor_id, event_type, old_status, new_status, note, event_at)
VALUES
    (5999, 1004, 201, 'status_changed', 'new', 'in_progress',
     'Assigned to Agent 201 for follow-up', now());
COMMIT;
```

Run the two verification queries from step 2 again. Expect ticket 1004 assigned
to **201**, status **in_progress**, and event **5999** present. A COMMIT issued
after a completed ROLLBACK cannot recover the discarded changes; the UPDATE and
INSERT must run again in the new transaction above.

## 4. Observe a Failed Pair

Ticket 1004's original priority is `low`. Event **5001** already exists in the
copied setup data. This test attempts to insert that entire existing row again,
so the duplicate-key error does not depend on whether event 5999 was committed.

```sql
BEGIN;
UPDATE transaction_lab.tickets
SET priority = 'urgent' WHERE ticket_id = 1004;
INSERT INTO transaction_lab.ticket_events
SELECT * FROM transaction_lab.ticket_events WHERE event_id = 5001;
```

Expect a duplicate-primary-key error naming **5001** (SQLSTATE `23505`).
After the error, run this cleanup and verification block separately:

```sql
ROLLBACK;
SELECT ticket_id, assignee_id, status, priority
FROM transaction_lab.tickets WHERE ticket_id = 1004;
SELECT event_id, ticket_id, new_status
FROM transaction_lab.ticket_events
WHERE event_id IN (5001, 5999)
ORDER BY event_id;
```

After completing step 3, expect **201, in_progress, low** for ticket 1004 and
one row each for events **5001** and **5999**. The failed transaction keeps neither
the new priority nor a duplicate event. It does not undo the assignment or event
that already committed. If testing this block before step 3, the duplicate error
still occurs, but event 5999 remains absent and the ticket remains unassigned.

## 5. Compare an Outdated Assignment Request

Complete step 3 before this test and verify its stored results. Agent 201 already
has the ticket, but another request still assumes its status is `new`. Predict
the two results, then run this whole block:

```sql
BEGIN;
UPDATE transaction_lab.tickets
SET assignee_id = 202, status = 'in_progress'
WHERE ticket_id = 1004 AND status = 'new'
RETURNING ticket_id, assignee_id, status;

SELECT ticket_id, assignee_id, status
FROM transaction_lab.tickets WHERE ticket_id = 1004;
ROLLBACK;
```

The UPDATE should return **no rows**, without an SQL error. The SELECT should
still show **201, in_progress**. We deliberately do not insert an event in this
probe. A program that announced an assignment to Agent 202 merely because no exception
occurred would report a change that never happened.

In your SQL comments, explain why the failed pair kept neither new change and
what could go wrong if its UPDATE committed separately. Then write one sentence
to the application developer: which result must the assignment code check before
it records history or tells the caller that the assignment succeeded? A zero-row
result calls for examining the current record; by itself it cannot distinguish
an outdated status from a missing ticket.

**Submit:** `week_05_transaction_outcomes.sql` with the isolated setup, rehearsal,
committed version, failed-pair and zero-row tests, and short explanation. Put observed results
in SQL comments. Keep the expected-error test and its separate rollback labeled
so a reader knows where execution pauses.

To restart the lab, run the disposable setup separately, then run the blocks in
order again. If rerunning only the committed block, the duplicate event 5999
will be rejected and the transaction must be rolled back. A production retry
policy needs more care; we return to idempotency later in the course.


**Optional Day 1 workspace:** [Transaction outcomes notebook](01_transaction_outcomes.ipynb), or [open it in Colab](https://colab.research.google.com/github/lolusername/CST4714_DB_admin/blob/main/week_05/01_transaction_outcomes.ipynb). It runs real PostgreSQL inside the Colab runtime without a cloud account and mirrors the five lab experiments. Its setup already loads the fixture into the practice database `cst4714_transactions`. Keep each entire transaction in one cell. Use this route or the existing cloud helper above; you do not need both. The required Day 1 hand-in remains `week_05_transaction_outcomes.sql`, with the lab’s comments and observations. Use the notebook to run the experiment.
