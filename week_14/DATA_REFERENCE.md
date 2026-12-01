# Week 14 Complete Data Reference

## What Is Stored Where

The required notebook connects to **real MongoDB Atlas Free** through PyMongo.
The default database is `cst4714_week13`, reusing the Week 13 authorized database;
Setup B lets you choose a different practice database your user can access.
A random prefix such as `w14_<12 hex characters>` isolates this notebook's four
collections. Use the actual names printed by Setup C in Atlas Data Explorer.

| Python handle | Actual collection name | One document represents |
|---|---|---|
| `tickets` | `<prefix>_tickets` | One authoritative ticket |
| `outbox` | `<prefix>_outbox` | One recorded event for one accepted ticket version |
| `resident` | `<prefix>_resident` | One resident-facing copy of a ticket |
| `candidate` | `<prefix>_candidate` | One proposed rebuilt copy, kept separate from resident |

All four collections are in the same Atlas cluster. The written incident uses
PostgreSQL as the source and MongoDB as the projection; that is the architecture
we discuss, not a second engine connected by this notebook. Python dictionaries
hold inputs and returned documents; Atlas stores the database records.

## Ticket and Projection Fields

| Field | Fixture type | Meaning and values |
|---|---|---|
| `_id` | Integer | MongoDB's unique document identity; equals `ticket_id` in this fixture |
| `ticket_id` | Integer | Ticket business identity: 1008, 1009, 1010; 9999 appears only as deliberate bad projection data |
| `status` | String | Complete status: `open`, `resolved`, or `closed` |
| `source_version` | Positive integer | Accepted order for this ticket, not a timestamp or global event count |
| `last_event_id` | String, when present | Last event applied to the resident document; absent initially and not a source-owned field |

The required source fields are `_id`, `ticket_id`, `status`, and `source_version`.
There is no `priority` field or hidden field needed for this exercise. An absent
`last_event_id` is not an explicit `null`. The comparison checks ticket IDs and
the source-owned `status` and `source_version`; it does not compare event metadata
as though that metadata were an authoritative business fact.

The complete initial source is:

```json
[
  {"_id": 1008, "ticket_id": 1008, "status": "open", "source_version": 16},
  {"_id": 1009, "ticket_id": 1009, "status": "resolved", "source_version": 5},
  {"_id": 1010, "ticket_id": 1010, "status": "resolved", "source_version": 7}
]
```

## Outbox Fields and Accepted Updates

| Field | Fixture type | Meaning |
|---|---|---|
| `_id` | String | Unique MongoDB identity, equal to `event_id` |
| `event_id` | String | Identity of one logical event, preserved when delivered again |
| `ticket_id` | Integer | Ticket this event describes |
| `status` | String | Complete projected status after the accepted update |
| `source_version` | Positive integer | Accepted version for that ticket |

The outbox begins empty. Cells 03 and 04 record these complete documents:

```json
[
  {"_id": "evt-1008-17", "event_id": "evt-1008-17", "ticket_id": 1008,
   "status": "resolved", "source_version": 17},
  {"_id": "evt-1008-18", "event_id": "evt-1008-18", "ticket_id": 1008,
   "status": "closed", "source_version": 18}
]
```

The ticket update and its event are in the same Atlas transaction. The resident
update is outside that transaction, to let us observe delayed delivery. Recording
an event is not evidence that a relay delivered it.

## Delivery Experiment

Cell 05 starts ticket 1008's resident copy at `open`, version 16, before each
run. The delivery sequence is 17, 17 again, 16 late, 18. Move 16 to the end to
compare the enabled and disabled guard. The version-16 event is a supplied old
state for the ordering experiment; it is not an additional newly committed
outbox event. Events carry full state, not increments.

The guard combines the ticket identity and
`"source_version": {"$lt": event["source_version"]}` in the filter of one real
Atlas `update_one` call. `$set` applies the incoming status, version, and event
identity. A subsequent `find_one` reads the actual stored result.

In Data Explorer, select the printed resident collection and use:

```json
{"ticket_id": 1008}
```

Refresh after a run. The filter field is `ticket_id`, and the version field is
`source_version`; no guessed column name is needed.

## Reconciliation and Separate Candidate

After Cells 01–04, the source is 1008 `closed/18`, 1009 `resolved/5`, and 1010
`resolved/7`. Cell 06 deliberately prepares the resident collection with:

| Ticket | Status | Version | Origin |
|---|---|---|---|
| 1008 | Result of Cell 05 | Result of Cell 05 | The actual delivery experiment |
| 1010 | `open` | 7 | Deliberately incorrect status at an otherwise matching version |
| 9999 | `open` | 1 | Deliberately unexpected document |

Ticket 1009 is deliberately missing. Three source documents and three resident
documents can still disagree. The notebook reads both collections from Atlas
and compares their IDs and values. It writes the proposed rebuild to the
separate candidate collection and reads that collection back for verification.
It does not change the authoritative source or switch readers to the candidate.

Cell 08 closes the client. Stored Atlas documents remain for inspection unless
you run the separately confirmed cleanup of this notebook's four collections.
