# Lab: Why Does the Resident See the Wrong Status?

[Open in GitHub](https://github.com/lolusername/CST4714_DB_admin/blob/main/week_14/lab_01_polyglot_incident.md)

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lolusername/CST4714_DB_admin/blob/main/week_14/materials/notebooks/08_polyglot_incident.ipynb)

The staff dashboard says a request is resolved. The resident's page says it is
open. Diagnose the disagreement, then try duplicate and delayed events on real
documents in your MongoDB Atlas Free cluster.

Work individually in class. Use your existing Atlas Free cluster from Week 13;
no new account or paid cluster is needed. Submit one Brightspace text response.

## 1. Follow the Failure

PostgreSQL owns ticket status. One transaction changes the ticket and creates an
outbox event. A relay publishes that event, and a consumer updates the MongoDB
copy used by the resident page.

```text
PostgreSQL ticket:
ticket_id=1008 status=resolved source_version=17 updated_at=14:03:12Z

Outbox event:
event_id=evt-1008-17 aggregate_id=1008 source_version=17
created_at=14:03:12Z published_at=14:03:13Z

Consumer log:
14:03:13Z received evt-1008-17
14:03:13Z timeout writing projection
14:03:14Z queued retry evt-1008-17
14:04:00Z retry worker paused: expired database credential

MongoDB projection read at 14:04:05Z:
ticket_id=1008 status=open source_version=16
```

The timeout alone would not prove whether a write occurred. The later read
establishes that this projection is still behind. The received-event log also
shows that this event reached the consumer; the outbox timestamp alone would
not establish every downstream action.

Identify where progress stopped and choose the first repair. Explain why
changing the authoritative PostgreSQL status back to `open` would be a mistake.
No production credentials need to be changed for this paper incident.

## 2. Try Duplicate and Out-of-Order Delivery

Click **Open in Colab** above. You can also
[download the guided notebook](materials/notebooks/08_polyglot_incident.ipynb) for local Jupyter.
Run Setup A–C and Cells 01–04 first, using your existing **Atlas Free** cluster.
The notebook executes real PyMongo transactions and writes real Atlas documents.
Its four isolated collections hold the source tickets, outbox, resident projection,
and rebuild candidate. The supplied incident above describes a two-engine
architecture; the runnable exercise uses one Atlas cluster to practice the
transaction and repair mechanisms. It does not connect to PostgreSQL.

A new Colab runtime can have a different IP address and receives new collection names. In a new
runtime, for example on Day 2, rerun Setup A–C with the current runtime IP (add its
`/32` rule and wait until it is Active), then rerun Cells 01–04 before Cell 05.
Cells 01–04 rebuild the same starting documents.

In **Cell 05 — can a late event reopen a closed ticket?**, predict which deliveries apply
before running. Move version 16 to the **end** of `deliveries` and rerun that
cell. The final state should remain `closed`, version 18. Set
`ENFORCE_VERSION = False`, rerun, and observe the incorrect regression. Restore
`True` and rerun. Each run starts with the same version-16 projection.

Version 18 represents a later accepted update in the experiment, after the
version-17 observation in the incident above. In **Cell 06**, use the reconciliation
example to identify a broader check before closing the incident. It demonstrates
why three source rows and three projection records can still disagree.

This exercise assumes one ordered version sequence **per ticket** and events that
contain the complete projected state. If events only contain changes such as
"increment by one," skipping versions can lose effects. The notebook uses an atomic `update_one` filter and `$set` on Atlas, then
reads the stored document back. A separate Python read and unconditional write
would not provide that guarantee. The loop controls delivery order for this
exercise; it is not a deployed messaging service.

Open Atlas **Data Explorer**, choose the database and resident collection printed
by setup, and find `{ "ticket_id": 1008 }`. Refresh after each run to compare
the stored status and version with the notebook output. A Python dictionary
printed by PyMongo is a returned document, not a replacement for Atlas storage.
Cell 07 writes a separate candidate collection and reads it back for verification.
Cell 08 closes the client; it does not delete cloud data. Optional cleanup names
and removes only this notebook's four collections after confirmation.

**Submit:** one short incident update stating the user impact, observed failure,
repair, and the duplicate/delayed-event behavior you tested. Include the final
state from the broken run and the repaired run. Name one broader check before
declaring the incident resolved, such as other queued tickets or consumer lag.
No separate timeline, five-check matrix, notebook attachment, or second report
is required.
