# Week 15: Course Review, Demonstrations, and Career Communication - Spoken Transcript

The transcript follows the slide order and includes source references.

## Slide 1

Welcome to Week 15, our last week together. I want to start with a report that looks wrong. Look at the three lines on the slide. Three active tickets. Two assigned active tickets. One report to explain. The support dashboard says three tickets are active, but when you add up every staff member's active count, you get two. So is the database losing a ticket? Before anyone touches the code, we have to decide whether those two numbers should even be equal. A staff workload report and a full backlog report can both be correct and still be counting different things.

We will work this out with just four tickets, so every record stays visible. On the way we will touch almost everything from the semester: filtering documents, lookup and array counts, a transaction we abort, grouping, and a restore whose document count matches even though a value is wrong.

Here is the plan. Day 1 is this worked review, and then you build one individual GitHub concept guide, which is a single README. Day 2 is final demonstrations and interview practice. Your demonstration slot follows the schedule in Brightspace, and slots may continue into the final exam meeting. The final-project assignment is still the source of its requirements. Nothing today adds extra reports or asks you to build a new application.

[Sources]
- Course textbook, Chapter 15, and Notebook 09: Four Tickets, Two Different Totals.

## Slide 2

Here is the frame for the whole review: six questions you can ask about any database system. They map onto the semester.

Purpose comes first. Which user, and which decision, does this support? It comes first because the same stored facts can support different decisions. A manager assigning today’s work needs a different report from someone checking the unassigned backlog. Identify the records each person needs to see. Model: what does one record mean, and how do identities connect? In our example, staff and tickets are different populations. Protect: which bad states and which unauthorized actions are refused? Those are two different things. A constraint can reject a bogus status, but it does not decide who is allowed to close a ticket. Perform: which query shapes matter, and what measured work supports them? Compare the index against a specific query and workload. Recover: which failure do we tolerate, and how do we verify the restore? Reproduce: can someone else follow your setup without you handing them a password?

Read the line at the bottom. One ticket report connects data meaning with operational decisions. You can use these six as a path through your final demonstration. You do not need equal time on each one. Pick the ones your project actually tests.

[Sources]
- Course textbook, Chapter 15, system-review framework.

## Slide 3

Open Notebook zero nine from the Week 15 page. This review runs against your real MongoDB Atlas Free cluster through PyMongo. Complete Setup A, B and C first: install and import the driver, check the current runtime IP and Atlas access rule, then enter the driver URI privately and confirm the ping. The notebook prints safe diagnostic labels if the connection fails. Resolve that step before running the review cells.

Each run creates uniquely named practice collections for staff, tickets and the restored copy. Cell zero one loads the three staff members and four tickets we will follow throughout the lesson. The reset and restore cells are restricted to these collections.

The table lists what we will execute: filters and projections, an aggregation report, transaction aborts, a validator rejection, grouping, and a typed document export with read-back. These are server operations on Atlas. Python supplies the dictionaries and displays the results.

Run the nine core cells in order. Closing the client ends the connection, but keeps the records in Atlas. The separate optional cleanup removes only the collections named for this run. There is no notebook submission; use the review to prepare the individual concept guide.

[Sources]
- Notebook 09, setup and execution boundaries.
- https://www.mongodb.com/docs/languages/python/pymongo-driver/current/

## Slide 4

Here is the complete business dataset: three staff documents and four ticket documents. Agent 201 has tickets one and two, Agent 202 has ticket four, and Agent 203 has none. Ticket three has no assignee. We store that value as BSON null; PyMongo represents it as Python None.

Active means new, open or in progress. Tickets one, three and four meet that definition, so the active total is three. Two of those tickets have an assignee. Agent 203 and the unassigned ticket are both valid cases that the report must handle.

Each ticket also has an underscore id matching its ticket ID. The setup creates a unique ticket ID index and a validator for the required fields and allowed statuses. It does not create a foreign key to staff. Before the assignment experiment, the notebook checks that the selected staff ID exists. That is an application check, distinct from the server's status validator.

Keep both populations in view: the staff collection supplies the people who must appear in the workload report; the ticket collection supplies the backlog.

[Sources]
- Notebook 09, original synthetic staff and ticket fixture.

## Slide 5

