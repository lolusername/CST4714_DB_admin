# Week 15: Ticket Reports and Database Recovery — Spoken Transcript

Each section contains the words in that slide’s PowerPoint Notes pane.

## Slide 1

Imagine you’re taking over the support desk. Your dispatcher says there are three active tickets. You open the staff workload screen, add up everyone’s tickets, and get two. Which number would you give your manager? I’d want to know what happened to that third ticket before I put either number in an email.

We have four records to work with today. We can follow every ticket by hand, then use Atlas to check our reasoning. By the time we’re done, you’ll be able to point to the exact ticket that explains the difference. We’ll use the same records on Thursday to answer a different question. If the database goes down and we recover a copy, how do we know the dispatcher can trust it?

## Slide 2

Think about the two people looking at our support system. The dispatcher wants to know which requests still need attention. The supervisor wants to know who has room to take another one. If I hand both people the same count, there’s a good chance I’ve left something out.

Those are the first two questions on this slide in practice. Who is making a decision, and what does one record represent? The other questions give us things we can actually test. Could the database accept a made-up status? Would we see a change made to a recovered ticket? Could another person repeat our check with their own account? Keep the dispatcher in mind as we work through the reports. That gives us a reason to care which records appear.

## Slide 3

Open Four Tickets, Two Different Totals from the Week 15 page and save a copy in Drive. Colab is where our Python runs. The tickets live in our Atlas practice database. When we call find, the Python driver sends that query to Atlas and brings the results back here.

Run Setup A to get the driver. Setup B shows you the database and the address of this Colab runtime. Add that address to your Atlas IP access list and wait until it says Active. Then use your database login through Setup C. Keep the connection string in your Colab secret or the hidden prompt. Once the connection succeeds, check the three Week 15 collection names before you run Cell 01. That cell resets the practice records. For Tuesday’s write-up, this same notebook is one of your two sharing options.

## Slide 4

Look at ticket 2. It has an owner, Agent 201, but its status is resolved. Should it appear in a list of work that still needs attention? Now look at ticket 3. It’s new and the assignee is null. Somebody needs to handle it, even though nobody has claimed it yet.

Circle the active ticket IDs. Our active statuses are new, open, and in_progress. That gives us 1, 3, and 4. Now circle the IDs of the agents who own one of those tickets. We have 201 and 202. Agent 203 is a real person in the staff collection, with no ticket assigned. That’s a different situation from ticket 3, which is a real request with no person assigned. We need both facts to survive the way we build our reports.

## Slide 5

The dispatcher’s question is the easier one to write. See the first pair of braces inside find? That’s a Python dictionary. PyMongo sends it to MongoDB as the filter. The dollar-in operator asks whether the stored status appears in our list of active statuses. Where in that filter do we require an assignee? We don’t. That’s why ticket 3 qualifies.

The second dictionary tells MongoDB which fields to return. We ask for ticket_id, assignee_id, and status. We hide the extra underscore-id field to make the output easier to read. Find gives Python a cursor, which we can iterate to retrieve the matches. We sort by ticket ID and collect this small result in a list. If you’ve predicted correctly, the three IDs on your page are 1, 3, and 4.

## Slide 6

Now I’m the supervisor. I need to see everyone on staff, including the person who could take that unassigned ticket. Let’s start with Agent 201. Which ticket documents have 201 in the assignee field? Tickets 1 and 2. That’s the first list MongoDB builds for this agent. When we keep only active tickets, ticket 2 drops out because it’s resolved. We have ticket 1 left, so our count is one.

Do the same thing for Agent 203. What belongs inside that list? Nothing. The empty brackets on the screen are a useful result. Agent 203 is still on our roster, and those brackets tell the supervisor that the agent currently owns zero active tickets.

## Slide 7

Follow one person’s document down this pipeline. Take 201. The lookup matches the agent_id on that staff document against assignee_id on the tickets and calls the resulting list assigned_tickets. The next stage builds a shorter list called active_tickets. Inside the filter, ticket is the name we gave the element we’re looking at. The two dollar signs in front of ticket refer to that element. Its status decides whether it stays in the list.

At the project stage, size asks how many elements remain. For 201, one. For 203, zero. The final sort puts the agents in a predictable order so we can check the rows against the roster. If a count ever looks surprising, stop before size and look at the ticket IDs in the array. They tell you exactly what you’re about to count.

## Slide 8

So what do we tell the manager? There are three active requests. Two have been assigned, and one is still waiting for an owner. We can name it. Ticket 3 is new, and its assignee field is null.

Suppose this dashboard showed only the three agents and their numbers. The supervisor could see that 203 has room, but where would they find the request to hand over? That’s why I’d put an unassigned count beside the staff report. Then I could click through to ticket 3. We haven’t changed any data or invented a new staff member. We’ve given the supervisor both pieces of information needed to make the assignment.

## Slide 9

Try tracing the picture from each end. Start at ticket 4 and you can follow its assignment to Agent 202. Start at ticket 3 and the line stops. We still have a ticket. It just has no owner. Now start from Agent 203. You can find the person, but there’s no ticket to follow. Those two dead ends describe different things, and the diagram shows us where each one belongs.

Here’s a prediction to carry forward. If we assign ticket 3 to 203 for a moment, which number on the dashboard must change? Which must stay the same? Keep your answer. We’ll test it inside a transaction shortly.

## Slide 10

Here’s a report that puts one active ticket beside 203. Someone might defend it by saying the staff counts now add up to three, exactly the backlog. My first question would be, “Which ticket is 203 working on?” We know the answer from the four records. There’s no such assignment.

