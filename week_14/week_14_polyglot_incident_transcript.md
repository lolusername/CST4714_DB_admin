# Week 14: project decisions and incident response - Spoken Transcript

Spoken explanations synchronized with the PowerPoint speaker notes. Day 1 uses slides 1–23. Day 2 begins with lecture and instructor demonstrations on slides 24–38, followed by student work: the connection check from slides 24–26 and the incident lab on slides 39–40. Slides 41–47 support the short project clinic, slide 48 closes class, and slide 49 contains the three optional videos. Sources are in week_14_sources.md. Instructor preparation and pacing are separate from this transcript.

## Slide 1

Keep the final-project assignment open beside these slides. We are going to work through what you will build and how someone else will check it. The project is due Tuesday, December twenty-second. Brightspace has the submission link and your individual presentation slot.

I will use an equipment-loan tracker as a running example. A staff member wants to see who has each item and which loans are overdue. You can use a different scenario. The point of the example is to make the requirements concrete enough that you can recognize them in your own project.

After that walkthrough, we will examine a support ticket that shows different statuses on two screens. We will trace how that disagreement happened and try the relevant database operations in Atlas. On Day 2, the first half of class is lecture and instructor demonstration. We will explain the connection and incident examples together. Then you will complete the connection check and incident experiment yourselves, followed by a short clinic for your existing project package.

## Slide 2

Imagine handing your project to a person who has never seen it. They open the files, create the sample records, and run a query. What should they learn from the result? That is a useful starting point for deciding what belongs in the system.

For the equipment example, an open loan connects a borrower to an item and a due date. A query can show the loans that need staff attention today. The model gives that query reliable information to work with. Your explanation then tells the reviewer why you stored those facts together or separately.

This is an individual project worth forty percent of the course grade. A notebook or script is enough to demonstrate the work. You may build a website if it helps your scenario, but the grading focuses on the database model, queries, and operational decisions. You can complete the whole project using either Supabase PostgreSQL or MongoDB Atlas. Choose a scope you can finish, test, and explain comfortably.

## Slide 3

Suppose our equipment tracker has members, items, and loans. In PostgreSQL, a loan can hold foreign keys pointing to its member and item. A foreign key can prevent a loan from referring to a member who does not exist. A join can bring their names into the staff report. Those are useful reasons to choose a relational model.

In MongoDB, we could make a loan document that includes details staff usually read together. We would still decide which details to embed and which to reference. For example, a historical description captured when an item was borrowed may serve a different purpose from the item's current description. The choice depends on what the application needs to preserve and update.

Using both platforms adds another question: who owns each fact? If two copies contain a loan's status, we need a rule for keeping them consistent and repairing disagreement. Choose both only when you can explain the useful job each platform performs. A well-explained choice of one platform satisfies the assignment.

## Slide 4

Before drawing tables or collections, describe a task someone needs to complete. Our staff member needs to find overdue equipment and contact the borrower. That sentence already tells us several things. We need a way to identify the borrower, an item to identify, and a due date to compare with the date of the report. We also need to know whether the loan is still open.

Now try the same exercise with your scenario. Who uses it, and what decision are they trying to make? An inventory manager might need to find products below a reorder threshold. A club organizer might need to count registrations for an upcoming event.

Write one sentence you could use to explain your system to a classmate. Then name one result that would help that person act. We will use that result to evaluate the model and queries. You can revise the wording as the project develops.

## Slide 5

The scope here is deliberately manageable. The PostgreSQL path uses three to five related tables. The MongoDB path uses two to four collections. For either single-platform path, you need at least twenty realistic records across the whole dataset. A project using both platforms needs at least ten records in each.

Think about how the data supports your questions. In our loan tracker, some loans should still be open, some should have been returned, and some open loans should be overdue on the report date. If every loan has the same status and due date, an incorrect filter may accidentally return the same answer as a correct one.

You may write synthetic sample records yourself. Label them as synthetic. You may instead use a small public dataset and cite its source in the guide. Either way, inspect the values and understand what each record represents. The record count is a minimum. The variation is what lets you demonstrate that your queries distinguish the cases they are supposed to distinguish.

## Slide 6

Let's follow one loan through the model. It needs an identity of its own because a member may borrow the same item more than once. If we used only the member's ID as the loan's primary key, the second loan would collide with the first. A separate loan ID lets us distinguish those borrowing events.

For PostgreSQL, show the actual tables and column types, including primary keys, foreign keys, and integrity constraints. Explain a constraint in terms of the mistake it prevents. For MongoDB, show representative complete documents and explain a particular embedding or referencing decision. Optional validation can enforce rules you choose to require.

Every path also needs at least one justified index. We will discuss that in terms of a query shortly. If you use two platforms, show how the shared identifiers connect them and which system owns each fact.

Pick one relationship or document boundary from your own model. Can you explain what it allows someone to read or change, and what would become awkward if you arranged it differently?

## Slide 7

The assignment requires at least four meaningful queries. One must summarize or aggregate data, and one must answer an operational or administrative question. The equipment example gives us a way to see those differences.