This is the active-ticket query from Cell zero two. The first dictionary is the filter: status must be one of the values in ACTIVE_STATUSES. The second dictionary is the projection. A one includes a field, and the zero suppresses underscore id. We keep ticket ID, assignee ID and status.

Find returns a cursor. Sorting by ticket ID gives a predictable order, and list consumes the cursor so the notebook displays the documents. The expected ticket IDs are one, three and four. Ticket three remains in this result because the filter says nothing about having an assignee.

This is the same selection-and-projection idea we used in SQL, expressed through PyMongo. The filter decides which documents qualify; the projection decides which fields we return. Neither operation changes the meaning of one result document: it still represents one ticket.

[Sources]
- Notebook 09, active_sql.
- Course textbook, Chapters 2 and 15.

## Slide 6

For the staff report, we start from staff and use lookup to match agent ID with the ticket's assignee ID. Lookup adds an array of matching tickets to each staff document. We then filter that array to active statuses.

Agent 201's lookup initially finds tickets one and two, but the active filter removes resolved ticket two. Its remaining array contains ticket one. Agent 202's array contains ticket four. Agent 203 has an empty array, and the staff document remains in the pipeline.

That gives us the three rows shown here. The important distinction is between an empty array and an absent staff member. We want Agent 203 present with zero active tickets. Ticket three has a null assignee, so it matches no staff ID. It belongs to the backlog but not to any person's assigned workload.

[Sources]
- Course textbook, Chapter 15; SQL reference for the equivalent staff population.
- https://www.postgresql.org/docs/current/queries-table-expressions.html

## Slide 7

Here is the pipeline behind that report. Read it from top to bottom. Lookup names the tickets collection, matches agent ID to assignee ID, and writes the matches into assigned_tickets.

Set adds active_tickets. Its filter walks the matched array using the variable ticket; the double dollar sign refers to that variable. The condition keeps an element when its status is in ACTIVE_STATUSES. An empty input array remains empty.

Project keeps the staff identity and name, and computes active_count with size. Size counts array elements, so Agent 203 gets zero without creating a ticket placeholder. Finally, sort puts the staff IDs in order, and list consumes the aggregation cursor.

The notebook separates the lookup and filter stages into report_join so the counterexamples can reuse them. This compact version shows the same stages together. We can check every result against the four source tickets before relying on the output.

[Sources]
- Notebook 09, report_sql.
- Course textbook, Chapters 2 and 15.

## Slide 8

The staff report returns one for Agent 201, one for Agent 202 and zero for Agent 203. Its counts sum to two. The active-ticket query returned three. Both results are correct because they count different populations.

The difference is ticket three. It is active, but it has no assignee. The staff report starts from staff and counts tickets matched to those people. The backlog query starts from tickets and includes an active ticket whether or not it is assigned.

For a manager who needs the whole backlog, add a separate unassigned category or display the unassigned count alongside staff workloads. Assigning that ticket to an arbitrary person would change the facts to fit the report. Instead, name the population and show the record that explains the difference.

[Sources]
- Notebook 09, active and staff query results.

## Slide 9

This illustration follows the same four tickets. The staff report includes tickets one and four. Ticket two is resolved, and ticket three is active but unassigned. Agent 203 remains visible with zero.

In Atlas, lookup and the filtered arrays preserve that staff population. The SQL reference video uses a left join and a count of matching ticket IDs to express the equivalent report. The mechanisms differ, but the records included in each total are the same.

Cell zero five lets us change one fact temporarily: assign ticket three to Agent 203 inside a transaction. Predict the staff counts and the full active count before running it. Then compare the result during the transaction and after the deliberate abort.

## Slide 10

Cell zero four changes the report in two ways. The correct version uses size on each filtered array, giving Agent 203 zero.

The first incorrect version unwinds active_tickets while preserving empty arrays, then sums one for every resulting document. That preserved Agent 203 document is counted as though it were a ticket. The counts sum to three, but they describe the wrong assignment. Matching the backlog total does not validate the report.

The other version unwinds the original assigned-ticket array, then matches active status. Agent 203's empty-array case has no qualifying status, so the match removes that staff document. The person disappears instead of appearing with zero.

Inspect the intermediate documents as well as the final totals. The question is which records the pipeline preserves and what one counted document represents at that stage.