The middle row explains how the query manufactured that one. Unwind kept a row for the person with an empty array, and the next stage added one for every row it saw. The last version makes the opposite mistake. It tests the joined ticket’s status after expanding the array. The empty case has no active status, so 203 disappears entirely. Counting the elements of each agent’s filtered array gives us the row the supervisor needs, with an honest zero beside it.

## Slide 11

Let’s give ticket 3 to 203 and see whose prediction holds up. I’m doing the assignment inside a transaction. Look for session equals session on the update. The workload query in the notebook uses that same session, so it can see the assignment we just made. Every agent now has one active ticket. The full backlog is still three. We changed who owns the work, and every ticket kept its earlier status.

Now the notebook raises an exception on purpose and leaves the transaction. MongoDB rolls the change back. How can we tell that it really happened? We read ticket 3 again outside the transaction. The assignee is back to None, and 203’s count is back to zero. That last read answers a different question from the earlier one. It tells us what actually stayed in the database.

## Slide 12

What if the first operation works and a later one fails? This time we assign ticket 3 to 203, then try to set its status to finished. Finished sounds perfectly reasonable in English. The database rule allows resolved for completed work, and finished isn’t on the list. Atlas rejects that write with validation error 121.

Before we read it again, who owns ticket 3? Both changes were in the same transaction. The error took us out of that transaction and the earlier assignment went with it. The fresh read shows a null assignee and a status of new. That’s a useful distinction when you’re debugging. The validator explains the error on the second write. The transaction explains why the first write disappeared too.

## Slide 13

Here’s what we just read, all four fields of ticket 3. The ticket ID is 3. MongoDB’s own underscore-id is also 3 in our fixture. The assignee field is present and its value is null. That matters. We know the request exists. We know its status is new. The missing piece is who will do the work.

When you inspect the same document in Python, you’ll see None where this JSON display says null. That’s how PyMongo represents the same value. Later we’re going to write the documents to a file and read them back, so the representation starts to matter. MongoDB’s Extended JSON format can carry type information that an ordinary JSON display leaves implicit.

## Slide 14

Here’s another way to account for the backlog. Start with the active tickets and make a pile for each owner. Ticket 1 goes in 201’s pile. Ticket 4 goes in 202’s pile. Ticket 3 goes in a pile labeled null. Each pile contains one ticket. That’s what the group stage on screen is doing, and the sum of one adds a count for each ticket that lands in a group.

Would you expect a pile for 203? Where would it come from? We started with tickets, and none of those tickets carries 203’s ID. This version is handy for finding unassigned work. The earlier staff query is the one I’d give the supervisor who wants to see everyone available for the next assignment.

## Slide 15

Imagine the original queue has gone offline. We’ve restored four tickets into another collection and someone says, “We had four before, and we have four now. We’re fine.” What does four actually tell the dispatcher about ticket 1?

In the notebook we export the documents to a temporary Extended JSON file, load them into the recovery collection, and compare them with the saved file. They match at first. Then we change ticket 1 to resolved in the copy. The original still says open. Either way the count is four, but a dispatcher using that copy would overlook an open request. You can see where Colab wrote the file by running print on EXPORT_FILE. The file lives in this runtime. A recovery plan for a real service also has to preserve its indexes and validation rules.

## Slide 16

I’d be comfortable saying we caught a bad restore in this exercise. I’d be much less comfortable promising the same database will stay fast when it has a million tickets. Our four records haven’t answered that question. What could we show someone who asked? We could run the same representative query before and after creating an index and inspect how much work each plan did.

You can ask the same kind of question about permissions. Being able to read tickets with my own database login tells me that my account has access. To test a restriction, I also need to try the restricted action under the intended role and observe the result. Each claim needs a check that could actually turn it down.

## Slide 17

Cloudflare published an account of its July 2019 outage. One useful thing about their account is that you can follow how they learned what happened. They describe what people experienced, trace the trouble to a particular deployed rule, and explain what they did about it. The people reading that account can see how the team arrived at its diagnosis.

We can do that on a much smaller scale. If I just say, “The restore failed,” someone else has to take my word for it. If I show ticket 1 in the saved records and in the copy, you can point to the changed field yourself. And if I tell you that our test never exercised the permissions on the restored collection, you know exactly what question is still open.

## Slide 18

For Tuesday’s lab, pick one line you can change and one result you can check. You could change the target agent in the transaction, include resolved tickets in the grouping query, or change the status written to the restored copy. Before you run it, write down what you think will happen. That gives you something specific to compare with the output.

Then explain the change in three or four sentences. Which input did you change? Which ticket, count, or field helped you decide whether your prediction held up? Your explanation can go in a text cell right under the code in your Colab copy. If you prefer a README, the outline on the slide shows how the same evidence fits there.

## Slide 19

If you’re using GitHub, open a README in a repository you own and click the pencil. See the three backticks on the slide? Put your example between two of those lines. Add python on the opening line so your reader can see the code clearly. Choose Preview before you commit. Can you see the whole query? Can you tell what result came back?

Copy the link to that README and make sure I can open it. If you’re using Colab, your equivalent step is to save your own Drive copy and share its viewer link. In either place, look over what you’re sharing for a connection string or password before you send it.

## Slide 20

Choose Cell 05, 07, or 08 and make one change. Save your prediction and your explanation beside the result so I can follow what you tried. In Brightspace I need one link, either to your Colab notebook or to your GitHub README, and one sentence telling me what changed and what happened.

If you’re wondering whether you’ve explained enough, try this before you submit. Put your finger on the exact line of output that convinced you. Could I find that same evidence from your sentence? If you’ve written “the number changed,” tell me whose number, which value you saw, and when you saw it. That’s what makes the result intelligible to somebody who wasn’t sitting next to you.

