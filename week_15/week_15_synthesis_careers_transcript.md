# Week 15: Ticket Reports and Database Recovery - Spoken Transcript

The transcript follows the slide order and includes source references.

## Slide 1

A dispatcher sees three active tickets. The staff workload screen accounts for two. Start with the four records and ask who owns the remaining ticket. On Thursday, open slide 21. We’ll use the same records to decide whether a recovered copy can go back into service.

[Sources]

Week 15 review notebook, Cells 01–03 and 08.

## Slide 2

Start with the person who uses the data. A dispatcher needs to see every active ticket. A supervisor assigning work also needs to see who has no tickets. Which collection you start from changes the answer a report can give. Use the six questions on screen to connect that choice to a concrete check. For recovery, ask which ticket would disappear if its status in the restored copy were wrong.

## Slide 3

Open Notebook zero nine from the Week 15 page. This review runs against your real MongoDB Atlas Free cluster through PyMongo. Complete Setup A, B and C first: install and import the driver, check the current runtime IP and Atlas access rule, then enter the driver URI privately and confirm the ping. The notebook prints safe diagnostic labels if the connection fails. Resolve that step before running the review cells.

Open w15_staff, w15_tickets and w15_restored in the practice database. Cell one resets the example and loads three staff members and four tickets. When you reconnect to Atlas, these collections keep their names.

The table lists what we will execute: filters and projections, an aggregation report, transaction aborts, a validator rejection, grouping, and a typed document export with read-back. These are server operations on Atlas. Python supplies the dictionaries and displays the results.

Run the nine core cells in order. Closing the client ends the connection, but keeps the records in Atlas. The separate optional cleanup removes the three Week 15 practice collections. There is no notebook submission; use the review to prepare the individual concept guide.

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

Cell zero eight exports the ordered source documents to a temporary Canonical Extended JSON file, reads that file back, and inserts the decoded documents into w15_restored. The first comparison checks that the restored documents equal the source documents.

Then the cell deliberately changes only the restored copy: ticket one's status becomes resolved. Both collections still contain four tickets. Comparing IDs and values now detects the mismatch, while a fresh source read confirms ticket one remains open there.

This is a small document-export exercise. The notebook keeps its source data idle during the export; it does not establish a consistent backup of a changing production workload. The temporary file also disappears with the runtime unless you retain it elsewhere.

A document file does not recreate every collection setting. The source has its ticket ID index and status validator; those require separate restoration steps. Inspect the index comparison printed by the notebook and state which checks this exercise actually performed.

[Sources]
- Notebook 09, isolated Extended JSON restore and deliberate wrong-value comparison.
- Course textbook, Chapters 8, 12, and 15.

## Slide 16

The Week 15 fixture tests document validation, a transaction and a data-only restore. If you want to claim that access restrictions work, use the earlier lab that tested access under two roles. For an index claim, inspect a representative query plan. The four tickets give us enough information to check correctness. They give us very little information about performance under load.

## Slide 17

Cloudflare's published account of its July 2019 outage separates observed impact, the deployed rule, its expensive behavior, mitigation, and corrective work. The case concerns a web-security incident. Use its evidence structure when explaining your own query or restore investigation: show the input, observation, action, and limit. In a portfolio or interview, describe only work you actually performed; a four-ticket classroom result is useful evidence without being called production-scale experience.

For this class, connect the case to the experiment already on the screen. Use this case to interpret your own measurements. Keep classroom results separate from the company’s production system.

Source: https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/

## Slide 18

Tuesday’s lab takes one line of code. Use Cell 05, 07 or 08 as described in the weekly handout. Before running it, write down your prediction. Then name the record or count that helped you check it. You can write the explanation directly in your Colab copy or use the README example on screen.

## Slide 19

For students choosing GitHub, the pencil opens the README editor. Preview the explanation and make sure the code is readable before committing. Check that the instructor can open your link. Students using Colab can share a viewer link to the notebook instead.

## Slide 20

Use the Tuesday instructions on the Week 15 page. One accessible link and one sentence are the complete Brightspace turn-in. Thursday’s recovery exercise is individual practice with the same four tickets.

## Slide 21

Give the room the two counts and wait a moment before showing any records. A reasonable first answer is that nothing appears to be missing. Ask what the number four can tell us about ticket 1. It says nothing about whether that ticket is open. Today you will show the class how to test that distinction. Everyone will use the same records for individual practice.

[Sources]

Week 15 notebook, Cell 08.

## Slide 22

If you are connected to Atlas, point out the two handles in Cell 08: tickets and restored. The update_one call starts with restored. Ask which collection will change. Trace the three steps with your finger: the export captures the original state, the import recreates it, and the deliberate edit gives us a known recovery fault. The slide contains the setup if your connection is slow.

[Sources]

Week 15 notebook, Cell 08.

## Slide 23

Read the output in the order Cell 08 produced it. True is from the moment the copy was first loaded. False is from the second comparison, after the edit. The records are sorted by ticket ID before the comparison, so a different return order does not explain the failure. We still need to identify which field differs and why it matters.

[Sources]

Week 15 notebook, Cell 08.

## Slide 24

Cover the last row and give the class a minute to read the statuses. Ticket 2 is resolved in both places. Ticket 3 is new and unassigned, so the dispatcher must still see it. Ticket 4 remains open. The only changed value is ticket 1. Once the copy says resolved, unfinished work drops out of the dispatcher's queue.

[Sources]

Week 15 data reference and Cell 08, default resolved trial.

## Slide 25

This is an optional read-only cell to run immediately after the default Cell 08 trial. ACTIVE_STATUSES comes from Cell 01. find returns a cursor over matching tickets. The list expression pulls out just the ticket IDs, so we can see exactly which one has gone. The two iterations use the same filter and sort. Only the collection changes. If someone asks why the counts differ from slide 23, have them say what each count includes.

## Slide 26

Read the index lists at the end of Cell 08. The classroom source has a unique business key named unique_ticket_id as well as MongoDB’s _id index. A fresh restore target has only the default index. That matters for a future insert with a different _id and a duplicate ticket_id. A restored copy also needs the intended validation rules. The specific value resolved is legal. Even if the validator were present, it could not detect that this particular ticket should still be open.

[Sources]

Week 15 notebook, Setup C and Cell 08.

## Slide 27

Give students 40 minutes. First have them trace the default resolved trial. For the second trial they change only the replacement status in the restored.update_one call to in_progress. Each run starts from the saved source. Walk around and ask which result they expect to change. Both open and in_progress count as active. If someone reports that the two copies therefore match, ask them to read ticket 1’s actual status on each side.

[Sources]

Week 15 Day 2 recovery lab and Cell 08.

## Slide 28

Bring the room back to the two trials. With resolved, the queue loses an open request. With in_progress, the queue looks right but still misstates ticket 1’s status. Ask which check notices that second error. A defensible decision is to hold the switch, rebuild the copy from the saved state, compare the records, and run the dispatcher’s query again. Students write their own two sentences. There is no extra submission for this practice.

## Slide 29

The first video is a SQL reference for the same four-ticket problem. It uses a left join and counts of matching ticket IDs; our Atlas notebook expresses the staff report with lookup, filter and size. Compare which records each version includes. The other two videos show how to explain a result in a portfolio bullet and a technical presentation. Choose a thumbnail in PowerPoint Slide Show to play it. The weekly page includes the video files and subtitles; the PDF contains still images.

## License

Atilio Barreda dedicates the original course prose to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Source-specific notices control adapted material and external images. The transcript and the PowerPoint notes contain the same spoken script.
