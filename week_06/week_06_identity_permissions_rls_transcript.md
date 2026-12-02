# Week 6: Identity, Permissions, and Row-Level Security - Spoken Transcript

This transcript follows the current presentation order. Source references marked as not spoken are included for review.

## Slide 1

Welcome to Week 6. Two days, two problems, one theme: who is allowed to do what to our data.

The idea is in the two lines on the slide. A useful report can leave private fields out. And a perfectly valid login can still be refused a row. Those two sentences are the whole week.

On Day 1 we build a report reader: a role that can see exactly the open-ticket summary a dashboard needs, and nothing else, and we prove it with one test that succeeds and one test that fails. On Day 2 we take two residents reading the same table who must see different tickets. That needs a different mechanism, row-level security.

Why does this matter? An account can sign in successfully and still have access to someone else’s records. Permissions are the everyday security work of a database administrator, and the good news is that they are testable. That is the mindset for the week. Name the user you tested and show the result.

## Slide 2

Here is the scenario that drives the whole week. Resident A is signed in, correctly, with a real password. They open ticket 1, which is theirs, and the URL says tickets slash 1. Then they change the 1 to a 3 and press enter. Ticket 3 belongs to Resident B. Should A see it? No.

Notice that nothing about A's login changed. The password was fine. The session was fine. The only thing that changed was a number the user typed. If the server simply trusts that number, the login has become a key to everybody's tickets. This is one of the most common real vulnerabilities on the web. It has a name, insecure direct object reference, and it shows up in breach reports every year.

So the rule at the bottom of the slide is the lesson. The server has to enforce ownership itself, every time, no matter what ID the caller chooses. Hiding the link does not do it. Making the ID long and random does not do it. Something has to check "does this row belong to this actor," and this week we put that check in the database.

## Slide 3

These four terms describe different parts of an access decision.

Identity: who is claiming to act? That is the account saying "I am Resident A." Authentication: can we verify that claim? That is the password check or the token check. Authorization: now that we believe you are A, are you allowed to do this specific action on this specific data? And auditing: did we write down what happened?

Here is why the separation matters. On the previous slide, authentication was perfect and authorization was missing. Those are different jobs done by different code. A working password proves exactly one thing: the identity claim checked out. Permissions determine which rows the account can read.

When something goes wrong this week, your first question is always "which of these four failed?" because the fix is different for each one. You will see that concretely on slide 10.

## Slide 4

Least privilege starts with the work a role needs to perform. Start with the role's job, grant the privileges that job requires, and test the boundaries.

Look at the two rows. The report reader has a real job: read open ticket IDs, categories, and statuses, for a dashboard. What is outside that job? Reading residents' email addresses, or changing tickets. The lab analyst, which is your Day 1 lab, has the same shape: read ticket summaries and count them by status, and never read the private source tables or edit anything.

So the design question is always "what does this role need to get its job done?" And the test has two halves: can it do the job, and is it stopped from doing the rest. An allow-only test is half a test. A deny-only test produces a role that cannot work. You need both.

## Slide 5

Let's build the reader. In PostgreSQL there is one concept, a role, that covers both logins and groups.

CREATE ROLE report_reader_demo NOLOGIN makes a role that cannot log in. It has no password. It exists purely to hold a set of permissions. That is a nice property: we define what a reader may do without creating another account someone could guess a password for. The second line, GRANT report_reader_demo TO CURRENT_USER, makes me, the administrator, a member of that role. Membership is what lets me switch into it to test it.

Now the second block. BEGIN starts a transaction. SET LOCAL ROLE makes me act as the reader until the transaction ends. Then I ask PostgreSQL: who am I? Two answers. session_user is who logged in. That is still me. current_user is who I am acting as right now, the reader. ROLLBACK ends the transaction and I am myself again.

That shape, BEGIN, SET LOCAL ROLE, the test, ROLLBACK, is the pattern for every test this week. Run it in your own practice project. Roles belong to the whole server, so never do this in someone else's.

[Sources]

https://www.postgresql.org/docs/15/sql-set-role.html

https://www.postgresql.org/docs/15/user-manag.html

## Slide 6

Here is the complete interface, and I want you to see how small it is.

A schema, security_demo, to keep our demo objects separate. A view, open_ticket_report, which is just a saved query: ticket id, category, status, only where status is open. Three columns, filtered. Then two grants. USAGE on the two schemas, which only lets the role look up objects inside them. And SELECT on the view. That is it.