## Slide 21

It’s nine o’clock and you’re taking over the dispatch desk. A coworker has just brought the ticket system back after an outage. She phones you with some good news. “There were four tickets in the backup, and there are four in the recovered database. Can I send the team back in?” What would you tell her? I’d start with a question of my own. “When somebody opens the work queue, which requests are they going to see?” That’s the part of this recovery I’d want to be able to stand behind.

The good news is enough for me to keep investigating. I can thank her for the count and still ask her to leave the recovered queue off the dispatchers’ screens for a little longer.

Think about the two people on either end of that phone call. The person working on the database can see documents. She can count them, open one by its ID, and inspect individual fields. The dispatcher sees a screen built for a particular job. Somebody has written a query that decides what deserves a place on that screen. The dispatcher could spend an entire shift working through every item on it and never suspect that the database contains another request that should have been there.

Suppose it’s your request. You have the confirmation with a ticket number. You call for an update. Somebody looks it up by that number and tells you, truthfully, “Yes, I can see your ticket.” Meanwhile the team that’s supposed to act on it hasn’t seen it all morning. Those two observations can coexist. Looking up a known request and asking for all unfinished requests are different operations. If I want to test the system the team actually uses, I ought to try both.

This is where the timing of a cutover matters. A cutover is the point when we direct people or applications to work from the recovered copy. Before that point, we can inspect the copy while the dispatchers wait. After that point, a dispatcher might claim a ticket or mark a job complete in the recovered system. Now we have fresh work to account for if we decide that our recovery was bad. Finding a bad field five minutes earlier could spare the team a second round of recovery.

Today we have the luxury of a whole database small enough to put on one slide. We can follow the requests one by one. We’ll first see exactly what got saved. Then we’ll watch one value change and trace its effect all the way to a dispatcher’s screen. By the time that coworker calls back, I want to be able to say which ticket is affected, what the dispatcher would experience, and what evidence we’d need before we tell anybody to go back to work.

## Slide 22

The easiest way to get lost in Cell 8 is to use the word “backup” for everything on the screen. There are three places a ticket can be here. The first is the Atlas collection called w15_tickets. That’s where our source records live. The second is a file on the computer running Colab. The third is another Atlas collection called w15_restored. A change in one of those places doesn’t magically update the other two. Knowing which one you just inspected is a big part of getting the right answer.

Watch the path of a single request. Python asks the source collection for its documents in ticket number order. The driver returns Python objects. The notebook writes those objects to a file called tickets.extended.json. The name of the variable holding its path is EXPORT_FILE. If I print that variable, I can see the directory and the filename from my own run. Somebody else’s directory can have a different temporary name. If I print the text inside the file, I see the actual saved records. Those are two useful answers to two quite different questions.

Why bother decoding the file again? We already had the source documents in Python a moment ago. We read the file because we want to exercise the recovery someone would have to perform with that artifact. If we quietly inserted the documents we still held in memory, we could produce a perfect copy without finding out whether the saved file could ever be read back. Canonical Extended JSON gives BSON values a representation we can put in a text file. For instance, when you look inside, you may see an integer represented with a type label. The decoder uses that information to produce a value the driver can send back to MongoDB.

A temporary file also gives us a useful clue about where this exercise stops. If I close the runtime and lose that file, the path alone cannot bring the saved contents back.

The next two writes go to the collection named restored. Inside this class exercise the cell clears that designated practice target and inserts the decoded records. The source collection is still there. Now comes the line that’s easy to miss. After a successful comparison, the cell goes back to the recovered collection and sets ticket 1 to resolved. That line simulates damage. It gives us a fault whose timing and cause we know, so we can judge the checks we run afterward.

Here is a practical consequence. If I rerun Cell 8 from the top, I repeat the whole sequence. The cell makes the file again, reloads the target, and deliberately changes the copy again. I can see that initial successful comparison on every run and still finish every run with a damaged copy. When reading the output, I have to keep track of which moment each line describes.

## Slide 23

The first time through this output, it’s tempting to treat it like a single report card. There’s a True, there’s a False, and there are two fours. Which result wins? I’d put a time beside each observation. First, right after loading the saved records into the target, the notebook reads them back and compares them with what it decoded from the file. The answer is True. Later, after changing the status in the target, it reads the target again. That is where the two fours and the False come from. The earlier result and the later result can both be accurate.

Let’s start with the two fours. On the left, the notebook takes the length of the list decoded from the saved file. On the right, it takes the length of the list it just read back from Atlas. If I’d forgotten to load one document and done nothing else, this check would have caught it. Four on the left and three on the right would send me looking for the missing ticket. A count is cheap, easy to report, and can save time when the failure is that straightforward.

But how much do two equal counts tell us? Imagine someone gave you four envelopes marked one, two, three, and four, and asked you to put them in a box. If envelope three had been replaced by an extra copy of another envelope, you could still count four. Reading the labels would catch that exchange. Now imagine all four labels are correct but there’s a different letter inside envelope one. Even reading all the labels wouldn’t catch it. That last possibility is much closer to the mistake we’ve deliberately introduced here.

The comparison that prints False looks inside the records. It also needs a sensible way to pair them up. Suppose MongoDB returned the tickets in the order four, two, one, three on one read and one, two, three, four on another. Comparing the first item of one unsorted list with the first item of the other could make two perfectly good copies look different. Cell 8 sorts both reads by ticket ID. In this fixture each of those IDs identifies a distinct ticket, so the records line up.

We can do that comparison in memory because our whole example is four documents. If we were responsible for a much larger collection, reading every document into one Python list would deserve a separate design discussion.