[Sources]
- Notebook 09, unwind/count and post-lookup filter counterexamples.
- https://www.postgresql.org/docs/current/queries-table-expressions.html

## Slide 11

Now assign ticket three to Agent 203 inside a transaction. Cell zero five first checks that the target is an integer ID belonging to an existing staff member. The excerpt shows the update using the transaction's session. The report reads inside that same session see the temporary assignment.

During the transaction, every staff member has one active ticket, so the assigned total is three. The full active total stays three: we changed an assignee, not a status, and did not insert or remove a ticket.

PlannedAbort is an exception defined for this experiment. Raising it exits the transaction context, which aborts the transaction. The notebook catches that expected exception outside the context and reads the stored ticket again. Its assignee is None, and the staff report returns to one, one, zero.

The full cell specifies snapshot reads and majority writes. Keep session=session on the operations that belong to the transaction; an operation outside the session would not be part of this rollback check.

[Sources]
- Notebook 09, TARGET_ASSIGNEE experiment.
- https://docs.python.org/3/library/sqlite3.html

## Slide 12

Cell zero six tests an actual validation failure. It starts another transaction, assigns ticket three to Agent 203, and then tries to set the status to finished.

Finished is outside the allowed status values, so Atlas rejects that update with validation error code one twenty-one. The exception leaves the transaction context and aborts the transaction. The earlier assignment is discarded too, even though that update succeeded provisionally.

The notebook accepts only the expected validation code as evidence for this check. An authentication, network or unrelated server error is a different failure to diagnose. After the abort, a fresh read must show ticket three with a null assignee and status new.

The validator and the transaction do different jobs. The validator refuses the invalid status. The transaction ensures the preceding assignment does not survive on its own.

[Sources]
- Notebook 09, expected constraint failure and rollback.
- https://docs.python.org/3/library/sqlite3.html

## Slide 13

This is ticket three as a JSON display of the stored Atlas document. Underscore id is three, ticket ID is three, assignee ID is null, and status is new. PyMongo reads it into a Python dictionary, where the unassigned value appears as None.

One document represents one ticket. Assignee ID is a reference to a staff identity; the staff document is stored separately. Changing from a table-shaped display to a JSON-shaped display does not create a relationship or assign the ticket.

These documents are already stored in Atlas. Later, Cell zero eight serializes them with Extended JSON so the export can retain BSON type information on a round trip. Ordinary display JSON and a typed backup artifact serve different purposes.

[Sources]
- Notebook 09, document conversion.
- Course textbook, Chapters 9, 10, and 15.

## Slide 14

Cell zero seven sends this aggregation to Atlas. It starts from tickets, matches active statuses, and groups by assignee ID. Each input ticket contributes one through sum.

The result has three groups: null with one, Agent 201 with one, and Agent 202 with one. The final sort gives that order. Agent 203 has no group because no active input ticket carries that assignee ID. Group does not consult the staff collection to invent a zero group.

Compare this with the earlier report. Starting from staff and using lookup preserved every staff member, including Agent 203. Starting from active tickets and grouping preserves the unassigned category but does not list people with no tickets. Choose the starting population according to the question the report must answer.

[Sources]
- Notebook 09, Python grouping and MQL reference.
- https://www.mongodb.com/docs/manual/reference/operator/aggregation/group/

## Slide 15

Cell zero eight exports the ordered source documents to a temporary Canonical Extended JSON file, reads that file back, and inserts the decoded documents into this run's separate restore collection. The first comparison checks that the restored documents equal the source documents.

Then the cell deliberately changes only the restored copy: ticket one's status becomes resolved. Both collections still contain four tickets. Comparing IDs and values now detects the mismatch, while a fresh source read confirms ticket one remains open there.

This is a small document-export exercise. The notebook keeps its source data idle during the export; it does not establish a consistent backup of a changing production workload. The temporary file also disappears with the runtime unless you retain it elsewhere.

A document file does not recreate every collection setting. The source has its ticket ID index and status validator; those require separate restoration steps. Inspect the index comparison printed by the notebook and state which checks this exercise actually performed.

[Sources]
- Notebook 09, isolated Extended JSON restore and deliberate wrong-value comparison.
- Course textbook, Chapters 8, 12, and 15.