Read the note at the bottom. Grant the role SELECT on the view and keep the base table private. We never say GRANT SELECT ON metro_support.tickets. So the reader cannot query the tickets table directly. It cannot see priorities, requesters, timestamps, or anything else we left out of the view. The view is the window, and we decided exactly what is in the window.

One practical note. Load the Metro Support fixture first, because the view points at metro_support.tickets. If CREATE VIEW reports "relation does not exist," load the fixture first and rerun the access test.

[Sources]

https://www.postgresql.org/docs/15/ddl-priv.html

https://www.postgresql.org/docs/15/sql-createview.html

## Slide 7

Now the positive test. Watch its shape, because it is the same every time. BEGIN. SET LOCAL ROLE to the reader. A SELECT that includes current_user, which is deliberate: the first column of the result proves who ran it. ROLLBACK.

The result: three rows, tickets 1001, 1007, and 1011, all open, and the role column says report_reader_demo. So the reader can do its job. That is half the test. List the IDs returned by the query. Named results are what you can check against the data later.

One warning that will save you time in the lab. Run the whole batch on one connection, all four statements together. Web editors like Supabase's may hand each separate Run to a different connection, so a role switch from one run does not carry into the next. And the Supabase editor shows only the last statement's result, which here is the ROLLBACK, so your rows are hidden. That is why the lab gives you a small Colab cell that runs these tests and prints every result.

## Slide 8

Now the other half: a test that must fail. Same shape, but the action is an UPDATE. Set ticket 1004 to high priority, as the reader. The reader has no grant on the tickets table at all, so the expected result is an error: "permission denied for table tickets," error code 42501.

That code matters. 42501 means "you reached the database, and it refused this operation for this role." A network error is not that. A typo in the table name is not that. For this test, confirm SQLSTATE 42501 names the intended table and operation. A permission error on a different object would not establish the same boundary. If the client stops at the error and leaves you inside the transaction, run ROLLBACK by itself to get out.

Here is the clever part of wrapping the test in a transaction. Suppose I got the grants wrong and the UPDATE actually succeeds. The ROLLBACK still throws the change away. The data is safe, I have learned that my grant is too broad, I fix it and run the test again. A denied test built this way is safe to run even when you are wrong.

## Slide 9

Something subtle happened on slide 7 that is worth stopping on. The reader has no permission on the tickets table. Yet it read three tickets. How?

Because a normal view runs with its owner's permissions on the tables underneath. I own the view. I can read tickets. When the reader selects from this view, PostgreSQL checks the owner's access to tickets. That is exactly what makes a view a good reporting interface: the reader gets three columns of three rows and never touches the source table.

But it is also a warning. If the owner is powerful, the view is powerful. On Day 2 we add row-level security to a table, and a default view whose owner bypasses RLS can expose rows the caller would not otherwise see. Check the owner and any FORCE ROW LEVEL SECURITY setting. So a view is not automatically a safe window for a resident.

PostgreSQL 15 and later has an option, security_invoker, that makes a view check the caller's permissions instead. But then the caller needs its own access to the base tables. Different design, different test. Know which one you built.

[Sources]

https://www.postgresql.org/docs/15/sql-createview.html

## Slide 10

Before the lab, a triage table, because the most expensive mistake this week is fixing the wrong layer. Four things that all look like "it doesn't work" and are completely different.

Network unreachable: the client never got to the database. No permission check happened at all. Password authentication failed: you reached the database, but the login did not check out. That is authentication. 42501, permission denied: you are in, you are authenticated, and this role is not allowed this operation on this object. That is authorization. Compare the rejected operation with the intended permissions before deciding whether a grant should change. Zero rows with no error: the query ran, it was allowed, and either nothing matched or, on Day 2, a row policy filtered the rows out.

The bottom line matters most. Additional grants do not repair network or authentication failures. For authorization and row visibility, first check whether the denial is the intended result. Find the failing layer first.

[Sources]

https://supabase.com/docs/guides/database/connecting-to-postgres

## Slide 11

Here is Lab 1. Create the supplied analyst role and the limited view over all twelve tickets. Read the view as the analyst. Then write one report as the analyst: count tickets by status, through the view. The counts should add up to twelve. That is the proof that the role can do useful work.

Then two tests that must fail: reading the email column from the users table, and updating a ticket. Both should give 42501.

Write a few sentences explaining what the analyst can do, which tests show the boundary, and why testing only as the owner would prove nothing, because its privileges differ from the analyst’s.