We now have something stronger to tell the dispatcher. The target held four documents when we checked it, yet the saved and recovered lists agreed before the edit and disagreed afterward. That establishes when the fault appeared. The word False still doesn't tell us which customer would be affected. We have four small documents, though, so we can make the next question much more specific. Which ticket changed, and would the dispatcher still see it?

## Slide 24

I’m going to put myself in the dispatcher’s chair and go down the source column first. Ticket 1 is open. I still have work to do there, so I write down one. Ticket 2 is resolved. Its record is useful if the customer calls back, but I leave it off today’s worklist. Ticket 3 is new. Nobody has accepted it yet, which sounds like a pretty good reason for a dispatcher to see it. I write down three. Ticket 4 is open, so four goes on the list too. That gives me one, three, and four.

Now I’ll do the same job against the recovered copy. I come to ticket 1 and it says resolved. That word has a very specific consequence for this screen. There goes the first job on my list. Ticket 2 is still resolved. Ticket 3 is still new, and ticket 4 is still open. I end up with three and four. If I’m the person sitting at that second screen, there’s nothing obviously wrong with the two requests I can see. There’s no empty space labeled “a ticket belongs here.” I’d have to know which ticket to look for, or have another source to compare against.

There’s a distinction between an empty assignee field and an empty work queue that's easy to overlook here. Ticket 3 has no assignee. If I quietly add a condition that every ticket must already have an owner, I drop the very job that a dispatcher needs to assign. Someone looking at a personal worklist might reasonably see only tickets assigned to them. Someone working dispatch needs a different view of these same records. When we say that we checked the queue, it matters whose queue we opened.

What should go into a message to the support desk? “One ticket is missing” might lead someone to create a replacement document. That would give us a second record to reconcile and still leave the original one with the wrong status. I’d write, “Ticket 1 still exists in the recovery collection. Its saved status was open. Its recovered status is resolved, so the dispatch query leaves it out.” The technician who gets that message has an ID to look up and a field to compare before they change anything.

We were able to find all of this by hand because every ticket fits here. That’s a real advantage when learning to test a report. We already know what the answer should be independently of the code. If the next query returns something different, we can inspect the query as well as the data. It may be the filter that’s wrong. The fact that a program ran successfully tells us very little about whether it answered the question the dispatcher meant to ask.

## Slide 25

Here’s our hand calculation translated into a query. The little variable called q holds a Python dictionary. The outer field is status. Inside it, the dollar-in operator tells MongoDB to accept any of the values in our active-status list. That list contains new, open, and in progress. Think about what I would change if dispatch decided that a newly filed request should go through a separate intake screen. I’d have to revisit that list. I wouldn’t change the ticket numbers or the directory where we saved the backup. The definition of the screen lives in its selection rule.

The next line loops over two collection handles. On the first trip, collection points at the classroom source. On the second it points at the recovery target. Both trips use q. That detail matters because you could easily compare two answers to slightly different questions by mistake. If I used open alone on the first collection and all active statuses on the second, ticket 3 would come out differently even if its source and recovered values agreed perfectly. Keeping the query in one variable gives us one less moving part in this comparison.

Find gives us a cursor. We can think of it as a way to retrieve the qualifying documents from this particular query. Sort asks for ticket ID in ascending order. On the last line, Python walks the cursor and pulls the ticket ID out of each returned document. That’s why we see a short list of numbers rather than all four fields on every ticket. In this on-screen version, find can return complete documents and Python selects the ID for display. We could also supply a projection to find and ask MongoDB to return only the fields we need. Those two approaches can print identical lists while transferring different amounts of data.

What if I forget the sort? Membership might still be correct, yet seeing four before three could lead me down the wrong path if I compare the lists by position. What if I display only the lengths? I’d know that one collection yields three active jobs and the other yields two, but I’d lose the clue that points me to ticket 1. The modest choices in these four lines determine how easily the next person can investigate a failure.

We’ve now answered the dispatcher’s immediate question for this worked example. The query on the source produces one, three, four. The same query on the recovered records produces three, four. Here’s the limit of that test. Any edit that leaves a ticket on the same side of the active-status filter can slip past it. That’s worth remembering when we hear that a restored application “looks fine.” Which question did somebody ask it, and which mistakes could still give the expected answer?

## Slide 26

Suppose we repair the wrong status and every saved document once again agrees with the recovered one. The four records now look the way we want. Tomorrow another request arrives. Will the recovered system apply the same rules when the dispatcher tries to write a fifth record? The test we just ran read the four records already there. A rule about the next write has to live somewhere else, and that brings us to the last two lines of output in Cell 8.

Those lines list index names. On the classroom source, we expect MongoDB’s usual underscore-id index and another index called unique_ticket_id. On the freshly prepared recovery target we expect just the default index. The difference is easy to miss because our sample records use the same integer for underscore-id and ticket ID. That was a convenience when we made four classroom tickets. MongoDB still treats them as separate fields. A client could provide a fresh MongoDB ID and reuse a ticket number that the help desk already recognizes.

Why is that a problem? Imagine a customer quoting their ticket number on the phone and the search turning up two different requests. Which person should the dispatcher call back? Which request should an update by ticket number change? A unique index on the business ticket number lets the database refuse the conflicting write. In our notebook, Setup C creates that index with uniqueness enabled. Cell 8 prints the names it finds, which helps us spot a missing one. If I were reviewing an unfamiliar database, I’d also inspect the index definition. Someone could give an ordinary index a reassuring name. I’d want to see the indexed field and the uniqueness option itself.

Now consider the question underneath it about status values. If someone typed finished, would the application and the database agree on what that word meant? Our classroom ticket validator specifies the allowed values, and finished falls outside them. Earlier we saw what happened when a write attempted to use that word. Resolved, though, is an allowed value. The validator would have every reason to accept it. It has no access to a dispatcher’s private knowledge that a particular customer is still waiting for help.

