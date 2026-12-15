# Week 16 · Database review and career opportunities

What can you say in an interview when your database experience comes from class? This week we’ll use one small reporting problem to answer that question, then look at internships, jobs and research opportunities.

**There is no lab or submission for Week 16.** The [final project](../final_project/README.md) is due Tuesday, December 22, 2026, in Brightspace.

## Class materials

- [PowerPoint](week_16_database_careers.pptx) · [PDF slides](week_16_database_careers.pdf) · [Transcript](week_16_database_careers_transcript.md)
- [Internships, NYC job postings, research programs and application dates](opportunities.md)

## Opportunity links

The links below open the employer or program website. The [student guide](opportunities.md) explains eligibility, pay and what to prepare. Dates are for 2027 and were checked December 15, 2026.

### January deadlines

| Apply by | Opportunity |
|---|---|
| Jan 3 | [NYC Office of Management and Budget · Personnel records College Aide, 809845](https://cityjobs.nyc.gov/job/college-aide-personnel-management-and-administration-in-manhattan-jid-48977) |
| Jan 4 | [Library of Congress · Remote Junior Fellows, including projects 08 and 11](https://www.usajobs.gov/job/894643100) · [Program overview](https://www.loc.gov/internships-and-fellowships/overview/junior-fellows-program/) |
| Jan 9 | [NYC Department of Correction · Data Analyst, 815316](https://cityjobs.nyc.gov/job/data-analyst-in-queens-jid-50217) |
| Jan 11, 6 p.m. ET | [NYC Urban Fellows application](https://www.nyc.gov/site/dcas/employment/internship-and-fellowships-nyc-urban-fellows.page) · [Eligibility](https://www.nyc.gov/site/dcas/employment/urban-fellows-eligibility-requirements.page) · [Dates and stipend](https://www.nyc.gov/site/dcas/employment/urban-fellows-program-information.page) |
| Jan 13, 5 p.m. ET | [The Met · Paid summer internships](https://www.metmuseum.org/opportunities/internships/summer-internships-for-undergraduate-and-graduate-students) · [Departments and example projects](https://www.metmuseum.org/opportunities/internships/departmental-placement-areas) |
| Jan 21, first round | [City College · MS in Data Science and Engineering](https://www.ccny.cuny.edu/dse) · Second round closes May 22 |
| Jan 24 | [NYC Office of Management and Budget · Applications Development, 813085](https://cityjobs.nyc.gov/job/analyst-applications-development-in-manhattan-jid-49687) |
| Jan 26 | [NYC Design and Construction · College Aide, 811650](https://cityjobs.nyc.gov/job/college-aide-in-queens-jid-49627) |

### Internships and academic opportunities

- [CUNY Career Launch](https://www.cuny.edu/about/administration/offices/ocip/students/careerlaunch/) opens January 11. Apply by February 11 for the best chance, or February 22 at the latest.
- [CSI and Hunter · Summer computing research](https://www.csi.cuny.edu/academics-and-research/departments-programs/computer-science/research-experiences-undergraduates-reu) opens registration January 18.
- Apply for [NASA’s summer OSTEM internships](https://www.nasa.gov/learning-resources/internship-programs/) by March 1.
- [MongoDB · Software Engineering Intern, AMER](https://www.mongodb.com/careers/jobs/8209134) · [All student and graduate roles](https://www.mongodb.com/company/careers/students-and-graduates)
- [CUNY internships and recent-graduate fellowships](https://www.cuny.edu/employment/student-jobs/internships/cuny-internship-programs/) · [City Tech Handshake](https://citytech.joinhandshake.com/)
- [City Tech faculty mentors](https://openlab.citytech.cuny.edu/undergraduateresearch/find-a-mentor/) · [Emerging Scholars and other research programs](https://www.citytech.cuny.edu/research/undergradute-research.aspx)
- [CUNY undergraduate research directory](https://www.cuny.edu/financial-aid/scholarships/prestigious-scholarships/undergraduate-research-opportunities/) · [Queens College research opportunity database](https://www.qc.cuny.edu/academics/ougr/database-of-undergraduate-research-opportunities/)

### More places to look

[CUNY Jobs](https://cuny.jobs/) · [NYC Jobs](https://cityjobs.nyc.gov/) · [City Tech Professional Development Center](https://www.citytech.cuny.edu/pdc/) · [Résumé and appointment help](https://www.citytech.cuny.edu/pdc/students.aspx) · [FTC job scam guidance](https://consumer.ftc.gov/articles/job-scams)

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