Submit one file, week_06_least_privilege.sql, with the SQL, the observed results in comments, your explanation, and the cleanup at the end. No screenshots, and no passwords in the file. Use your own project. If Supabase hides your results, use the Colab display cell in the lab.

## Slide 12

Last time we solved a permissions problem with a view and a grant. The report reader could read exactly the columns we chose and nothing else. Today's problem is different, and it is the one most real applications actually have.

Two residents both need to read the tickets table. Same table, same permission, same query. But resident A must only ever see A's tickets, and resident B only B's. A grant cannot express that. A grant says "this role may read this table." It has no idea what a row means or who it belongs to. So we need a second kind of rule, one that looks at each row and asks: does this row belong to the person asking? That is row-level security.

Here is how we will test it today. First, we run the same SELECT as each resident and check that they get different rows. Second, we have a resident ask for someone else's ticket by number, like editing the ID in a URL, and watch what happens. Third, we add a brand new ticket and check that the rule still works without us touching it.

One thing to keep in mind all day: each resident is a database role today, which makes the rule easy to see. An application can serve many users through one database role. We will get to how that maps at the end.

## Slide 13

Here is our entire dataset for today. Four tickets in a table called resident_tickets, inside a schema called security_demo. Look at the owner_role column, because that is the important one. Tickets 1 and 2 belong to resident_a_demo. Tickets 3 and 4 belong to resident_b_demo. Ownership is written down explicitly in a column. We never guess it from the ticket number or the subject.

Both resident roles have been given two things. USAGE on the schema, which lets them look up objects inside it, and SELECT on this table. Nothing else. No insert, no update, no delete.

Now notice what happens before we add any row rule. If I switch to resident A and select from this table, I get all four rows. Watch the first column, current_user. It says resident_a_demo, and there are four rows. The grant did exactly what grants do. It let the role read the table. It has no idea that owner_role is supposed to limit anything. That is our baseline. Everything we add from here is about turning four rows into the right two.

One housekeeping note. Your lab uses a separate schema called security_lab and roles named resident_101_lab and resident_102_lab, so nothing I create here collides with what you create.

## Slide 14

Two statements here, and I want to run them separately, because the gap between them teaches something.

First: ALTER TABLE, ENABLE ROW LEVEL SECURITY. That enables row-level security. Policies determine which rows each role can see. Watch what happens when I rerun resident A's query right now. Zero rows. No error, just nothing. Once row security is on, the default is deny. An ordinary role sees no rows until a policy allows some. That is a safe default. For our ownership rule, USING true would allow every row and defeat the intended boundary. Add the ownership condition before repeating the test.

Second statement: CREATE POLICY. Read it clause by clause. ON names the table. FOR SELECT means this rule only governs reading. Writes would need their own rule. TO lists the roles the rule applies to, our two residents. USING is the condition PostgreSQL checks against every row: keep the row if owner_role equals current_user, the role running the query.

So when A runs a SELECT, PostgreSQL silently adds "and this row belongs to A" to the query. A never has to remember to write that WHERE clause. That is the entire point. The rule lives in the database, so the application cannot forget it.

One more thing. The policy did not give anyone permission to read the table. The grant did that. The grant says whether. The policy says which rows. You need both.

[Sources]

https://www.postgresql.org/docs/15/ddl-rowsecurity.html

## Slide 15

Now the test. This query selects current_user, ticket id, subject, ordered by ticket id. There is no WHERE clause about ownership anywhere in it.

We wrap it in BEGIN, SET LOCAL ROLE, the query, and ROLLBACK, all together as one batch. SET LOCAL ROLE makes me act as resident A until the transaction ends, and ROLLBACK ends it, so afterward I am myself again. I run it as A: two rows, 1 and 2, and current_user says resident_a_demo. Now I change exactly one word, the role, to resident_b_demo, and run the identical query: two rows, 3 and 4. Same SQL, different answer, because the actor changed. The table still has all four rows. Nobody deleted anything.

Two things to notice. Compare the actual IDs. Both residents got "two rows." If the policy were wrong you could still get two rows and never know. Second, why all four lines go together. In the Supabase SQL editor, every time you press Run you may land on a different connection. If you SET ROLE in one run and SELECT in the next, the role switch is gone. You are querying as yourself, the administrator, you see all four rows, and you conclude the policy is broken. It is not. Paste the whole batch every time, and read the current_user column before you read the ticket numbers.