That’s where the recovered file and the operating rules give us different kinds of evidence. For this ticket’s correct past value, I can refer to what we saved at the recovery point. For the protection against tomorrow’s duplicate ticket, I can inspect the index definition. For a future attempt to store a made-up status, I can inspect the collection options and test the behavior in an appropriate practice target. All three questions matter to the person authorizing a cutover. Let’s look at what could go wrong when we try to line the records up for those checks.

## Slide 27

Suppose we handed the backup to somebody on four index cards. The person reading the database has another four cards. In the first example their top card is ticket four. Ours is ticket one. Before we compare the writing on those cards, what would make them a pair? The ticket number. Somebody could shuffle either stack without changing a single fact about a support request. If we just put the two top cards together and circle every difference, we've invented an incident.

Here's how that translates into the query. Choose the field both systems use to identify the same piece of work. In this class it's ticket ID. Both sides have an integer there. Sorting both sides by that number makes the little four-row display easy to read. Matching the records by that number is what lets us say something meaningful about their status. In the first example, once we line them up, every number has a partner. We still have to read the contents to see whether they agree.

Now consider the middle example. The counts are still four. There's no recovered card for ticket three, and we have a recovered card for ticket nine. Where would you file those two observations? I'd put them on different lines of the incident report. We can establish that an expected ticket is missing and an unexpected one is present. We don't yet know whether someone changed an ID, whether two separate writes happened, or whether we're even comparing the correct collections. Calling ticket nine a replacement for ticket three would turn a guess into a fact.

Look at the bottom row. There are two copies of the business number two. Imagine putting the recovered cards in a Python dictionary with the ticket number as the key. When the second two goes in, it can replace the first entry without drawing much attention. Now the very tool we're using to investigate a duplicate may have hidden the evidence. A count of occurrences per ticket number would show two for ticket two and no entry for three. I'd keep the MongoDB IDs of both documents so somebody can look them up separately.

Once we've established that there's exactly one copy on each side for a particular number, the field comparison has a clear meaning. If ticket four says one thing in the backup and something else in the recovery collection, we know those values describe the same request. That takes us from a vague complaint about two reports to a finding another person could reproduce. It also gives us a reason to care about a database rule we saw in setup. If the business promises one ticket per number, what will stop a second document from quietly reusing that number the day after we reopen?

## Slide 28

Consider two documents we'd like to try in a disposable test collection. The first has a MongoDB ID of seven thousand one and a business ticket number of seventy. The second has a MongoDB ID of seven thousand two and exactly the same ticket number. A caller who phones the help desk and says, “I'm calling about ticket seventy,” has every reason to expect one answer. From MongoDB's point of view, though, those two documents have different primary identifiers. The ordinary index on underscore ID has done its job if it lets both through.

In our four-ticket fixture the two IDs have the same number in every document. That's convenient for reading the board. It's also the reason a weak test could pass. If I copied ticket seventy wholesale, including its MongoDB ID, and tried to insert it again, the default index alone could reject it. I might walk away convinced I'd restored the business rule. That's why the hypothetical second write has a different MongoDB ID. We deliberately make the one thing we're testing, the business number, the only key that collides. All the other fields would have to meet the collection's rules too.

There's already something useful we can read without writing anything. At the end of Cell Eight, the notebook prints index names. On the classroom source there's a name called unique_ticket_id. That's a good clue about which definition to inspect. A name is a label somebody chose. In the full index information I'd look at which field appears in the key specification and whether the unique option is true. I'd do that on the recovered collection itself. Reading the definition from the source tells me what I wanted; it can't tell me what the recovery target currently enforces.

Suppose the target contains exactly the four expected records, each ticket number appears once, and the unique option is absent. How can both observations be true? One is about the records that happen to be there at this instant. The other is about the next write the database would accept. This distinction matters in a busy help desk. A search by ticket number could suddenly return two different customers' problems. Choosing the first result would make the software look functional right up until somebody took action on the wrong request.

If a duplicate is already present, trying to add a unique index over that field can fail because the existing data violates the proposed constraint. The error tells us we have a business decision to make about the conflicting records. Automatically deleting one would discard information we might need. I'd preserve both documents, find out which request each represents, and correct the data with someone authorized to make that decision. Only then would a successful index build and a targeted test give the team the assurance it actually wanted.

## Slide 29

Someone setting up the new database might say, “I've got a validator on the ticket collection. That should stop a bad restore.” Let's decide exactly what evidence would support that claim. The validator on the source in our exercise requires four fields. They are MongoDB's own ID, the ticket ID, the assignee ID, and the status. The two identifiers must be integers of the supported BSON types. An assignee can be an integer or null. The status has to be one of the four values on this slide. Each of those choices answers a particular question about a document.

The first two rows differ in a way that can disappear on a crowded screen. In the first, the document includes the assignee field and explicitly says nobody owns the ticket yet. That's a normal request waiting for assignment. In the second, the field is missing altogether. Perhaps an export program stopped writing it after a field was renamed. The course schema will let the first one through if the rest of the ticket is valid. It will reject the second because the required field is absent. A blank-looking cell in a spreadsheet wouldn't tell you which case you had.

Now look at the quotation marks around two hundred one in the next row. A human can read those characters as the name of a staff member. The database sees a string where we promised to supply an integer or null. If that text came from a spreadsheet import, it might look exactly like the number in the row above it. Our report compares the stored owner to the numeric agent ID. A value that happens to look numeric on screen isn't enough. Checking the type right when a document comes in saves us from chasing a missing assignment later.