Listing current loans returns one result for each qualifying loan. Finding overdue open loans narrows that set to the records staff should follow up on. For this example, we use December first, twenty twenty-six, as a fixed report date so that running the same seed data later still gives the same answer.

Counting open loans per member changes what a result represents. Now each result describes a member and a count. Joining loans to member and item names produces a report someone can read without looking up those IDs manually.

For your project, write the question above each query. After running it, explain what one returned row or document means. Check a few records by hand. A query can run without an error and still count the wrong thing, especially after a join. Your sample data should make that kind of mistake visible.

## Slide 8

An operational decision should connect to something your system actually does. Suppose staff frequently look up open loans for one member. An index explanation can name that filter and describe which indexed fields help the database find those loans. When you inspect the plan, report what the database chose for your dataset.

For access, identify who performs the action. Perhaps staff may update returns while a student account may only read its permitted information. Describe the concern and how your design responds. An administrator successfully reading the data tells us about that administrator's access. To check the student path, we would use the intended student identity and operation.

The reliability item asks you to explain a limitation with a consequence. A delayed reminder service, for example, might leave overdue loans unreported for a while even though the database contains the correct due dates. Explain what could happen in your system and how someone would notice.

Use your own results wherever you have them. When a check is still planned, say what you would run and what outcome you would expect.

## Slide 9

A recovery plan begins with the artifact you can actually produce. If you export a collection as JSON, you have a file of selected document data. You still need a way to recreate indexes and other required database behavior. If you choose a database dump tool, explain the scope of that tool and which configuration needs separate handling.

The assignment accepts a logical backup and restore route that works with your platform's free tier. Examples include PostgreSQL's pg_dump, MongoDB's mongodump and mongorestore, or a suitable export and import workflow. Choose a route you understand well enough to describe both directions.

Then write a verification checklist for the restored target. In the loan tracker, I would check some known loan IDs, compare their due dates and statuses, and rerun the overdue-loan query with the same report date. I would also inspect the indexes and any constraints or access rules that the application depends on.

Those checks give meaning to a successful restore command. If you test the procedure, record the result. The assignment requires the plan and checklist, so distinguish the tested steps from those you have yet to run.

## Slide 10

The reviewer should be able to find one clear starting point in your submission. Your package contains runnable code or a notebook with the model and setup, the seed data, and at least four queries. The seed records can be embedded in that code or supplied in a separate file.

Your project guide is normally four hundred to six hundred words, excluding code and output. A README or notebook Markdown cells can serve that purpose. Use it to explain the system and the decisions behind it. Include the recovery procedure there so the same guide also serves as the runbook.

Think through the order a new reader will follow. They need to know what the system does before they interpret the model. They need setup instructions before they can run the queries. Beside a result, tell them what it means. Put the recovery steps where someone can find them later.

You can keep all of that in a well-organized notebook. Separate overlapping reports add work without helping the reader navigate the project.

## Slide 11

You will give one demonstration lasting five to seven minutes in your assigned slot. Choose a query that makes the purpose of the system easy to see. For the equipment tracker, overdue loans would let us explain the user, the relevant fields, and the result in one continuous example.

Show enough of the model for that query to make sense. Then explain one operational decision and one lesson you learned while building or checking the system. Your notebook or code and results can be the presentation. Slides are optional.

Keep a saved result available in case the cloud connection fails. If you use it, identify it as output from a previous run. Before presenting, check that the screen and saved files contain no credentials.

Submit reproducible files as the default review path. A public GitHub repository is optional. Instructor access to a cloud project requires a specific arrangement. Supabase Free users can use the reproducible-files path. Brightspace will tell you when to present and where to submit your package.

## Slide 12

The rubric gives the data model twenty-five points. Queries account for twenty, and operations and reliability account for another twenty. Seed data and reproducibility are fifteen. The written explanation and the presentation are ten each, for a total of one hundred.

Use those categories to decide what to fix next. Suppose your model and queries already work, but your recovery guide ends at the export command. You have a specific gap in the operations section. Writing the restore steps and expected checks would make that part of the package more complete.

Suppose instead that your query counts every joined row as a separate loan and produces an inflated total. Correcting that result would improve the query evidence and the explanation built on it. Dependencies matter when you choose the next task.

Look at your current package and identify the unfinished item that most affects someone's ability to understand or reproduce it. What would you need to see to know that item is complete?

## Slide 13

Take a moment to write down your next project task. Make it an action you can check. For example, you might rerun the overdue-loan query against three known records, add the exact query to an index explanation, or finish the restore verification checklist.

Week fourteen's project work focuses on the index, access, recovery, and reliability requirements. Continue in the same package you have already started. The checkpoints help you finish the final assignment and create no additional project deliverables.

We are about to examine a case where a valid source update exists but the user still sees an old value. That gives the reliability discussion a specific problem to work with. As we follow it, consider whether your own project keeps copies of data and how you would decide which record to trust if those copies disagreed.

## Slide 14

Here is the situation. A staff member resolves a support ticket. The staff dashboard shows the new status, but the resident's page continues to show open. Both screens can be working correctly at the level of reading their own database. The problem lies in how the update travels between those databases.