## Slide 16

This Atlas notebook exercises queries, a transaction, validation and a document export. Other operational claims need their own tests.

For access, run as the intended identity and check an allowed action and an expected denial. For performance, compare the same query, data and result before and after an index. For recovery, check the separate target's records and the rules the application needs. For multiple stores, compare the authoritative IDs and values with the derived copy.

Use the relevant earlier lab when explaining Supabase row-level security or PostgreSQL lock diagnosis. This review does not reproduce either feature, and connecting to Atlas does not by itself test failover. In your demonstration, identify the environment and the exact operation that supports each claim.

[Sources]
- Course textbook, Chapters 6, 7, 8, 12, 14, and 15.
- Canonical final-project assignment.

## Slide 17

Cloudflare's published account of its July 2019 outage separates observed impact, the deployed rule, its expensive behavior, mitigation, and corrective work. The case concerns a web-security incident. Use its evidence structure when explaining your own query or restore investigation: show the input, observation, action, and limit. In a portfolio or interview, describe only work you actually performed; a four-ticket classroom result is useful evidence without being called production-scale experience.

For this class, connect the case to the experiment already on the screen. Use this case to interpret your own measurements. Keep classroom results separate from the company’s production system.

Source: https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/

## Slide 18

Now we shift to your Day 1 lab, the concept guide. This is what one looks like, and it all fits in a single README.

Look at the title: "Why an active ticket is absent from a staff report." It is a question, and a concrete one. It tells the reader which question the example answers. Under it, one sentence saying the example uses a lookup and one unassigned ticket. Then a section called Example and result, with the small setup, the query, and the output. Then Explanation, where you explain the preserved population and the example you changed.

Read the box at the bottom. Use this outline to document your own project. Your contribution is the explanation of a small change you understand. You could assign the unassigned ticket to someone else, add another staff member with no tickets, or compare the array-size and preserved-document counts. Or pick a different concept from the course entirely.

The second line of the box lists what else a reader needs: the tool, the run order, cleanup, one limit, and source credit. If your example uses this notebook, say that it runs in Atlas through PyMongo in Colab. Each of those can be one sentence. You do not need separate files for setup, evidence, and reflection.

[Sources]
- Week 15 individual GitHub concept lab.
- Course textbook, Chapter 15.

## Slide 19

Here is how to build the guide entirely in the browser. No terminal, and no Git installed on your machine.

Read the steps. Create a repository with a README, or open one you own. Open README.md and select the pencil icon. You need permission to change that repository. If you try to edit somebody else's, GitHub will offer to start a proposed contribution instead, and you do not need that.

Third step: code goes inside fenced blocks. Look at the example on the right. Three backticks and the word python, then the query on its own line, then three backticks to close the block. The language label tells GitHub how to color the code. It does not run the code, and it does not check that it is right. Run the example in its stated environment to check the result.

Then use Preview. Make sure the code stays inside its block, the expected result is clearly labeled, and your links work. Then Commit changes, with a message that says what you did. A commit records a version of the file. It does not turn a predicted result into an observed one.

If the repository is public, open the link while signed out to make sure it works. If you keep it private, give me access, and if you are not sure which account to add, ask me in class. And never put a password or service key in the README to make an example easier to run. Use a clearly marked placeholder.

[Sources]
- https://docs.github.com/en/repositories/working-with-files/managing-files/editing-files
- Week 15 individual GitHub concept lab.

## Slide 20

Here is the lab itself. It is individual work, and we do it in class.

Read the four lines. Choose one concept and a small example. You can start from the review notebook, or use another course exercise you completed. Change one input or query, predict what will happen, then explain the result in your own words. Use the prediction to identify which part of the query controls the result, then compare it with the output. Put the example and the explanation in one README. Then review the files before you share them: no credentials, no real personal data, and any cleanup touches only your example's disposable data.

If your guide is a worked explanation that you did not execute, label the result as predicted. That is a valid guide; a predicted result and an executed result should be labeled distinctly. And if you adapted course material, keep its credit and license notice.

Now the submission box. Submit one public or instructor-accessible URL in Brightspace, with one sentence naming the concept and the result. That is the whole submission. And if an account or accessibility barrier keeps you off GitHub, the lab allows a local Markdown or code file instead. Talk to me in class.