The last row is the interesting one for the dispatcher. Two hundred one is a valid integer. Resolved is a legal status. If that ticket really belongs to somebody else or is still waiting on a repair, the document can pass this schema and still tell a customer the wrong thing. There's no list inside this validator saying who was assigned to each ticket at the instant of the backup. There's no automatic reference check here that consults the staff collection whenever somebody writes an integer. The application and its reconciliation checks have work left to do.

This is why I'd ask for two pieces of evidence when someone says the recovered collection is ready. Read its actual validation settings so we know which future writes it will allow. Then compare the current ticket records with the approved source for the recovery. A perfectly well-formed document can disagree with that source. And before we decide which value to restore, we need to be clear about when that source was captured.

## Slide 30

Let's give our recovery a clock. At ten in the morning a complete export captures ticket seventy as open. Five minutes later the customer confirms that the repair worked, and a staff member records a legitimate change to resolved. At ten past ten the service goes offline. Our export contains open. A separate, reliable record of the accepted update says resolved. Which of those values would you put back? I can't answer that responsibly until I know what point in time the business wants to recover.

If my task is to reproduce the ten o'clock export for an investigation, open is the correct value. I want an exact reconstruction of what the file contained. Changing the recovered ticket to resolved would spoil that evidence. If my task is to resume dispatch as close as possible to the outage, the ten-oh-five decision matters. Reopening with open would put a completed job back on somebody's worklist. Same export, same record, entirely different consequences for a perfectly reasonable-looking repair.

What would I ask for before applying the later change? I'd want a record I could tie to ticket seventy that tells me the change was actually accepted. A customer's email asking to close the ticket and a successful database update are different events. A timestamp on a message may tell me when it was sent. It doesn't, by itself, tell me whether the write reached the database. A trustworthy record of the accepted operation, along with its sequence or version where one exists, gives me a stronger basis for reconstructing the later state.

Suppose someone else has already been working in the recovered copy while we're making this decision. Now the two sides can differ for three reasons. The original copy might have been wrong, an accepted change could be missing, or someone could have made a new change after recovery started. Overwriting the whole collection again might erase the very evidence we need to tell them apart. In a recovery drill I'd keep the candidate separate, preserve the original export, and decide explicitly which later changes to apply before I invite people to work in it.

Today's four-ticket exercise gives us a useful boundary. The supplied backup is the reference for the practice case, and we have no stream of later accepted updates to reconstruct. That makes a comparison against the saved records a reasonable decision in this room. It also tells us how to describe the result accurately to somebody outside the room. We showed that a candidate matched a known classroom snapshot. For the support desk in our ten o'clock example, I'd additionally want to know whether the five minutes of accepted work after that snapshot were recovered. That question belongs in the handoff even if all four document comparisons pass.

## Slide 31

Here's a new case about ticket seventy, this time involving ownership. In the backup, the owner is Agent 301. When I inspect the recovered collection, the owner is 302. I record that discrepancy and start writing an update to put 301 back. Before I finish, the operator on the next shift assigns the ticket to 303. My repair is now based on something that was true when I looked and has stopped being true. The database can handle both writes perfectly well and still leave the business with the wrong owner if I'm careless about my filter.

What would happen if I asked MongoDB to find ticket seventy and set the owner to 301? Assuming there's still one such ticket, the filter can match it. The update could overwrite 303, and I could announce that my repair modified one document. I've made the earlier and later records agree while silently undoing a decision I never inspected. That's a particular danger of using a backup as an answer key once other people are back at work.

I can make a narrower request. Find ticket seventy whose current owner is still 302, the value I actually saw during diagnosis. Only in that case set the owner to 301. MongoDB evaluates that condition as part of the single-document update. If the change to 303 is already stored, the condition fails. My result says zero documents matched and zero were modified. I haven't established that 303 is right. I've established that the condition I relied on no longer holds. My next step is to read the record again and find out which change the business intends to keep.

There's another way to get exactly the same two zeros. Suppose nobody intervenes. My first repair matches one document and changes 302 to 301. I immediately run the original repair again, still asking for 302. This time the filter can't find it because I already fixed it. The response is zero and zero again. That is why context matters. On the first attempt, two zeros can mean my evidence is stale. On a repeat after a successful repair, they're exactly what I expect. A fresh read distinguishes those examples. It can also tell me if the ticket disappeared entirely.

There's a limit to this little guard. It checks the field I named at the moment of the write. It doesn't prove the ticket never changed in the meantime, and it doesn't check an unrelated field. A system that tracks a version can include that version when the decision depends on a particular revision of the whole ticket. In the investigation ahead we'll use evidence we can actually see: the ticket number, the value we observed, what the backup contains, and what the database says after we attempt the repair.

## Slide 32

Let me show you the evidence you’ll have when your own investigation starts. Imagine you’re the second person to arrive on this incident. On your desk are a notebook, a backup, and a collection somebody has labeled recovered. Which one would you let me edit? That’s worth deciding before either of us runs an update. The backup is our reference for what these four tickets said at the time of the saved copy. The Atlas collection is the place where somebody thinks they have restored those facts. If we change the reference every time we find a disagreement, we can get perfect agreement on paper while making the recovered data steadily worse.

I have Notebook 11 open from the Thursday handout. When you save a copy in Drive, what you’re saving is the notebook, including the text where you’ll record your findings. The Python code runs in Colab. It reaches your Atlas cluster using PyMongo. Remember that distinction from our connection exercise? Here it has a consequence. If I disconnect this browser tomorrow, the recovered tickets can still be sitting in Atlas. If my Colab runtime goes away, the file I made on that runtime can disappear. The fact that I could see both in the same browser window doesn’t tell me who was storing either one.