In the written case, PostgreSQL accepts changes to ticket status. MongoDB holds a copy arranged for the resident page. We will trace a particular accepted update from the source to that copy.

For the executable exercise, we use four real collections in your existing Atlas Free cluster. They take the roles of source tickets, an outbox of recorded events, the resident view, and a separate rebuild candidate. PyMongo sends the commands from Colab to Atlas.

That classroom arrangement lets us inspect transactions and document updates directly. All four collections live in one cluster. The separate PostgreSQL system and messaging service belong to the written architecture case. Keep those two settings in mind as we compare the incident evidence with the operations we run ourselves.

## Slide 15

When two records disagree, we need to know which system has the authority to accept the fact. In this application, the staff action changes the authoritative ticket in PostgreSQL. If that accepted update says resolved, a stale resident page should be brought forward to match it.

The resident projection is a derived document arranged for the page's read. Keeping a convenient copy can make that read straightforward, but every accepted source change then creates work for the process maintaining the copy. If that process stops, the old document can remain readable for a long time.

We attach a source version to the copied status. For ticket one thousand eight, version seventeen follows version sixteen. That gives the consumer something concrete to compare when messages arrive in a surprising order. It also helps us describe how far the resident copy has progressed.

Ownership is a decision made for this application. PostgreSQL does not inherently own every fact, and MongoDB can hold authoritative data in another design. Here, naming the owner tells us which direction a repair should copy.

The ownership video on slide forty-nine illustrates this relationship. After it, we return to slide sixteen.

## Slide 16

Suppose the application handles the staff's request with two ordinary writes. First it commits resolved, version seventeen, in PostgreSQL. Then it sends the new status to MongoDB. There is a moment between those steps when only the source has changed.

Now let the second request time out. The application may show an error, but the earlier PostgreSQL commit still exists. The source accepted the staff's change. Returning an error to the browser does not undo that committed transaction.

Reversing the order creates a different partial result. If the MongoDB write succeeds and the PostgreSQL write fails, the resident copy can show a change the authoritative source never accepted. Putting the two calls next to each other in Python does not give them a shared transaction.

We need to account for that gap in the design. In this lesson, we will commit the source update together with a record of the work that still needs delivery. That record gives a later process something durable to retry. Before we examine it, we need to be precise about what a timeout actually tells the client.

## Slide 17

A timeout means the client reached its deadline without receiving the expected reply. Two different remote outcomes can produce that observation.

In one case, the request never reaches the database. Nothing changes. In another, the database applies the write, but the reply gets lost or delayed. The client sees a timeout in both cases, so the error alone cannot distinguish them.

That uncertainty matters when we retry. If the first attempt already set the status to resolved, repeating the same assignment may leave the status unchanged. If the request added one to a counter, repeating it may add a second time. We have to understand the operation's effect before choosing a retry policy.

In our supplied incident, we have stronger evidence than the timeout. A later read of the resident document still shows open at version sixteen while the source says resolved at seventeen. That read establishes the disagreement at the time of observation. We can also follow the event's identity through the consumer log to see which piece of work the retry refers to.

## Slide 18

These fields let us follow the same work across several records. Ticket ID one thousand eight identifies the business ticket. We expect to find it in the source, in the event, and in the resident document. That lets us line the records up for comparison.

The event ID identifies a particular accepted change. In this example, event one thousand eight, seventeen describes the move to version seventeen. If a delivery attempt fails and the system tries again, it should keep that event identity. Otherwise, three attempts could look like three different accepted changes.

The source version tells us the accepted order within this ticket's history. Eighteen comes after seventeen for ticket one thousand eight. Ticket one thousand nine has its own sequence, so comparing those tickets' version numbers would not tell us which changed more recently in real time.

For our code, the ticket ID is an integer, the event ID is a string, and the version is an integer. The complete data reference shows the records and field names. The fixture uses synthetic tickets and a single authoritative version sequence for each ticket.

## Slide 19

The outbox gives us a place to record the change that still needs to reach another system. In the written architecture, it is a table beside the authoritative tickets in PostgreSQL. One transaction changes the ticket and inserts its event into that table.

If the transaction aborts, neither change becomes committed. If it commits, the accepted ticket update has a corresponding event ready for later delivery. That is the boundary we will test in Atlas using source and outbox collections.

A relay then reads pending work and publishes it. A consumer receives the event and updates the resident projection. Those later actions can fail independently. For example, a relay might publish successfully and stop before recording that success. When it resumes, it may publish the same event again. The consumer therefore needs a safe way to handle repeated deliveries.

The outbox preserves the connection between accepting the source change and recording its outgoing work. We still need to monitor delivery and deal with delays or duplicates afterward. The optional video on slide forty-nine follows that path and previews the version guard. Then we return to slide twenty for the transaction itself.

## Slide 20

Open Notebook zero eight from the weekly materials. We will use your existing Atlas Free cluster and a database your database user may read and write. In Atlas Data Explorer, open w14_tickets to see the staff records. The other three collections are w14_outbox for events, w14_resident for the resident’s copy, and w14_candidate for the proposed repair. You’ll see those same names the next time you open the notebook.