## Slide 16

This is the slide 2 scenario, the edited URL. Resident A asks for ticket 3 by number. I added WHERE ticket_id equals 3, and I did not touch the policy. Zero rows. No error.

Think about why. The grant says A may read this table, so PostgreSQL does not refuse the query. Then it applies the policy: keep rows where owner_role is resident_a_demo. Ticket 3 belongs to B, so it is filtered out. A asked a legitimate question and got an honest empty answer.

This matters because people expect security failures to look like errors. A lot of the time they do not. A restricted read returns only the rows allowed by the policy. So in the lab, when you get zero rows here, that is the correct result. Record "zero rows, no error" in your comments.

One caveat we only get because we built the data ourselves: we know ticket 3 exists. In a real application, an empty result could also mean the ticket does not exist at all. A security test needs that knowledge, which is why we use a tiny fixture we understand completely.

## Slide 17

This test checks whether the ownership rule works for a new row. Before I run it, predict the results. I am going to insert ticket 5, owned by resident A, subject Blocked drain. What does A see afterward? What does B see?

The insert runs as me, the administrator, because the residents have no insert permission, and that is deliberate. Now I rerun A: 1, 2, and 5. I rerun B: still 3 and 4. I did not edit the policy. It compared the new row's owner_role to the current role, the same as every other row.

Compare that to a rule someone might write in a hurry: "A can see tickets 1 and 2." That rule passes every test we ran before this slide, and it fails the moment a new ticket arrives. Describe the relationship between the user and each row the policy allows.

In the lab, the new ticket instead belongs to resident 102. Rerun both resident queries after inserting it. If ticket 5 already exists, read its stored owner and subject before deciding whether a prior attempt succeeded.

## Slide 18

Now watch me run the same SELECT with no role switch at all, just as myself. Five rows. Every one of them. Did the policy fail? No. I own this table, and in PostgreSQL the table owner is not subject to row security by default. Superusers are not either, and neither is any role with the BYPASSRLS attribute.

Here is why that matters to you specifically. The Supabase SQL editor runs as a role called postgres, which has BYPASSRLS. So when you test a policy in the SQL editor and see every row, you have learned nothing about what a real user sees. Connect successfully before testing the policy. You have to test as the role the application actually uses. That is the whole reason our tests switch roles.

There is a setting called FORCE ROW LEVEL SECURITY that makes a plain table owner obey the policies too, but it does nothing to superusers or BYPASSRLS roles.

The lesson for your write-up: a security claim names its actor. "The policy works" means nothing. "Resident 101 sees 1 and 2, resident 102 sees 3, 4, and 5, and the direct lookup for 3 returns nothing" is a claim someone can check.

[Sources]

https://www.postgresql.org/docs/15/ddl-rowsecurity.html

## Slide 19

So far every resident has been a PostgreSQL role. The Supabase application model we discuss next uses a shared database role for many signed-in users.

Here is what actually happens in a Supabase app. A resident signs in through Supabase Auth and gets back a token, a signed piece of text that says "this is user such-and-such." Every request the app makes carries that token. Supabase's API verifies the signature, then runs your query as one shared database role called authenticated. Everybody who is signed in shares that same role.

So how does the policy tell people apart? Through the token. A function called auth.uid returns the user ID from the verified token for the current request. The policy compares the row's owner to that ID.

Two things to be careful about. One, the browser cannot become someone else by sending a different user ID in the request body. The ID has to come from a token the server verified. Two, a signed token is usually readable. You can decode it and see the claims inside. It is still a credential. Someone who obtains a usable token may act with that session’s authority while it remains valid. Do not paste tokens into shared notebooks.

And to be honest about what we did today: switching roles with SET ROLE is a database test. Test login behavior separately.

[Sources]

https://supabase.com/docs/guides/database/postgres/row-level-security

https://supabase.com/docs/guides/getting-started/api-keys

## Slide 20

This is what our policy looks like translated for a real app. Instead of comparing owner_role to current_user, it compares a column called requester_auth_id to auth.uid. The role is authenticated, the shared one from the previous slide. The nested SELECT around auth.uid is just the form Supabase recommends. It lets PostgreSQL evaluate the function once instead of once per row.

The example illustrates how a UUID-based application identifies its users. Our tickets have integer requester IDs. Supabase Auth identifies people with UUIDs, those long hexadecimal strings. A UUID identifies a record. Migrating from integer IDs to UUIDs requires updating keys and references. You would have to actually map every existing ticket to a real signed-in user.