A takes us to the correct database. The first cell prepares the driver. The next one tells me which database I chose and which runtime address needs access. Once that address is permitted, the last connection cell confirms where I landed. I want the database assigned to me and our practice collection, w15_dispatch_assignment. Connecting is its own operation. I haven’t written a ticket simply by establishing a connection. That’s why I can check the name before I let the preparation cell create any practice data.

B supplies the four records in the backup and prepares the recovered case for a first run. If I’ve already started, B can reopen the four tickets already in my practice collection. That matters if the runtime stops halfway through my work. Suppose I’ve repaired a single field and lost my connection. On reconnecting, I want to inspect the field that’s actually there. Automatically putting yesterday’s error back would destroy my best evidence about how far I got. The optional restart cell exists for a different decision. I have to choose it and explicitly type the word restart in capitals to reset this practice case.

When we reach the lab, you can use the printed records if your connection is slow. They contain the same four tickets from the backup and the copy. Say which route you used when you record a result. When I read “the update matched one ticket,” I want to know whether Atlas returned that number or whether you correctly predicted it from the record. Both are useful work. They answer slightly different questions about what happened, and that distinction matters in an incident report.

## Slide 33

Here’s a piece of saved ticket three. See the quotation marks around the three inside the little number wrapper? If you’ve used ordinary JSON, you might read that as the text character three. In Canonical Extended JSON, the dollar-number-int label tells the reader how to interpret what follows. The characters inside the wrapper carry the value of a BSON integer. The database driver’s JSON utility understands the wrapper and gives us a number we can use when we look up a ticket. In the rest of our notebook, we’ll refer to this ticket simply as ticket three.

Why go to all that trouble for a number that small? Imagine searching an Atlas collection for the text value “three,” or even the character “3,” when the stored field holds the integer three. You could get an empty result and conclude that a perfectly good ticket went missing during the restore. Instead of changing an ID until a search happens to work, I’d inspect how the backup encoded it and how the driver read it. The same general concern comes up with dates. A date that looks right on screen can still behave differently in a query if somebody restored it as ordinary text.

Now look at the assignment. We have a field named assignee ID and its value is null. We can say something specific about the record: there is an explicit place to record the owner, and this ticket hasn’t been claimed. A missing field would raise a different question about the document shape. The status field tells us new, so the ticket belongs in the dispatcher’s queue even though nobody has taken responsibility for it yet. If I silently filled in an agent while loading this record, the JSON might look tidier to somebody reading it. The supervisor would receive a false account of who had accepted the job.

There are two short commands on this slide because the path and the file contents answer different questions. Printing EXPORT_FILE tells me exactly where the file lives in this running session. Printing the result of its read-text method displays the saved characters. The backup-reading helper in B goes one step further and decodes those characters into records. When we compare a stored field with the backup, it’s those decoded values that we want. The name of a file is a useful lead if you need to find evidence. It doesn’t establish what values the file contains.

One last detail before using it as our reference: this lab constructs the small file from the known-good table you can see. We can therefore inspect all four original records ourselves, including their identifiers and types. In a service with thousands of cases, somebody would have to establish which export they selected, when it was captured, and why it was the right reference. Here that question is settled for us. What remains open is whether the recovered collection still agrees with it.

## Slide 34

Before fixing anything, I want to give an honest answer to one person’s question. Our dispatcher wants to know which requests are still on the screen. C gives us two ways to look at that. The first line counts every saved document and every document in the recovered collection. There are four on each side. Then we apply the actual rule the dispatch screen uses. A ticket qualifies if its status is new, open, or in progress. The rule applies even when the owner is null. Four records exist, three qualify, and their numbers are one, three, and four.

The queue we’re talking about here is a list of ticket numbers. Those numbers answer a particular question: which jobs can dispatch see? Sorting the IDs makes the two lists easy to read side by side. The notebook also reads the assignee for each active ticket because a supervisor needs a second report. That report will put the ticket numbers under the agents who own them. For now, if I see one, three, four on both queue lines, I can say something precise. The recovered queue contains the same ticket numbers as the saved queue under our definition of active.

Notice precisely where our evidence runs out. Let’s invent a ticket outside our case, number ninety. If it moved from new to open, would ninety still appear in a query that accepts either status? Yes. Would a person who needs to know whether somebody has begun reviewing the request get the same information? They might make an entirely different decision. Or suppose the owner on ninety changed but its status stayed open. The database never consults the owner to decide whether to return this ID. A person looking only at the queue IDs could come away with complete confidence about a field they never compared.

That’s why I’d keep the actual lists beside a result. A single word like “passed” loses detail that another person may need when the next call comes in. Tomorrow someone might ask, “Did you check ticket two?” With the lists and the rule, you could explain that you examined the backup and deliberately excluded two because it was resolved. If you kept only the word passed, we’d have to reconstruct which check you meant, whether it included resolved work, and whether it compared individual ticket numbers or just the length of the lists.

So we can give dispatch an interim answer already. For this four-ticket case, the recovered query returns the expected active ticket numbers. A supervisor choosing the next agent has asked a separate question that we haven’t answered. I’d keep that first result visible even if the assignment report uncovers a problem. A discrepancy in another field won’t make this earlier result untrue. It will tell us why approving a switch on the strength of this one result would have been premature.

## Slide 35

Let’s build the supervisor’s screen on a different shift so you can still investigate your own records. This shift has just two agents, 310 and 311. Ticket 710 is open and belongs to 310. Ticket 711 is in progress and also belongs to 310. Ticket 712 is new and nobody owns it. Ticket 713 has already been resolved. Our dispatcher sees three rows. Our supervisor needs enough detail to decide who has room to take 712. What information would I lose if I gave that supervisor only the number three?