Setup A prepares PyMongo in the notebook runtime. Setup B shows that runtime's public IP address. When Colab runs the code on Google's machine, that machine sends the database request. Add its displayed address as an exact slash-thirty-two rule in Atlas Network Access, and wait until the rule is Active. The address can change when the runtime changes.

Setup C takes the driver URI through a hidden prompt or configured secret and checks the connection and database access. Keep the URI out of notebook text and screenshots. If the check fails, follow the safe diagnostic category before continuing.

When you want a fresh experiment, Cell zero one clears these four practice collections and loads the starting documents. Read them before running the transaction. We need ticket one thousand eight at open, version sixteen, and an empty outbox so that the next result has a clear starting point.

The table shows all three starting source documents. In this fixture, underscore ID equals ticket ID. The status is a string, and the source version is an integer. The resident collection initially holds only ticket one thousand eight at open, sixteen. The outbox and candidate begin empty. Those are all the records needed for the first transaction.

## Slide 21

Follow the indentation in this cell. We start a session, then start a transaction within that session. The update receives the same session argument, which makes it part of that transaction.

The filter asks for ticket one thousand eight at version sixteen. The requested change would set its status to resolved and its version to seventeen. Then the code deliberately raises PlannedAbort before inserting an outbox event. As execution leaves the transaction block with that exception, the transaction aborts.

We catch that particular lesson exception outside the transaction block. That placement matters because the transaction must first see the failure. Afterward, fresh reads from Atlas show the stored outcome. Starting from Cell zero one, we should still find open, version sixteen, with zero outbox documents.

The update call ran, but its tentative change never became a committed source update. This is the behavior we need when accepting a ticket change and recording its event form one unit of work. A network or permission error is a different failure and needs diagnosis. Use the fresh reads to verify the planned rollback before moving on.

## Slide 22

Now we allow the same transaction to finish. The callback first asks to update ticket one thousand eight from version sixteen to seventeen. Matched count tells us whether a document met that expected-state filter.

If one document matched, we insert event one thousand eight, seventeen into the outbox using the same session. Its payload contains the ticket ID, resolved status, and source version seventeen. The event's own ID distinguishes this accepted change from later changes to the same ticket.

The call to with_transaction manages the transaction and may retry its callback after certain transient failures. For that reason, the callback here performs the database work that belongs together. An external action such as sending an email would need its own handling because the callback could execute more than once.

After the transaction returns, read both collections. The expected pair is resolved at seventeen in the source and one event in the outbox. On a repeat run after success, the source no longer matches version sixteen, so this callback has no new change to accept. That expected-state condition keeps the rerun from creating another version-seventeen update.

## Slide 23

This table follows ticket one thousand eight through four stages. Cell zero one gives it the initial open status at version sixteen. Cell zero two interrupts the transaction, so the source and outbox stay in that initial state. Cell zero three accepts resolved at seventeen and records its event. Cell zero four accepts a later closed status at eighteen and records a second event.

The source is now at eighteen, but we have not delivered those events to the resident collection yet. The outbox contains work that a consumer still needs to apply. Our notebook makes that delivery explicit in Cell zero five, so we can choose the arrival order and inspect the stored document after each attempt.

The paper incident captures an earlier observation at version seventeen. The notebook continues the same kind of story to a later accepted version eighteen.

When you return in a new runtime, run Setup A through C. Check the runtime’s current IP in Setup B, then reconnect to the same database. If w14_outbox already contains the two events we just recorded, you can go straight to Cell zero five. If either event is missing, run Cells zero one through zero four to reset the practice tickets and record both events.

## Slide 24

For the first half of today's class, I will explain and demonstrate the connections and incident operations. Then you will complete the two small labs yourselves. We will finish with a short project clinic and an exit check.

Begin with the machines involved. Your browser displays the notebook. Colab's runtime executes the Python code on a Google computer. PyMongo is the library that sends database commands from that runtime. Atlas runs the MongoDB server that stores the documents.

Installing PyMongo equips Python to communicate with MongoDB. It does not install a MongoDB server in the notebook. Similarly, Colab's Connect button starts or attaches the Python runtime. The database connection happens when our code contacts Atlas.

A notebook on your laptop could contact the same Atlas cluster. In that case, Atlas would see requests from your laptop's network. In Colab, it needs to allow the runtime's address. Localhost always refers to the machine running the code, so localhost inside Colab would refer to Google's runtime.

There are also two kinds of account here. Your Atlas website account manages the project. The database username and password let PyMongo authenticate to MongoDB. Keep that distinction in mind as we go through the setup.

## Slide 25

Keep Atlas and the connection notebook open in separate tabs. First, find your existing Free cluster and make sure it is available. Reuse the database user and authorized practice database from Week thirteen, normally cst4714_week13.

In the notebook, Cell one prepares Python. Cell two displays the current runtime's public IP with slash thirty-two. Copy that address into the Atlas project's IP Access List and wait for Active. Slash thirty-two allows that single IPv4 address. The Add Current IP button on the Atlas webpage can identify your laptop's network, so use the address printed by the notebook for this Colab connection.