Here is a nice connection to Week 2. If there is no signed-in user, auth.uid returns NULL. What is NULL compared to anything? The comparison evaluates to unknown. And a row is only kept when the condition is true. So an anonymous request matches no rows. The same three-valued logic from WHERE clauses also affects this ownership condition.

[Sources]

https://supabase.com/docs/guides/database/postgres/row-level-security

https://www.postgresql.org/docs/15/functions-comparison.html

## Slide 21

Reading rows and writing rows are two different decisions, and policies have two clauses for them. USING is what we have been using all day: which existing rows may this operation see or touch. WITH CHECK is about a row you are trying to create or change: is the new version of the row allowed?

Picture resident A submitting a ticket. The app must not let A set the owner to B just by editing a field in the form. An INSERT policy with WITH CHECK compares the proposed owner to the authenticated user and rejects the row if they do not match. And unlike a filtered read, a rejected write does produce an error, because there is no row to quietly leave out.

Two reminders. Use a grant to permit the operation and a policy to select its rows. To insert, a role still needs INSERT permission on the table. And today's residents only have SELECT. If one of you tries an insert as a resident, you get "permission denied for table," and that is the grant stopping you, before any policy is even consulted.

When you write up your lab, say that you tested reads only. Do not claim you tested writes you did not test.

[Sources]

https://supabase.com/docs/guides/database/postgres/row-level-security

## Slide 22

The word "key" causes a lot of damage, because people treat all keys as the same thing. Four different credentials, four different powers.

A publishable key, or a legacy anon key, identifies your application to Supabase. It is meant to live in browser code. It does not identify a person, and requests made as anon or authenticated follow the grants and applicable row-security policies.

The user's access token is the person. That is what makes auth.uid work. Keep it private.

The secret key, or the legacy service-role key, is for a trusted server, and it bypasses row security entirely. It never goes into browser code or a shared notebook.

And the database password or connection URI is a fourth thing. It logs into PostgreSQL directly as a database user. It has nothing to do with app users. Enter the connection URI at the notebook's hidden prompt.

Last thing. If a secret ends up in Git, deleting the line does nothing. It is still in the history, and anyone who saw it still has it. Rotate the secret first, then clean up.

[Sources]

https://supabase.com/docs/guides/getting-started/api-keys

## Slide 23

Your lab is the demo you just watched, in your own schema, with one twist.

Set up security_lab with two resident roles and the same four tickets. Enable row security and create the policy. Run both residents, and run the direct lookup for ticket 3 as resident 101. Then, as the administrator, insert ticket 5 owned by resident 102, and rerun both residents. Resident 101 should be unchanged. Resident 102 should gain ticket 5.

Finish with a few sentences to the developer: what each resident saw before and after, what the direct lookup returned, why testing as the owner proves nothing, and the one test that is still missing before deployment, a request with each resident's real login token.

Three practical things. Every resident test is one batch. Paste all four lines together. The Supabase editor only shows the last statement's result, which is the ROLLBACK, so use the Colab display cell from Lab 1 to see your rows. And when you copy the pooler connection string, replace the YOUR-PASSWORD placeholder yourself before pasting it into the hidden prompt.

Submit one file, week_06_rls_test.sql, with the cleanup at the end. No screenshots.

## Slide 24

We are going to step away from permissions for about thirty minutes and look at a different kind of failure. On Monday, July 20, 2015, the hosted Sentry service was down for most of the US working day. Nobody attacked it. No disk failed. PostgreSQL stopped accepting writes on purpose, because continuing would have made the data wrong.

You already know the mechanism underneath this from last week: MVCC, row versions, and the fact that old versions have to be cleaned up by maintenance. Today we fill in the piece we skipped. What that maintenance actually is, why teams change its settings, and what happens on the day it falls behind.

Here is the plan. Four short slides of background: row versions, transaction IDs, vacuum, and autovacuum. One slide on why people tune it and the trap in doing so. One slide on the protection that stopped Sentry. Then the incident itself, two queries you can run to see whether your own database is anywhere near this, and the writing prompt. You will read the original incident report and write a short reflection in Brightspace. No SQL today, just thinking clearly about availability versus correctness.

Why is this in the permissions week? Because Sentry’s recovery included truncating a table under pressure. TRUNCATE requires its own privilege and removes all rows from the table. Our application roles do not need that power; the incident shows why an operator must also understand the data consequences.

[Sources]