Start by applying the active rule. It takes 713 out of the calculation. That matters even if a name is still attached to it. Assignment history tells us who handled a ticket; the supervisor asked about work that still needs doing. Then group the remaining records by the field that identifies the owner. Two of the records carry 310, so the count for that key is two. One record carries null, so the count for unassigned work is one. We have accounted for every active request, including the one the supervisor needs to assign.

There’s still something missing from that first query result. Where’s 311? We know this person is working the shift because we have a roster. No active ticket carries that agent’s number, so a query starting from tickets alone has nothing it can place in a group for 311. To produce the screen the supervisor actually needs, we can start a tally with zero beside each person on the roster and a separate entry for unassigned work. Then we fill in the counts the query found. A zero beside 311 now has a useful meaning: this person is on the roster and currently has no active request assigned.

Here’s a small test I like for that design. Imagine 710 moves to 311 and its status stays open. The dispatcher still sees three requests, and the total assigned to people is still two. Which number changed? The count for 310 fell from two to one and the count for 311 rose from zero to one. A comparison of the overall totals would approve either version. The supervisor deciding who should get 712 might act differently depending on which version they saw.

Now I can look at the two screens as a supervisor would. If our shift has 310 and 311, it’s useful to see the actual ticket numbers beside those names. A difference in the totals tells me one agent gained a job and somebody else lost one. The IDs tell me which request to open next. Even when the totals happen to match, swapping two agents’ tickets would send people to the wrong jobs. The report in the lab supplies those lists. Reading the right entry is a meaningful decision. I can use the same printed evidence whether I’m working in Atlas or tracing the handout.

## Slide 36

Stay with our other shift for one more example. The saved ticket says 710 belongs to 310. Suppose I open the recovered ticket and find 311 there instead. I’ve checked that this is the recovery candidate, I’ve checked the saved value, and for this exercise I know nobody approved a later reassignment. I want to put 310 back. Before sending the update, I’d write down two facts side by side: the value I expect to find right now and the value I intend to leave behind. Those two numbers have different jobs in the repair.

My filter asks for ticket 710 with an owner of 311. The update sets its owner to 310. On the first attempt, the database reports that one document matched and one document changed. What can I tell my supervisor at this point? The command found a document meeting both conditions and changed it. To tell the supervisor who will appear on the screen, I still want a fresh read. I query 710 by ticket number and inspect the stored owner. If the result says 310, I can write that observed value beside the receipt.

Now imagine I send the identical command again immediately. The ticket still exists, but my original condition asked for an owner of 311. That condition stopped being true precisely because the first repair worked. Zero matched and zero modified make sense on this second attempt. Those same numbers on the first attempt would send me back to investigate. Perhaps someone had already fixed it. Perhaps someone assigned it to a third agent while I was looking at my notes. A read by ticket number lets me distinguish those possibilities before I decide whether a further write is appropriate.

Here’s how I’d explain the evidence after a repair. Suppose the supervisor says, “You showed me that one document changed. How do I know which agent will see this request when they open their worklist?” I can answer by looking up that ticket again and by reading the assignment report from the recovered collection. I should see the correct owner stored on the ticket, and I should see its ID under that person on the report. If I only repeat the intended change to the supervisor, all I’ve told them is what I meant to do. The fresh query gives them a result they can inspect.

The lab leaves just one choice to you. Which ticket explains the disagreement between the two lists? Once you select its ID, the supplied code checks the owner it observed and takes the replacement from the saved record. A fresh read after that update is what you’ll use in your two-sentence handoff. Think about our example: the dispatcher still saw 710 while it was assigned to the wrong agent. The queue IDs would have let us overlook the error entirely. That’s the difference between having a ticket somewhere in the system and giving the right person the work.

## Slide 37

You have twenty-five minutes. A support supervisor has a problem: the dispatcher can see the right jobs, but one of them is on the wrong agent’s list. In the first five minutes, read the four records in the backup and the recovered copy. If you’re using Atlas, connect before you start the timer. If you want to work on paper, the handout gives you the same evidence.

Take ten minutes to read the two dispatch queues and the lists under each agent. Which ticket number explains the difference? Decide which person should own it and find the saved record that supports your choice.

Use the final ten minutes to make one repair and verify it. In D, enter the ticket number you chose for TICKET_TO_FIX. The code supplies the update. In E, read the owner and the agent’s ticket list again. On paper, change that one owner and trace the same result. Write two sentences the supervisor can use. Keep your answer in your notebook or class notes.

## Slide 38

Picture the supervisor who has to send somebody out on this job. In your first sentence, give them the ticket number, the owner you found, and the owner the backup called for. If you used the paper route, say that you traced the correction on the supplied records.

Use the second sentence to explain why the original dispatch queue looked right and which result let you check that the job belongs to the right agent now. Your fresh read of the owner or the ticket’s place on the agent’s list gives the supervisor a concrete reason to trust the correction. Those two sentences finish the lab; keep them with your class notes.

## Slide 39

These three short clips are here if you want to revisit an example. The first follows the four tickets through the SQL version of our workload report. If you wondered how Agent 203 could appear with zero tickets, watch which side of the join supplies the staff names.

The second clip takes a result from the lab and turns it into a sentence you might use in a portfolio. The third follows a question about an index and shows what it sounds like to explain a technical decision. You can open any of them from the Week 15 page. In PowerPoint Slide Show, the thumbnails play the embedded clips and the captions carry the explanation.

## License

Atilio Barreda dedicates the original course prose to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Source-specific notices control adapted material and external images. The transcript and the PowerPoint notes contain the same spoken script.