Now choose Connect, then Drivers on the cluster, select Python, and copy the connection string beginning mongodb plus srv. Keep username or password placeholders in place. Cell three accepts the URI in a hidden prompt and asks privately for the missing database credentials. It handles special characters for those prompted values.

Check DATABASE_NAME, then run the connection cell. The code authenticates, asks the server to respond, and lists collections in the selected database. The next slide shows exactly what successful output looks like. If a step fails, use the safe diagnostic label so we can work on the relevant part of the connection.

## Slide 26

A successful connection check prints these four lines. Server ping tells us that the server responded. The database check calls list_collection_names using the configured database user, so it checks access to that database. An empty collection list can still be a successful result. This notebook does not print collection names and does not change any records. It also does not test write permission.

When it is your turn, submit a screenshot of this output or paste the four lines after your own successful run. Add three short sentences. Explain where Python runs and where MongoDB runs. Explain why Atlas needs the Colab runtime's IP rule. In the third sentence, explain what the ping and database checks establish and name one thing they have not tested. About sixty to one hundred words is enough for that explanation.

If your cell reports an error, share only its safe label, class, and code. Authentication points us toward the database credentials. Permission points us toward the selected database and role. Network or DNS labels lead to the current runtime rule, cluster, and hostname. Keep the URI and password out of the submission. We will complete this connection lab after the instructor demonstration.

## Slide 27

We have seen how the connection check works. Now I will use Notebook zero eight for the incident demonstration. Setup A through C reconnects to the same four Week 14 collections. If the two outbox events are there, I can begin with Cell zero five. On a first run, or when either event is missing, Cells zero one through zero four reset the tickets and record the events. Watch the output first. You will make the small delivery edits during the individual lab.

Our first delivery question is what happens when an operation repeats. Setting status to resolved twice leaves the same status as setting it once. We call that effect idempotent. Adding one to a counter twice gives a larger result than adding it once, so a duplicate delivery would matter.

Now consider order. Suppose the resident document already says closed at version eighteen. An old event arrives carrying open at version sixteen. Setting open repeatedly would be stable, yet that assignment would replace a newer accepted status with an older one.

That example explains why repeat safety alone is insufficient for our status copy. We also compare versions. Each event carries the complete status for its ticket at a source-assigned version. The consumer should apply it only when that version is newer than the version already stored.

## Slide 28

Start with the first dictionary. It identifies the resident document by its ID. When ENFORCE_VERSION is True, the next line adds a second condition: the stored source version must be less than the incoming event's version. Both conditions must match.

Suppose the resident currently holds version sixteen and the incoming event carries seventeen. Sixteen is less than seventeen, so Atlas can apply the update. Dollar set assigns the incoming status and version together and records the event ID. If the same event arrives again, seventeen is no longer less than seventeen, so the filter matches nothing.

These are Python dictionaries because we are writing Python code through PyMongo. They describe the filter and update sent to MongoDB. The resident document itself is stored in Atlas.

After update_one, the code prints matched and modified counts, then calls find_one to read the stored document. That fresh read shows what a later reader can retrieve. Each run of this exercise resets the practice resident document to open at sixteen before delivering the list. That reset lets us compare different guard settings from the same starting state.

## Slide 29

Let's follow every delivery in the default order. We begin at open, version sixteen. The first event carries resolved at seventeen. It is newer, so the stored document becomes resolved at seventeen.

The second event is the same seventeen again. The current version already equals seventeen, so the guarded filter matches nothing. The following read still shows resolved at seventeen. Next, the old sixteen arrives. Its payload says open, but the stored seventeen is newer, so the document again stays unchanged. Finally, eighteen arrives and advances the resident to closed at eighteen.

Now imagine running that same order with the guard disabled. The old sixteen would temporarily set the resident back to open. The final eighteen would then set it to closed again. If we looked only at the final line, we could miss the incorrect intermediate state.

That is why the notebook prints a read after every delivery. A resident could load the page between those writes and see the regression. In the individual experiment, you will move sixteen to the end. That arrival order makes the stale write visible in the final result as well.

## Slide 30

Here the order is seventeen, seventeen again, eighteen, then sixteen. The event payloads are unchanged. We are changing when the older event reaches the consumer.

With the guard enabled, the first seventeen applies. The repeated seventeen has no newer state to offer. Eighteen then advances the resident to closed. When sixteen arrives last, its filter asks whether the stored eighteen is less than sixteen. That condition is false, so the resident remains closed at eighteen.

Disable the guard, and every event can assign its status to this ticket. The final sixteen then leaves the resident at open, version sixteen, even though the source has accepted eighteen. That final read exposes the stale-write bug.

Notice what decides recency here: the source version. We have not defined closed as a permanently higher status than open. If the source legitimately accepted a reopening at version nineteen, the same guard would allow it. We follow the accepted history for this ticket rather than ranking status words. When you make the edit in the lab, keep the payloads intact so that arrival order and the guard are the only experimental changes.

## Slide 31

The event's meaning determines whether we can safely skip an earlier version. Our ticket events carry complete projected status. Closed at eighteen gives the consumer the status it should store at eighteen, even if seventeen has not arrived.