[Sources]
- Week 15 individual GitHub concept lab.

## Slide 21

This starts the Day 2 material: final demonstrations. Use the canonical final-project assignment to check the requirements. Check Brightspace for your slot during Week 15 or the final exam meeting.

Read the three lines. A user problem. A model and query you can explain. An operational decision you tested. That is the arc. Start with who needs what. For a support system, maybe staff need a current queue and a manager needs a workload summary. Show just enough of the model to explain one relationship or one document boundary. Then show a query whose result matters to that user, and say what one output row or document means.

Then show one operational decision: an index comparison, an allowed and denied access test, or a restore and how you verified it. Tie the decision to the workload, and state the limitation that matters.

Look at the second box. Present from your notebook, code, or prepared results. A new deck is optional. Keep a saved-output fallback in case the connection fails, and if you use it, say that it is a saved result. Never show a secrets page or paste a credential on the projector. A controlled result explained clearly beats improvising a risky account change in front of the room.

[Sources]
- Canonical final-project assignment, Presentation and Submission sections.
- Course textbook, Chapter 15.

## Slide 22

Here is one way to explain the review query: the support manager needs staff workload, including zero. I started from staff, matched tickets by assignee ID and filtered each array to active statuses. The result was one for Agent 201, one for Agent 202 and zero for Agent 203. Ticket three was active but unassigned, so I identified it separately in the backlog.

That gives the listener the need, the query choices, the result and its implication. A follow-up can then change one fact: what if a staff member has two active tickets, or ticket three gets assigned? We can follow the same pipeline and check the prediction.

Use your own project's records and observed output in the final demonstration. This paragraph is a worked explanation of the four-ticket review, rather than a script to copy unchanged.

[Sources]
- Notebook 09, report and counterfactual results.
- Course textbook, Chapter 15.

## Slide 23

The first resume bullet names a tool: used MongoDB in a database class. The second gives a reader something specific to discuss: diagnosed a zero-inclusive Atlas report using lookup and filtered arrays, then tested an assignment change to distinguish assigned work from the full backlog.

The actions and result come from the review. The environment is MongoDB Atlas through PyMongo in Colab. If you use this example, explain how lookup preserves staff, why an empty array has size zero, and what the transaction experiment changed. Use wording that corresponds to the work you completed.

You do not need an invented percentage to describe a useful technical result. Here, the result is a reproducible explanation of two different populations. If another lab provides a measured performance result, include the conditions and measurement from that lab.

[Sources]
- Course textbook, Chapter 15, portfolio and resume writing.
- Notebook 09, executed review example.

## Slide 24

STAR-R gives an investigation a clear order: situation, task, action, result and reflection. Here is the review in that form.

The situation was a backlog count of three while staff counts summed to two. The task was to explain the difference while preserving the correct assignments. The action was to trace the lookup results and test an assignment inside a transaction. The result was that the unassigned ticket explained the difference, and aborting the transaction restored the starting state. The reflection was that a whole-backlog report needs an explicit unassigned category.

The final part names a design implication, rather than repeating the result. Practice the outline using a piece of work you completed. Name the classroom setting, the observed values and the limit of the experiment, then prepare to explain the mechanism behind them.

[Sources]
- Course textbook, Chapter 15, STAR-R framework.
- Notebook 09, assignment and rollback experiment.

## Slide 25

Here is a typical follow-up: "What changes if ticket 3 is assigned to Agent 203?" Start with the changed assignment and follow its effect on each total.

Ticket 3's assignee becomes 203. Its status stays new, so it is still active. Now read the answer on the slide. Agent 203's count changes from 0 to 1, because lookup now finds a qualifying ticket. The assigned active total changes from 2 to 3. The active total stays 3, because no ticket changed status, and nothing was inserted or removed. Agents 201 and 202 keep their count of one each. And rolling back restores the earlier assignment and report: Agent 203 back to zero, and the assigned total back to two.

Look at the line at the bottom. Explain the mechanism, then identify the query or experiment that checks it. Here, that means running the report and the active-ticket query before, during, and after the transaction. Same queries, one deliberately changed fact.

