# Week 16 · Cloud database trends and career opportunities

The campus help desk wants students to ask questions in plain English and get answers from past support cases. Would you approve the launch? We’ll look at what the database stores, who can see it, what happens when something breaks and how much the service costs. Then we’ll connect those decisions to jobs, internships and research.

**No final presentation is required.** Submit the [final project](../final_project/README.md) in Brightspace by Tuesday, December 22, 2026. You do not need a time slot, recording or slides. Week 16 has no lab or separate submission.

## Class materials

- [PowerPoint](week_16_database_careers.pptx) · [PDF slides](week_16_database_careers.pdf) · [Transcript](week_16_database_careers_transcript.md)
- [Cloud review and trends to watch](#cloud-review-and-trends-to-watch) · [Direct opportunity links](#opportunity-links) · [Eligibility, pay and application details](opportunities.md)

## Cloud review and trends to watch

**Start with the question the data has to answer.** Three tickets came in. One got three updates, another got one and the last got none. A manager counting requests needs **three tickets**. A supervisor counting activity needs **four updates**. A left join can show **five rows** because it also keeps the untouched ticket. Ask what one record represents before trusting a total.

The same choice matters when designing the database. Related tables work well when staff need separate reports on tickets, updates and employees. A document can keep a ticket and a short history together when people usually read them together. If the history grows without a clear limit, reconsider what belongs in that document. [MongoDB data modeling](https://www.mongodb.com/docs/manual/data-modeling/best-practices/)

| What’s changing | What to watch for at the help desk |
|---|---|
| **Managed databases** let a provider handle much of the maintenance. | The team still decides which records a student can read and how to recover a mistake. A standby can keep the desk running during an outage. It can also copy an update that closes every ticket by mistake. Check which earlier versions you can restore and whether uploaded files are included. [RDS recovery](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html) · [Supabase backup coverage](https://supabase.com/docs/guides/platform/backups) |
| **Serverless databases** can adjust computing capacity as demand changes. | If usage quadruples after registration opens, compare the number of requests and the work each request caused. A busy week and a search that runs repeatedly can produce similar bills. Check the cost per request and how long users wait. [Aurora capacity settings](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.setting-capacity.html) |
| **AI search** can find records with similar meanings even when the wording differs. | “My laptop keeps dropping off the network” might match a public Wi-Fi guide and a classmate’s private ticket. Restrict the records the search can retrieve for that student before passing text to the AI. Check that the source is current and actually answers the question. [Permission-aware search in Supabase](https://supabase.com/docs/guides/ai/rag-with-permissions) |

### Two developments to follow

**AI assistants are moving into database operations.** In 2026 Google Cloud described tools that help teams investigate slow queries and other database problems. If an assistant suggests a new index, ask which query it helps, what the extra index costs on writes and what measurement would show an improvement. [Google Cloud’s database operations examples](https://cloud.google.com/blog/products/databases/deep-dive-on-new-ai-powered-database-agents)

**Cloud spending is becoming a business question.** The FinOps Foundation’s 2026 survey highlights the growing attention its respondents give to AI costs. For the help desk, a useful follow-up is “Are we spending less per resolved ticket while giving students accurate answers?” Reporting, program operations and finance staff can all help answer it. [State of FinOps 2026](https://data.finops.org/)

**One more question before choosing a provider.** If the college had to move next year, could it take the tickets, attachments and access rules with it? Ask what can be exported, what would need rebuilding and how the team would check the move. That’s the practical meaning of vendor lock-in.

### How that sounds in an interview

> “Before opening search to students, I’d test it with a fictional student account. I’d give the system a public Wi-Fi guide and a private ticket with similar wording. I’d check which records it retrieved, whether the answer used the right guide and what happened to response time and cost when traffic increased.”

That’s a proposed test. When talking about your own project, describe what you actually tried and the result you saw. [More interview and résumé examples](opportunities.md#talking-about-your-work)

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

## Where to go next

| If you’re thinking about… | Start here |
|---|---|
| A first paid internship | [CUNY Career Launch and other student programs](opportunities.md#internships) |
| Work during the semester or after graduation | [NYC jobs and search terms](opportunities.md#jobs) |
| Working in a museum, a library, a college or a public agency | [Paid opportunities and less obvious job titles](opportunities.md#careers-outside-a-tech-department) |
| Working with faculty or applying to graduate school | [Research and graduate study](opportunities.md#research-and-graduate-study) |
| Talking to a recruiter | [A project example and a question you can adapt](opportunities.md#talking-about-your-work) |