Consider a different kind of event that says add two. That instruction depends on the existing total. Starting at zero, an earlier event adds one and a later event adds two. Applying both should produce three. If the later event arrives first and we use the version guard to discard the earlier one, we keep only the addition of two. We have lost an effect required for the correct total.

An event saying the complete total is three has different semantics. It gives the consumer a value that already includes the earlier accepted changes. That is why a newer complete state can replace an older complete state in our example.

For increments, a design needs a way to handle duplicate effects and missing or reordered changes. It might require ordered replay or reconstruction from authoritative state. The optional extension explores that difference. The required lab uses complete ticket-status events, so keep that assumption attached to your explanation of the guard.

## Slide 32

This command writes the incoming version as eighteen so we can examine it closely. The first dictionary selects ticket one thousand eight only while its stored version is less than eighteen. The second dictionary sets closed, version eighteen, and the event identity in the same document operation.

Putting the comparison inside update_one matters when writers overlap. Suppose one worker is handling seventeen while another handles eighteen. If eighteen applies first, the older worker's filter will no longer match. If seventeen applies first, eighteen can still advance it. Under our complete-state and per-ticket version assumptions, neither order permits seventeen to overwrite an already stored eighteen.

A separate Python read followed by an unconditional write would leave a gap between the check and the change. Another worker could update the document during that gap. Here, MongoDB evaluates the filter as part of the atomic document update.

The result counts describe the write attempt, and find_one reads the resulting record. This operation coordinates the fields of one MongoDB document. The source transaction and any messaging acknowledgment are separate operations. We initialize the practice document beforehand, so this command does not request an upsert.

## Slide 33

A matched count of zero means no document satisfied the whole filter. To understand why, inspect the current document and the conditions we sent.

If ticket one thousand eight already holds version eighteen or newer, rejecting an incoming eighteen is expected. Repeating it cannot advance the resident. If the document is absent, however, the same zero leaves a resident with no record at all. That case needs an explicit initialization procedure using a complete verified source state.

There is a third possibility: the document claims version eighteen but contains the wrong status. The less-than condition rejects eighteen again, so ordinary redelivery cannot correct that corrupted value. We need to compare the actual source-owned fields, which we will do in reconciliation.

Adding upsert to the version-filtered operation does not resolve all these cases. An existing newer document can fail the version condition while still occupying the same unique ID. The attempted insertion can then collide with that ID.

Treat zero as an observation to interpret. Check whether the record exists and whether its values agree with the source before deciding to ignore an event, initialize a record, or repair a mismatch.

## Slide 34

Return now to the supplied incident timeline. This evidence describes PostgreSQL and MongoDB as separate systems. At fourteen oh three and twelve seconds UTC, the source accepts resolved at seventeen and records the event. A second later, the relay marks it published and the consumer logs receipt.

That receipt matters. It places this event inside the consumer's work, so we can investigate what happened after delivery. The projection write times out, and the consumer queues a retry. At fourteen oh four, the retry worker pauses because its database credential has expired.

Five seconds later, a resident read still shows open at sixteen. That later read confirms the stale projection at the observed time. The timeout by itself left the stored outcome uncertain.

Our immediate obstacle is the paused retry worker's access. We also need to find out how much work accumulated while it could not proceed. Other tickets may depend on the same consumer. The timeline gives us a reason to inspect that queue rather than assuming the first reported ticket is the whole incident.

The triage video on slide forty-nine follows these boundaries. It runs for one minute and twenty-four seconds. Afterward, we return to slide thirty-five to discuss the repair.

## Slide 35

The first repair addresses the blocked worker. Restore its approved database access through the appropriate operational process, then let it resume the recorded work through the version-checked handler. That gives pending events a path to the resident collection again.

Afterward, compare the projection with the current authoritative ticket. The word current matters. Our report observed seventeen, but staff may have accepted another change during the interruption. If the source has advanced to eighteen, repairing the resident to seventeen alone would still leave it behind.

We preserve the staff's accepted source update. Changing PostgreSQL back to open would remove a valid change just to match an old display. The source record gives us the direction for bringing the resident copy forward.

Then inspect other pending tickets and how long work has been waiting. A recovered worker can resume while a backlog still leaves some users with stale pages. Recovery needs evidence about that remaining work as well as this ticket.

For the assignment, describe this credential repair as a proposal based on the supplied incident. Your direct experiment is the Atlas delivery test. We will use its broken and repaired reads to explain the version rule we actually exercised.

## Slide 36

Cell zero six prepares several known problems so we can test a comparison. Ticket one thousand eight keeps the result of your delivery experiment. The cell deliberately leaves one thousand nine out of the resident collection, gives one thousand ten the wrong status, and adds ticket nine thousand nine hundred ninety-nine without a corresponding source ticket.

Count the documents. The source has three and the resident has three. The missing record and the unexpected record cancel in that count, which explains why the totals agree despite the problems.

Now compare identities and values. One thousand nine is missing. One thousand ten says open at version seven while its source says resolved at seven. Even the version matches in that case, so we must compare status too. Nine thousand nine hundred ninety-nine has no source counterpart.

