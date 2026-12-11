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

Imagine you’re on the support desk when the ticket system comes back after an outage. The person who restored it tells you, “I backed up four tickets, and I got four tickets back.” You’re about to send the dispatchers back to work. Would you give them the go-ahead? What would you want to see first?

I’d want to know whether a dispatcher opening that screen would see every job that still needs attention. A ticket can be sitting right there in the database and still be missing from the screen. All it takes is a status that tells the application the work is finished.

We’re going to follow one ticket from the backup into the recovered queue. By the end, I want you to be able to tell the dispatcher which job they would miss and point to the line of evidence that convinced you.

## Slide 22

Here’s how we set up the test. The collection called w15_tickets is the one we trust for this classroom example. In Cell 8, Python reads its four records and writes them to a file called tickets.extended.json. That file lives on the Colab computer running the notebook. The notebook keeps the path in a variable called EXPORT_FILE. If I print that variable in a new cell, Colab shows me exactly where my copy was saved.

Now we read that file back and put those documents in w15_restored. At this moment the restore has worked. Every saved value matches. Look at the next line that changes a record. It starts with restored. So when I change the status on ticket 1, which copy am I changing? Only the recovered one. The original ticket and the saved file still say what they said before.

I put that edit there on purpose. We know there’s a problem. What we’re testing now is whether our checks would catch it.

## Slide 23

There are two answers on this slide, and both are right. Look at when we asked each question. Just after loading the file, we asked, “Do these documents match the saved documents?” The answer was true. Then we edited ticket 1 in the recovered collection and asked again. This time the answer was false.

Why does the count still say four? Think about what that update did. It found an existing ticket and changed one field. It didn’t remove a ticket or add another one. A count of four is exactly what we should expect, even with the wrong status.

We sort both sets of documents by ticket ID before comparing them. That way, seeing the same four records come back in a different order can’t fool this check. We’ve found a real difference. Now let’s find out whether someone using the system would notice.

## Slide 24

Read the two statuses for ticket 1. The source says open. The recovered copy says resolved. Imagine that’s your support request. On one screen somebody still needs to help you. On the other, the system thinks your problem is already fixed.

Take a moment and work out the queue from each column. Ticket 2 is finished in both. What about ticket 3? Nobody owns it yet, but its status is new. If dispatch couldn’t see it, how would anybody ever get assigned to it? Ticket 4 stays open on both sides.

That gives us tickets 1, 3, and 4 in the source and tickets 3 and 4 in the recovered queue. If somebody tells you “we lost a ticket,” you can now be precise. Its document is there. Its status has taken it off the dispatcher’s screen. Let’s see whether the query gives us the same answer we just worked out by hand.

## Slide 25

Here’s the question in code. The first line puts the active-status filter into a variable called q. It accepts new, open, and in progress. We’ll use that exact same filter twice. First, collection refers to tickets. On the second trip through the loop it refers to restored. If the answers differ, we know we didn’t accidentally ask a different question the second time.

Find gives Python a cursor over the matching documents. We sort by ticket ID, then the last line picks the ticket ID out of each document. That’s why the first line of output is one, three, four and the next is three, four. You can point to precisely what’s missing.

Here’s a harder question. Suppose I’d changed ticket 1 from open to in progress. Would this query catch it? Both statuses qualify. The dispatcher would still see ticket 1. What could you compare if you needed to know whether the saved status itself survived?

## Slide 26

Let’s take that one step further. Suppose we put ticket 1 back to open, compare all four records, and get a perfect match. Tomorrow someone tries to create a second ticket with the same ticket number. What kept that from happening in the original database?

Look at the index names that Cell 8 prints. On the source, there’s a unique index on ticket_id. A fresh recovery collection has MongoDB’s usual index on underscore ID. Those are two different fields. Two documents can have different MongoDB IDs and still claim to be the same business ticket unless we restore that second rule.

There’s a related question about status. The source validator can reject a word like finished because it’s outside the allowed set. But resolved is a perfectly legal status. A validator can’t tell us that this particular job is still open. For that, we need the saved ticket. When you make your recovery decision, tell me which question your evidence actually answers.

## Slide 27

Open Lab 2 on the Week 15 page and follow its link to Notebook 11, the recovery investigation. The supervisor has a different question for you than the dispatcher had for me. The dispatcher wanted to know which jobs were open. The supervisor wants to know whether each agent is seeing the right assignments. Could the queue look right while somebody is doing the wrong work?

You have 55 minutes to investigate. Connect in A, then use the saved tickets in B to predict what both people should see. When you compare the copy, match tickets by their ID. For each value you think is wrong, write down what you found and what the backup says belongs there. That’s the evidence you’ll use to choose your repairs.

Run each repair twice and keep both results. If the second attempt changes nothing, how can you tell whether the first one worked? Read the tickets again. If you’re tracing the case on paper, apply the same filters to the records in your handout and mark your counts as predictions.

## Slide 28

Imagine the next dispatcher has just arrived and wants to start assigning work. What can you tell them about the repaired records? Pick one ticket. Give them its ID, the value you found when you opened the case, and the value you actually read back after the repair. Explain why someone on the next shift would care about that difference.

Now give them one question that checking the four records couldn’t answer. For example, if someone tried to create another ticket with the same business ticket number tomorrow, what would you inspect to find out whether the database would refuse it?

Write that handoff beside your results. A person reading it should be able to tell what you verified today and which check they still need to run before putting a real service back into use.

## Slide 29

These three short clips are here if you want to revisit an example. The first follows the four tickets through the SQL version of our workload report. If you wondered how Agent 203 could appear with zero tickets, watch which side of the join supplies the staff names.

The second clip takes a result from the lab and turns it into a sentence you might use in a portfolio. The third follows a question about an index and shows what it sounds like to explain a technical decision. You can open any of them from the Week 15 page. In PowerPoint Slide Show, the thumbnails play the embedded clips and the captions carry the explanation.

## License

Atilio Barreda dedicates the original course prose to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Source-specific notices control adapted material and external images. The transcript and the PowerPoint notes contain the same spoken script.