https://blog.sentry.io/transaction-id-wraparound-in-postgres/

## Slide 25

PostgreSQL keeps row versions so a reader can continue using its snapshot while another transaction updates the same ticket. The table illustrates two versions of ticket 1004 from the separate lock_lab.tickets fixture, which starts medium and open. Transaction 733 created the medium-priority version, and transaction 735 created the high-priority replacement. These IDs illustrate the mechanism; your runtime will assign different numbers.

The system column xmin identifies the transaction that inserted a version. xmax carries information about a transaction that deleted or superseded it, and it can also reflect a row lock. A nonzero xmax alone does not prove a row is invisible. PostgreSQL also checks transaction outcomes and the reader's snapshot.

A snapshot that can still see the earlier state may need the old version. Once that version is no longer needed, PostgreSQL can reclaim its space. VACUUM does this cleanup, and some old versions can also be removed by page pruning during ordinary operations. PostgreSQL's HOT optimization can avoid creating new index entries for certain updates.

Both versions describe one logical ticket. Keeping an older version for a reader does not mean the reader counts the ticket twice. The query result follows its snapshot's visibility rules.

[Sources]

https://www.postgresql.org/docs/16/ddl-system-columns.html

https://www.postgresql.org/docs/16/mvcc-intro.html

## Slide 26

PostgreSQL's ordinary transaction IDs use a 32-bit range. The values eventually wrap around, so PostgreSQL compares them in a circular order. Roughly half the range represents the past and half the future. A row's inserting transaction must not become so old that this comparison becomes ambiguous.

The protection is freezing. PostgreSQL marks sufficiently old, committed inserting transactions as being in the distant past. That removes the need to compare their original IDs with each new transaction. It does not make the row visible forever: a later update or deletion still changes which version a reader can see.

In PostgreSQL 16, vacuum_freeze_min_age defaults to fifty million transactions. That makes a row eligible for freezing when VACUUM examines it. It is not a promise that every row is frozen the instant its age reaches that number. Page skipping and the kind of vacuum affect what is examined.

The table field relfrozenxid and database field datfrozenxid track conservative lower bounds on the unfrozen transaction IDs that remain. Their age tells an operator how much transaction history still needs maintenance. The next slides connect that age to vacuum scheduling and the safeguards that prevent wraparound data loss.

[Sources]

https://www.postgresql.org/docs/16/routine-vacuuming.html#VACUUM-FOR-WRAPAROUND

## Slide 27

VACUUM reclaims space from row versions that no transaction still needs. PostgreSQL can then reuse that space for later writes. VACUUM also freezes old transaction IDs and maintains the visibility map. The visibility map helps later maintenance skip pages and helps index-only scans determine when they can avoid fetching a table row. ANALYZE is a separate operation that gathers planner statistics; VACUUM ANALYZE requests both.

Plain VACUUM normally makes space reusable inside the existing files. It usually leaves the file size unchanged, although it can return empty pages at the end of a table to the operating system. Ordinary reads and writes can continue during most of its work.

VACUUM FULL rewrites the table into a compact file. It needs extra disk space and an exclusive table lock, so plan its use around the workload and available downtime. It is not the routine response to every dead-row count.

For a practice check, compare the statistics before and after VACUUM and read its verbose output. The n_dead_tup value is an estimate, so treat it as a monitoring signal. The useful question is whether cleanup can keep up with the work the application produces.

[Sources]

https://www.postgresql.org/docs/16/routine-vacuuming.html

https://www.postgresql.org/docs/16/sql-vacuum.html

## Slide 28

Autovacuum schedules maintenance from table statistics and transaction age. This table shows one PostgreSQL 16 trigger: the estimated number of obsolete rows exceeds fifty plus twenty percent of the estimated table size. A twelve-row table has a threshold of fifty-two point four. A thousand-row table has a threshold of two hundred fifty. A billion-row table has a threshold of two hundred million and fifty.

Crossing that threshold makes a table eligible for vacuum. It does not guarantee a worker starts at that exact moment. Worker availability, scheduling and other tables also matter. The launcher normally tries to start work for each database about once a minute, and PostgreSQL 16 allows three workers by default.

There are other triggers. Insert activity can make a table eligible even without dead rows. Transaction age can force an anti-wraparound vacuum when a table passes autovacuum_freeze_max_age, which defaults to two hundred million. PostgreSQL can run that protective vacuum even when routine autovacuum is disabled.