After a repaired delivery run, those are the three discrepancies. If one thousand eight still holds the broken result, it adds a fourth. Python performs the comparison on documents read from Atlas. We compare the business fields the source owns, status and source version. The resident's last-event metadata serves a different purpose and is not part of that business-state comparison.

## Slide 37

Cell zero seven builds a separate candidate collection. It reads the source tickets, takes their ID, ticket ID, status, and source version, then writes those fields into the candidate. The current resident collection stays available while we inspect the proposed replacement.

Next, the cell reads the candidate back from Atlas and compares it with a fresh source read. Same IDs checks which tickets exist. Same owned field values checks their statuses and versions. An empty remaining-mismatches list means those comparisons found no differences in the exercise.

The cell also compares the before and after source reads and checks that the resident collection is unchanged. Those observations describe this run. They give us a verified candidate without switching any reader to it.

In a production rebuild, we would also need a plan for new source changes arriving during the copy. We would need to preserve any fields another system owns and coordinate the point when readers begin using the replacement. Our small exercise stops before that cutover.

When you finish, Cell zero eight closes the client connection. The Atlas documents remain stored for inspection. The optional cleanup separately names the four practice collections and asks for confirmation before removing them.

## Slide 38

Netflix's DBLog article gives us a larger example of the same ordering concern. It describes capturing committed database changes and processing chunks of a table dump while changes continue to flow. A downstream copy may therefore receive information taken at different points in the source's history.

Imagine a rebuild reading an older snapshot of a ticket while a newer status change is already on its way to the destination. If the older snapshot arrives last and replaces the newer value, the rebuild can move the destination backward. That is the kind of interaction the article's design has to control.

Our notebook isolates a much smaller problem so we can inspect every document and delivery. DBLog has its own mechanisms for coordinating logs and dumps. The useful connection is the need to explain which state is authoritative and how old snapshot data interacts with newer changes.

When you read an engineering case like this, follow one record through the design. Ask what happens if its source changes during a rebuild and what evidence would show that the destination has caught up. Those questions connect a published system to the behavior you can already observe in our experiment.

## Slide 39

Now work individually on the incident lab. The connection check and its three-sentence explanation were the separate Lab 2 activity. Here, you will produce the observations for the Lab 1 incident response.

Find deliveries in Cell zero five. Move event sixteen to the end so that the list contains seventeen, seventeen again, eighteen, then sixteen. Keep the event documents unchanged. Run once with ENFORCE_VERSION set to True and inspect the final Atlas read.

Then set it to False and rerun. Record the final status and version from this broken run. Restore True and rerun again, recording the repaired result. Each run resets the practice resident document to the same starting state, which makes the comparison meaningful.

If the edit creates a Python syntax error, check the commas and the list's closing square bracket. The loop and event payloads can stay as supplied. Once both runs complete, use the reconciliation example to choose a broader incident check and write the single response described on the next slide.

## Slide 40

Submit one Brightspace text response for the incident lab. Start with the user impact: explain the disagreement between the staff's accepted change and what the resident sees. Use the supplied timeline to identify where progress stopped, then propose the repair.

Include the final status and version you observed with the guard disabled and after you restored it. Those values should come from your own final Atlas reads. Explain how the late event caused the difference. Then name one broader check you would make before closing the incident, such as other queued tickets or the age of pending work, and explain why it matters here.

Keep the proposal and the observed experiment clear. We diagnosed the expired credential from the provided evidence. We directly tested the delivery behavior in our own practice collections.

This is individual work with one text submission. Your notebook is the working material. You do not need to attach it or create a separate timeline. For the separate connection lab, submit the safe success evidence and its three-sentence explanation.

## Slide 41

Open your existing final-project package. We have now used a connection check to establish access and an incident experiment to examine stored results. Use that same habit of checking a specific operation when you choose today's project work.

If your main query already returns the expected answer, look at the operational requirements around it. Perhaps the index explanation needs its actual query and plan. Perhaps the recovery instructions describe an export but stop before restoring and verifying it. Choose the unfinished item that most limits the package's usefulness to another reader.

The following slides offer examples for access, index choices, recovery, and the demonstration. Work in your existing notebook, code, or project guide. The final-project assignment remains the requirements source, and a project using only one platform remains a complete option. Today's clinic helps you finish that package and creates no additional submission.

## Slide 42

For an access check, begin by naming the identity that makes the request. An administrator's successful read establishes that the administrator can read. To examine the application's reader role, use that role to perform the intended read.

Then consider the boundary you want to enforce. If that reader should have no write permission, a write attempt on disposable project data should fail for the expected permission reason. A connection timeout would tell us something different, so inspect the failure category before calling it an access-control success.

An integrity rule also has a different job. Rejecting an invalid due date or missing required field protects the data's form. Access control determines which identity may perform the operation.

For Atlas, distinguish the account used to manage the project from the database user in the driver connection. For Supabase row-level rules, use the intended authenticated application user. Keep credentials off the screen. In your guide, describe the identity, operation, and observed result in enough detail that someone can understand the boundary you checked.

