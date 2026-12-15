# Week 16 · Database review and career opportunities

What can you say in an interview when your database experience comes from class? This week we’ll use one small reporting problem to answer that question, then look at internships, jobs and research opportunities.

**There is no lab or submission for Week 16.** The [final project](../final_project/README.md) is due Tuesday, December 22, 2026, in Brightspace.

## Class materials

- [PowerPoint](week_16_database_careers.pptx) · [PDF slides](week_16_database_careers.pdf) · [Transcript](week_16_database_careers_transcript.md)
- [Internships, NYC job postings, research programs and application dates](opportunities.md)

## A quick review

Three support tickets arrived over the weekend. Ticket 1001 had three updates, 1002 had one, and 1003 had none. On Monday a report shows five rows. How many people submitted requests? The records only tell us how many **tickets** arrived. One person could have opened several.

| What are we counting? | Result | Why? |
|---|---:|---|
| Tickets received | 3 | There are three distinct ticket IDs. |
| Updates made | 4 | Three updates belong to 1001 and one belongs to 1002. |
| Rows after a left join | 5 | The join keeps the four matches and one row with an empty event ID for 1003. |

Here is how a reporting analyst could get all three numbers from one query. The example assumes each ticket has a unique ID and each recorded event has a non-null event ID.

```sql
SELECT COUNT(DISTINCT t.ticket_id) AS tickets_received,
       COUNT(e.event_id)           AS updates_made,
       COUNT(*)                    AS joined_rows
FROM tickets AS t
LEFT JOIN events AS e ON e.ticket_id = t.ticket_id;
```

If MongoDB stores one document per ticket, counting the documents gives three. Expanding the `events` arrays with the default `$unwind` gives four event records. The empty array on 1003 explains why that ticket disappears from the event view.

When you check a report, **look for the record that could quietly disappear**. Even a three-row result could contain 1001 twice and omit 1003. Check the actual IDs and make sure the report shows zero updates for 1003.

## How that sounds in an interview

> “A report showed five rows for three tickets. I traced the rows back to the ticket IDs and found that one ticket had three updates. I counted each ticket once, then checked that the ticket with no updates still appeared.”

That answer describes a check someone could repeat. For your own example, choose a query, permission check or restore you actually performed. Say what surprised you, how you investigated it and what you saw afterward.

## Where to go next

| If you’re thinking about… | Start here |
|---|---|
| A first paid internship | [CUNY Career Launch and other student programs](opportunities.md#internships) |
| Work during the semester or after graduation | [NYC jobs and search terms](opportunities.md#jobs) |
| Working in a museum, a library, a college or a public agency | [Paid opportunities and less obvious job titles](opportunities.md#careers-outside-a-tech-department) |
| Working with faculty or applying to graduate school | [Research and graduate study](opportunities.md#research-and-graduate-study) |
| Talking to a recruiter | [A project example and a question you can adapt](opportunities.md#talking-about-your-work) |