These defaults explain why large or heavily updated tables often need settings chosen for their workload. Check whether maintenance finishes in time, rather than relying on the existence of a background process.

[Sources]

https://www.postgresql.org/docs/16/routine-vacuuming.html#AUTOVACUUM

https://www.postgresql.org/docs/16/runtime-config-autovacuum.html

## Slide 29

The settings in this table control when vacuum starts and how much work it can do. They solve different problems, so changing one setting does not have the same effect as changing another.

Increasing cost delay makes workers pause longer and can reduce their competition with application traffic. Increasing the worker limit may help when many tables need attention. Lowering a large table's scale factor makes it eligible after fewer changes. More maintenance memory can reduce repeated passes over indexes, within the limits of the PostgreSQL version and the memory available to all workers.

The freeze-age setting needs particular care. Raising it postpones forced freezing and leaves less time before the safety limit. Whether a value is appropriate depends on how quickly IDs are consumed and how long maintenance takes. Measure that margin and the progress of the oldest tables.

Sentry's postmortem identifies a high freeze-age setting, too much vacuum cost delay and insufficient maintenance capacity as factors in its incident. The lesson is to check the combined effect on progress. A setting that reduces today's I/O pressure can be harmful if freezing can no longer finish within the available time.

[Sources]

https://www.postgresql.org/docs/16/runtime-config-autovacuum.html

https://blog.sentry.io/transaction-id-wraparound-in-postgres/

## Slide 30

PostgreSQL has safeguards to prevent old transaction IDs from wrapping into an ambiguous range. The thresholds shown here are for PostgreSQL 16. It warns when the oldest unfrozen database ID is within forty million transactions of the limit. Within three million, it refuses transactions that need a new transaction ID.

Read-only work can continue because it normally does not need a new ID. Transactions that already have an ID may also continue. New work that needs an ID fails, including ordinary writes that modify rows. This is more precise than saying every possible INSERT or UPDATE statement fails regardless of what it does.

Sentry encountered the older safeguard in 2015, when the final margin was one million transactions. Keep that historical behavior separate from the version in this table.

Recovery requires identifying what prevents freezing from advancing. Current guidance includes checking very old transactions, prepared transactions and replication slots, then running VACUUM in the affected database. Resolve those dependencies with their owners: dropping a needed replication slot can disrupt replication. Follow the documentation for the installed version. The old error hint mentions single-user mode, but current guidance normally calls for VACUUM while the server is running.

[Sources]

https://www.postgresql.org/docs/16/routine-vacuuming.html#VACUUM-FOR-WRAPAROUND

## Slide 31

On July 20, 2015, Sentry's main PostgreSQL database reached the transaction-age safeguard and stopped accepting new writes. Incoming error events accumulated in its queues. The team let running vacuums continue because it feared losing time by restarting them, and it moved the primary to more capable hardware.

After several hours, one very large event-to-rollup mapping table remained the obstacle. The report says its vacuum had not completed, and the available logging did not explain why. During recovery the team also flushed its event backlog, which is part of the incident's data-loss cost.

The team decided to truncate the mapping table. That removed its rows while retaining the table definition. They judged the affected features less important than restoring service, and their report says replicas held a copy. Service was fully restored about five minutes after the truncation. A replica is not automatically a retained backup, so that part of their situation should not become a general recovery assumption.

Afterward, Sentry changed vacuum scheduling and resource settings and considered distributing data across databases. Read the correction at the end of the article: the relevant maintenance code capped memory use at one gigabyte, so the larger configured value did not provide all the memory they expected.

TRUNCATE required the relevant privilege. The report does not establish which administrative identity they used. Our security question is who should be authorized to make a recovery decision with those consequences.

[Sources]

https://blog.sentry.io/transaction-id-wraparound-in-postgres/

## Slide 32

These queries provide two starting points for maintenance monitoring. The first orders databases by the age of datfrozenxid. Watch how that age changes over time and compare it with the configured maintenance thresholds, the rate of ID consumption and the time a vacuum needs to finish. One fixed number is not a complete health test.

The second query lists tables with the largest estimated dead-row counts and the last recorded autovacuum time. n_dead_tup is an estimate. An old or empty last_autovacuum field can mean a quiet table, a manual vacuum, or a maintenance problem. Check last_vacuum, current activity and logs before deciding which explanation fits.

The combination matters. Rising dead-row estimates without effective cleanup suggest one problem. Increasing transaction age without enough freezing progress suggests another, even if the dead-row count is small. A long transaction or a retained replication dependency may prevent progress, so investigate those as well.