## Slide 43

Choose the query before choosing the index. If the workload finds a resident's recent open tickets, identify the equality filters and requested ordering. Those operations explain what the database needs to locate and arrange.

Keep the query parameters and dataset fixed when comparing plans. Otherwise, a different result size can explain a difference you might mistakenly attribute to the index. Check that the query still returns the same records.

In MongoDB, inspect the selected plan and distinguish returned documents from documents and index keys examined. In PostgreSQL, distinguish planner estimates from actual execution results when those results are available. Timing can be useful, but a single faster run may reflect caching or other conditions.

With a small class dataset, the database may choose a scan. Record that observation and explain the intended access pattern. Also acknowledge that an index uses storage and adds maintenance when indexed values change. A useful clinic improvement is to put the exact query, its observed plan, and the reason for your index together in the existing guide.

## Slide 44

If you test your recovery plan, restore into a separate target so you can inspect the result while keeping the original available. Begin with records you understand. Check their IDs and selected values, then rerun a familiar query whose expected answer you can explain.

The reconciliation example showed why a matching record count is insufficient. A missing record and an unexpected record can leave the total unchanged. Comparing identities and values gives us stronger evidence about what survived.

Also inspect the database behavior your application needs. A records-only JSON or CSV export does not recreate indexes, validators, roles, or policies. Your recovery instructions should include separate steps for the objects your chosen artifact omits.

Record the restore command and any observed duration as evidence of that particular run. If the procedure remains a plan, label it accordingly and explain the expected checks. The final project requires a logical backup and restore plan with a verification checklist. Today's work can make one part of that plan specific enough to follow or turn a planned check into an observed result.

## Slide 45

Recovery across two stores begins with their ownership rules. In our incident architecture, PostgreSQL owns ticket status, so a rebuild of the resident status copy starts from the authoritative source. Restore that source in isolation, reconstruct the fields it owns, and compare the candidate's IDs and values before coordinating reader access.

Now suppose MongoDB also contains resident comments that PostgreSQL never stored. Rebuilding ticket status from PostgreSQL cannot recover those comments. They need their own recovery source. Identify that distinction field by field when necessary.

The timing of backups matters too. A PostgreSQL dump taken before an accepted update and a MongoDB dump taken afterward can each be valid files while representing different application states. Restoring both requires a plan for reconciling that difference.

Apply this to the platform choice you actually made. For a one-platform project, explain its recovery boundary and verification steps. If you chose both, explain which facts each preserves and how the recovery order respects that responsibility. You can keep the system small while being clear about what its backups can reconstruct.

## Slide 46

Rehearse the demonstration as a sequence someone can follow. Begin with the purpose and enough of the model to understand one query. Before running it, say what question it answers and what one result represents. Afterward, point to a result you checked against the sample records.

Next, explain one operational decision. You might show why you chose an index, how a permission boundary behaved, or what you checked after a separate restore. Connect the result to the claim it supports.

Include one lesson learned. A query you corrected or a limitation you discovered can make this concrete. Explain how you noticed it and what you changed or would check next.

Keep saved output available in case the connection fails. Identify when and where that result came from if you use it. You can present directly from the notebook or script, and slides remain optional. Practice the path once with credentials hidden so that the five-to-seven-minute demonstration stays focused on the database work.

## Slide 47

Choose one unfinished item you can make progress on during the remaining work time. Open the assignment beside your package so that the requirement and its evidence are easy to compare.

If a query returns the wrong count, trace a few records through it and correct the cause. If the index section only names an index, add the workload it supports and inspect the plan. If recovery instructions end with a backup file, continue through the restore target and the verification checklist.

Work on the earliest unresolved dependency. You may need to correct the sample data before a query result can be evaluated, for example. Write the result and any remaining limitation into the guide you already have.

As I come around, be ready to show the specific item you chose and the check you are using to evaluate it. Continue individually in the existing project package. At the end, you should be able to explain what changed and what your next action will be.

## Slide 48

Before we finish, choose one result from today's work that you can explain. If you completed the incident experiment, describe how changing the event order and version guard affected the document you read from Atlas. If you worked on the project, show the check you completed and what it established.

Keep the setting clear when you describe the incident later. The PostgreSQL-to-MongoDB timeline was supplied evidence. Our executable transaction and delivery experiment used separate collections in one Atlas cluster. We did not operate the case's production worker or messaging service.

If a connection or operation remains unresolved, state the last step that succeeded and the next check you need. Then identify your next project action. Follow Brightspace for the final-project review instructions and your assigned presentation slot.

## Slide 49

The three videos are short, silent, captioned illustrations. The first follows ownership of a fact. The second follows the outbox and version guard. The third traces the incident evidence and repair direction.

In the downloaded PowerPoint, start Slide Show and choose a thumbnail to play its embedded video. Use the return link below that video to continue the lesson. The weekly materials also provide the individual video files and subtitles. The PDF shows still images, so use the PowerPoint or video files for playback.

## License

Original course prose is dedicated to the public domain under CC0 1.0. Source-specific notices control adapted material and external images. The transcript and the PowerPoint notes contain the same spoken script.