Why does this matter in an interview? Because you do not have to produce some unfamiliar command on the spot. State your assumption, follow the data through the operation, predict the result, and name the test. If the question changes something your experiment did not cover, say so. Name the next test that would resolve that uncertainty.

[Sources]
- Notebook 09, controlled assignment experiment.
- Course textbook, Chapter 15, follow-up questions.

## Slide 26

Another classic interview question: "Would you choose PostgreSQL or MongoDB?" The answer starts with the workload, and then you actually say what the workload is. Look at the table.

First row: appointments share clients and time slots. Lots of shared facts, relationships, and rules about what is valid. So a reasonable starting design is relational tables, keys, constraints, and transactions. But be careful. Choosing PostgreSQL does not automatically stop overlapping appointments. You would still need an explicit scheduling rule, and you would test it.

Second row: variable form snapshots that are read as complete records. That access pattern fits a document model, as long as you define clear identity and validation, and think about how large the documents can grow.

Third row: both responsibilities exist. Then a second store might be justified, but only if its benefit pays for the synchronization and recovery work. You saw that cost last week in our incident, where a derived copy fell behind an accepted update in the source.

Now read the bottom box. PostgreSQL can store JSON. MongoDB can reference documents. So "my data is JSON" does not decide anything. A format label alone does not decide which system fits. The decision comes from query shapes, relationships, transactions, access, growth, and recovery. State your assumptions and your tradeoffs. That is a strong answer, even without years of experience running both systems.

[Sources]
- Course textbook, Chapters 9, 10, 14, and 15.
- Canonical final-project platform options.

## Slide 27

This table connects work you did in this course to responsibilities you will see in job postings. Read across each row.

Correct a report and verify its population: that is application support and data analysis. Test a permission boundary: database administration and security support. Compare plans and index costs: backend development and database performance. Restore and check a separate target: database operations and recovery. Load data repeatedly without duplicate identities: data integration and engineering.

The box at the bottom defines the scope of this comparison. These responsibilities overlap across roles. At a small company, one person might do all five. At a large one, they are split across teams. The O*NET profile for database administrators is a good reference for this vocabulary.

So here is how to use a posting. Pick one action it asks for and connect it to one specific piece of your work. If it says troubleshooting, name the incident you investigated and the query that supported your diagnosis. If a posting mentions automation, describe your repeatable import or restore and the part you tested yourself.

Your GitHub guide helps here. It is one small example you can discuss in depth, and depth in one clearly explained workflow gives a reader something real to evaluate.

[Sources]
- https://www.onetonline.org/link/summary/15-1242.00
- Course textbook, Chapter 15, skill matrix.

## Slide 28

Last slide. What do you learn next? Choose one skill gap in a role that interests you.

Read the three lines. Choose one skill to develop. Build one small experiment that addresses it. Describe the result and the next question it raises.

Look at the example. If a role asks for operational scripting, you could automate a logical restore into a disposable target, check known records and constraints, and report a failure clearly. Why is that a good project? Because it builds on a workflow you already understand, the restore check from slide 15, and adds exactly one new responsibility, automation. Start with the manual procedure. Know what can change, what must stay untouched, and what success and failure look like. Then automate one piece. A script that reliably reports a mismatch is useful even on a small dataset. Scheduling and monitoring can come later, as separate steps.

Keep the explanation next to the code: the environment, the input, the observed result, and the limit. If it fails, write down what failed and your next question. That record is an interview story.

Read the last line. Expand a workflow you can demonstrate. That has been the whole course: define what the data means, choose a mechanism, predict, and check the actual result. Syntax and platforms will change. That habit transfers. Thank you for a great semester.

[Sources]
- Course textbook, Chapter 15, next-skill planning.
- Course recovery and integration notebooks.

## Slide 29

The first video is a SQL reference for the same four-ticket problem. It uses a left join and counts of matching ticket IDs; our Atlas notebook expresses the staff report with lookup, filter and size. Compare which records each version includes. The other two videos show how to explain a result in a portfolio bullet and a technical presentation. Choose a thumbnail in PowerPoint Slide Show to play it. The weekly page includes the video files and subtitles; the PDF contains still images.

## License

Atilio Barreda dedicates the original course prose to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Source-specific notices control adapted material and external images. The transcript and the PowerPoint notes contain the same spoken script.