For the reflection, propose a signal, a threshold or trend that would trigger investigation, and the next check an operator should make. Explain how that monitoring would give the team time to act before the protective refusal of new writes.

[Sources]

https://www.postgresql.org/docs/16/monitoring-stats.html#MONITORING-PG-STAT-ALL-TABLES-VIEW

https://www.postgresql.org/docs/16/routine-vacuuming.html#VACUUM-FOR-WRAPAROUND

## Slide 33

Read David Cramer's incident report on the Week 6 page, including the update about maintenance memory. Then write two hundred fifty to three hundred fifty words in the Brightspace assignment.

Explain what PostgreSQL's wraparound safeguard protected and what availability tradeoff it imposed. Describe the conditions that let maintenance fall behind and why freezing affects data correctness. Then evaluate Sentry's decision to truncate the mapping table. Which consequences did the team accept, what evidence supported its decision, and would you have made the same choice?

Finish with two concrete prevention steps and explain which you would prioritize. Ground your reasoning in the article and distinguish those recommendations from actions the team actually reported.

Use at least three of these terms accurately: transaction ID, MVCC, vacuum or autovacuum, and wraparound protection. Write in paragraphs. Distinguish the database's protective refusal of writes from the team's later decision to accept data loss to restore service.

Submit text in Brightspace, without SQL files or screenshots. If you finish early, continue Lab 2.

[Sources]

https://blog.sentry.io/transaction-id-wraparound-in-postgres/

Course page: week_06/in_class_writing_mvcc_wraparound.md

## Slide 34

Let's be precise about what we can now claim. The analyst can produce the report through a limited view. Each resident sees exactly their own tickets, including a new one, and asking for someone else's ticket returns nothing. And every one of those checks ran as the intended role, which we proved by looking at current_user.

Those are specific claims with evidence behind them. They are much stronger than "row security is enabled" or "the grant ran," which only describe what we intended.

Let's be equally precise about what we have not shown. We have not shown that every API route uses the right role, that tokens are handled correctly, or that a leaked administrator credential is harmless. A real review has to look at the actual request paths.

Run your cleanup before you leave. Keep the SQL and your observations in your file, and never the credentials. Next week we turn to performance. Once a query is correct and permitted, how much work does PostgreSQL do to answer it, and how do we read its plan.

## Slide 35

These videos revisit the mechanisms from this week's lesson. Choose a thumbnail in PowerPoint Slide Show to play it, then return to the example we are discussing. You can also use the Week 6 page to open the individual videos and subtitles for review. The PDF contains still images.

## Slide 36

Here are all four rows needed for this example. Resident 101 owns tickets 1 and 2. Resident 102 owns 3 and 4. Now follow the query on the right. SET LOCAL ROLE chooses the actor for this transaction. The query asks for ticket 3, but the row policy compares its owner with the current role. They do not match, so the result has zero rows. Ticket 3 remains stored and is visible to roles that qualify. The role can read the table; this particular row is outside its visibility. ROLLBACK ends the transaction and resets the local role. Keep those statements together when you run the lab.

Teaching placement (not spoken): Day 2: before slide 23 and the RLS lab.

## Slide 37

The diagram separates three things that are easy to mix up: what is stored, what the policy checks, and what a particular actor receives. Both residents can run identical SELECT text and receive different rows. An administrator is a poor substitute for either test because the table owner normally bypasses row security. First establish the actor, then inspect the returned IDs. Our lab tests reading. A real application also needs the correct identity mapping and separate tests for writes. Those are different claims.

Teaching placement (not spoken): Day 2: immediately after appendix slide 36.

## Slide 38

GitHub’s incident is useful because it reminds us to follow the request all the way to the content returned. The company's investigation traced the failure to a routing defect. The lesson I take from it is about test evidence: a successful authorization check does not by itself establish that the eventual response contains the intended resource. In our small case, we can name exactly which rows each resident should and should not receive. That makes an isolation claim testable. The linked incident report gives the company’s explanation; our lab is a separate example.

Primary source: https://github.blog/news-insights/the-library/incident-report-inadvertent-private-repository-disclosure/

Teaching placement (not spoken): Day 1: after permission tests, before slide 11 and Lab 1.

## License

Atilio Barreda dedicates the original course prose to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Source-specific notices control adapted material and external images. The transcript and the PowerPoint notes contain the same spoken script.
