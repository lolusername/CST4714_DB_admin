# Week 16, Database Careers and Opportunities

This transcript follows the spoken text in the PowerPoint notes. [Open the full list of opportunity links](README.md#opportunity-links) or [check eligibility and application details](opportunities.md).

## Slide 1. A cloud database for the campus help desk

It’s the first day of registration. Students are trying to get on the campus Wi-Fi, and the help desk keeps getting variations on the same question. “I changed my password. Why can’t I get online?”

Imagine the college asks you to sit in on a meeting about replacing the ticket system. Someone wants to move the records into a cloud database. Somebody else has a suggestion. “We’ve already answered most of these questions. Could we let students ask an AI assistant and have it look up the answer?”

Would you be comfortable turning that on tomorrow? What would you need to know first?

I’d probably start by asking what the assistant can search. A public help page is one thing. A technician’s private notes about a particular student are a very different thing. Both might contain a perfectly good explanation of how to reconnect a laptop.

And we still have all the ordinary work of running the desk. A student needs to know whether anybody has looked at their request. The supervisor wants an accurate count. If the system goes down during registration, somebody has to know how to bring it back.

Let’s spend a few minutes on those decisions. Then I want to come back to a question someone might ask you at a career fair. “What have you worked on lately?” You’ll have several ways to answer that by the time we get through this one example.

There’s no lab today and nothing new to turn in. If there’s a job or an internship you’ve been wondering about, keep it in mind. We’ll look at where you might use the same skills.

## Slide 2. What should one record represent?

Let’s start with the request a supervisor might make on Monday morning. “How many tickets came in over the weekend?” Here’s the whole weekend in three lines.

Ticket 1001 got three updates. A technician took the ticket, wrote a comment and closed it. Ticket 1002 got one update. Ticket 1003 is sitting there waiting for somebody to look at it. How many requests did the desk get? Three. How many updates did the team record? Four.

Now imagine we have a tickets table and an events table. We join them on the ticket ID and tell SQL to keep every ticket. That’s a left join. Ticket 1001 comes back three times, once for each update. Ticket 1002 gives us one row. Ticket 1003 gives us a row too, with an empty spot where the event ID would go. Five rows altogether.

If we counted every row as a request, we’d tell the supervisor five. If we kept only the rows with an event, we’d lose 1003, the very ticket I’d want somebody to pick up next. To count requests I can go straight to the tickets table. If I need that joined report, I can count distinct ticket IDs and check that 1003 is still there.

Now let’s choose how to store the history. If staff often report on events across lots of tickets, I might keep events in their own table. We can give each update an ID and connect it to its ticket. If the application normally loads a ticket with a few short updates, I might store those updates in an array inside a MongoDB document. What if tickets collect thousands of updates over several years? I’d reconsider how much history belongs inside that single document.

That’s a design question you can ask before anyone picks a vendor. What do people read together, and which parts change independently?

## Slide 3. Who protects the help desk’s records?

Imagine we choose a managed database. What exactly did we hire somebody else to do?

Take Amazon’s Relational Database Service, or RDS, as an example. The provider handles work such as patching the underlying software and running the backups we configure. We still decide how much history to keep and how we’ll check a recovery. We also decide which records a person can read or change.

Suppose I sign in with my college account. That tells the application who I am. Can I read another student’s ticket? That’s a separate decision. If I’m a student, I should see the tickets I’m allowed to see. If I’m preparing a weekly report, maybe all I need is a view of the totals. We call that least privilege. Start with the job a person needs to do and grant the access that job requires.

Now I’m going to give you two calls from the help desk. First call. “The machine running our database just failed.” If we configured a standby in another location, the service can switch over to that copy. We call that failover. It helps keep the system available while a machine is out of service.

Second call. “I ran an update ten minutes ago and accidentally closed every open ticket.” Will switching to the standby get the open tickets back? The standby can have exactly the same bad update. It’s been doing its job and keeping up with changes.

If our backup history covers the time before that update, we can restore a separate copy from that point. I’d compare ticket IDs, statuses and assignments, and check what legitimate work happened in the last ten minutes before deciding how to repair the current records. A working standby and a tested recovery plan solve different problems.

## Slide 4. Why did the database bill rise?

Here’s another decision a cloud provider can take over for us. When the desk gets busy, the database can use more computing capacity. When traffic eases, it can scale back down. That ability to change with demand is called elasticity. In a serverless setup, the provider manages the machines that do that work. There are still machines involved, and the service still meters what we use.

Take one Aurora Serverless database instance. An ACU is an Aurora capacity unit, a way of measuring the computing resources in use. Imagine that yesterday between nine and ten, the instance averaged two units. This morning, over the same hour, it averaged eight. How much more capacity did we use over that hour? Four times as much. That’s two capacity-hours yesterday and eight today.

Would you be comfortable telling your director the entire database bill just quadrupled? We’ve only looked at one hour of compute on one instance. The bill covers a longer period and can include storage, data transfers and other charges.

I’d open the instance’s capacity graph in CloudWatch, the monitoring service that comes with this example. The metric is called Serverless Database Capacity. I’d put the number of incoming requests next to it. Did registration start this morning? If the desk handled four times as many requests and students got fast responses, that increase might be a perfectly reasonable trade. If the number of requests barely changed, I’d look at what else started at nine. Did a report start scanning every ticket each time somebody refreshed the screen? A query log and an execution plan could help us check.

You’ll hear teams use the term FinOps for work that brings technology spending into operational decisions. One useful question for this desk would be, “What did the service cost us per ticket resolved this month?” That gives us something we can compare with the amount of work people actually got done.

## Slide 5. Can the AI show that answer?

Let’s go back to the student outside the classroom. They type, “I changed my password and now my laptop won’t get online.” The campus guide is titled “Reconnect to the wireless network after a credential change.” The student and the person who wrote the guide used different words. How could a search find that page?

One way is to give each passage a list of numbers that represents something about its meaning. That list is a vector, and you’ll hear people call this kind of representation an embedding. We turn the question into a vector with the same model and look for passages whose vectors are close to it. That lets us search for similar ideas even when the wording is different.

Here’s the catch. A technician wrote a note on somebody else’s ticket yesterday. It repeats almost exactly what our student typed and includes a private detail about the other student’s account. That might be a terrific match by similarity. Does the student asking the question have permission to read it? No. That passage should stay out of the material the assistant receives.

I’d start with the signed-in student’s access. Search only the material that account is allowed to read. Think back to row-level security in Supabase. The database can apply a policy to decide which rows this account can read, even when a search ranks them by meaning. In this example, the assistant can point to the public guide and link to the instructions. If the available guide is for a staff network, I’d rather have the assistant say it couldn’t find instructions for the student network and offer to contact the desk.

A lot of teams are connecting AI assistants to information they already store. The first test I’d ask for uses two fictional student accounts. Put a distinctive detail in one private ticket, ask the same question from both accounts and inspect which sources each search returns. Even if the answer sounds fine, I want to know whether the wrong record reached the assistant.

Which part of this meeting was most interesting to you? Getting the count right? Keeping the service running? Checking what the assistant can see? Those interests lead to some very different job searches.

## Slide 6. Which job titles should I search?

Let’s say somebody at a career fair asks, “What have you worked on lately?” You could tell them about tracking down those extra rows in the ticket report. Who would want to hear that story?

If I typed “database administrator” into a job board and stopped there, I’d miss quite a few jobs where the help desk example would be useful. Let’s look at what you enjoyed doing while we worked through it.

Did you like getting the count right and figuring out how to explain it to the person who requested the report? Try searching for reporting analyst or data analyst intern. Read the duties for language about writing queries or reconciling numbers between two systems.

Did you find yourself wondering how we’d prevent the same mistake when the software changes next month? Quality assurance, sometimes shortened to QA, includes work like that. You might be asked to create a small example, describe the expected behavior and show a developer what happened when you tried it.

If you’re more interested in what happens when a person calls and says, “My ticket disappeared,” try application support. You’ll want to ask what screen they’re looking at, whether somebody else can see the ticket, and what changed before it went missing. Some support roles say SQL right in the description.

And if your favorite part was figuring out whether a backup would really help, keep database operations and database support on your list. Look closely at who handles production changes and how a new person learns the system.

There’s another route if you like figuring out what words mean. A university research group might have one file that lists a student once and another that lists one row for every course they take. Somebody has to make sure that a count of enrollments doesn’t turn into a count of people. You could come across that question in a research assistant job, even if the words database administration never appear.

These are search terms. Two employers can use exactly the same title and give people very different work. The next thing I read is the first paragraph about what I’d do in a typical week.

## Slide 7. A sample reporting internship

I made this posting up so we can slow down and read it together. I want you to imagine finding it on your phone between classes. You see “reporting intern,” you recognize SQL, and then halfway down the page you see a software package you’ve never used. What would you do?

Read the duties first. The team produces a weekly service report. They want someone to compare totals and investigate missing requests. If I were sitting across the table from you, I’d be pretty interested in hearing how you found ticket 1003. That’s almost exactly the situation I’ve described in the first two lines.

Now read the requirements. The employer wants somebody enrolled next spring who can work twelve hours a week on site. If you graduate this month, that enrollment condition matters. If the twelve hours have to fall on days when you’re in class, I’d want to ask about the schedule before spending an evening on the application.

How about the dashboard software? In this example it’s listed as preferred. If you’ve never opened it, you can leave it off your skills list and still describe how you checked the inputs a dashboard would use. If you get an interview, be candid about which part you’ve done.

Imagine the posting said instead that you’d have to maintain a specific dashboard independently on day one. Would that change how much time you gave this application? It would for me. One sentence can change the decision.

## Slide 8. What counts as relevant experience?

Let’s pretend the application gives you a little box that says, “Describe your relevant experience.” You’ve been a student and you’ve worked weekends at a store. You’ve never had a job with the word data in the title. What can go in the box?

For the reporting part, start with a course project you actually did. Describe the question, the query and the check. If all you did was follow along while I explained a query, say what you learned from it. When you describe something you built, make sure it’s something you can open and walk through.

Now think about the store. Have you ever closed a register and compared a total with a receipt? Did you check a delivery against an order and figure out which item was missing? Those experiences might tell a reader how you handle a discrepancy. Keep the store experience in the work section and put the database example under Projects. That way a reader can tell where each skill came from.

I’d also look for a gap. Suppose the employer asks for experience interviewing people who use reports. You can explain that you worked from a written problem in class and ask how their team gathers requirements. That can start a good conversation.

Does anybody have a job outside tech where you had to check someone else’s numbers? What happened when the numbers didn’t agree? Listen for the moment when you had to decide what to check next. That’s often the most useful part of the answer.

## Slide 9. What should a project link show?

Imagine I’ve just opened your link. You’re on the train and I can’t ask you which of these seventeen files to open. What would you want me to see first?

I’d like to see the question in the first line. “How many tickets came in, including tickets with no activity?” Underneath it, show me the result. For this little example I ought to see three ticket IDs, with a zero next to 1003. Now I have a reason to read the SQL.

Your project might be a notebook. You could put the question in a heading above the cell and leave the result visible underneath. If it’s a repository, the README can point me straight to the query and the small set of practice records. Somebody who wants to check your work can run it. Somebody on a phone can still understand it.

Before sharing the link, open a private browser window with your account signed out and see what the reader sees. Can you get to the result? Does it ask you to request access? Does it show a password or part of a connection string in an old output? If it does, pause and clean that up before sharing. Use fictional data you can publish.

Your class submission can stay private. If you decide you want a public example, you can make a smaller, separate version. A short query and a result you can explain are enough to have a real conversation.

## Slide 10. A résumé line someone can ask about

Read the first line as if you’re looking at forty applications. “Used SQL and MongoDB in a course project.” What would you ask the person who wrote that? I’d have to start almost from scratch. I know the names of the tools, but I don’t know which part of the work was theirs.

Now look at the second version. The writer checked a ticket report, found that three requests produced five joined rows, and verified that the report included tickets with no activity. If I’m interviewing that person, I already have a question. “Can you tell me where those other two rows came from?” We’ve spent the last few minutes making sure you could answer it.

Notice what the numbers are doing here. They describe a small test that somebody could repeat. There’s no claim that a business saved money or that a team became more productive. If it was a class exercise with fictional records, call it a class exercise. A number is useful when you can tell me exactly where it came from.

If your actual project involved recovery, your sentence will look different. You might say, “Restored a practice collection into a separate database and compared ticket IDs and assignments with the source.” If you didn’t compare assignments, change the sentence to the check you did run.

A reader might ask, “Why restore it somewhere else?” Your answer could be as simple as, “I wanted to compare the original with the copy before I let anything replace the original.” That tells me you were thinking about what could go wrong. If your real result was that the comparison failed, say which field disagreed. A failure you can explain is often interesting to an interviewer.

One easy way to edit your own résumé is to read each line aloud and imagine somebody asking, “How did you know?” If you can give them an example, keep it.

## Slide 11. How would you explain the discrepancy?

Let me give you the kind of answer I’d be comfortable hearing on a first interview. Imagine you’ve asked me to tell you about a time I had to check a report.

“In a database course I worked with a support desk example. The desk had three tickets. When I joined the tickets to their histories, the result had five rows. I wanted to know whether we had duplicate requests. I checked the IDs and saw that one ticket had three updates. Another ticket had no updates at all. I counted the distinct ticket IDs and checked that the report still included the one with no activity. Then I could tell the desk that we had three requests and four recorded updates.”

How long did that take? Less than a minute. You could follow most of it even if you’d never written a join. If the interviewer writes SQL, they’ve got room to ask which join I used or why I didn’t count the tickets directly.

Let me ask you a follow-up. “If your result was correct on three tickets, how would you check it on a million?” I’d start by comparing the distinct IDs in the report with the source for the same date range. I’d look for missing and unexpected IDs and inspect a few examples from each group. Then I’d ask how long the query took and whether we were running it against a changing database.

That’s a reasonable place to stop. Give the person a chance to decide which part they want to hear more about.

## Slide 12. Searches you can try verbatim

Let’s say I have twenty minutes before I need to catch the train. I’m going to spend the first few minutes trying different ways to describe the same skill.

I’ll start with “SQL reporting intern” and use the location filter for New York. If I’m seeing mostly finance positions and I’d prefer working on software, I’ll switch to “application support SQL.” If I’m seeing positions that expect five years of experience, I might try “data quality assistant” or “student aide database.” A different title can change the results more than another hour of scrolling.

You’ll notice I’ve kept the searches short. Some sites handle quotation marks and complicated searches well. Others will give you an empty page. If a site comes up empty, start with SQL by itself, then use the site’s filters for schedule or location.

Now open one description. Find a sentence you understand and borrow the employer’s language for the next search. If they say they reconcile records, try the word reconciliation. If they call it data validation, try that. Save the posting’s own link and the date you checked it.

What would you type if you liked the work we did on backups? I’d try “database support,” “systems intern” or “IT operations intern.” Then I’d read the description for a reference to restores, monitoring or an escalation process. That’s how you find out whether the title actually leads to the work you want.

## Slide 13. Where to start at City Tech

If you haven’t had a paid internship in college yet, I’d open the first link on this page. CUNY Career Launch is for students in exactly that position. It pays twenty dollars an hour for nineteen hours a week in July and August. Could you fit those hours into a regular weekday schedule this summer?

Look at the eligibility section with me. You need to be a CUNY undergraduate enrolled for spring 2027, with at least a two point zero GPA. The program asks whether you’ll be eighteen through twenty-four on January twelfth, 2027, whether you’re eligible to work in the United States and whether you’ve had a paid internship during college. If you’re graduating in the spring, take a look at the frequently asked questions. CUNY specifically says spring graduates can apply.

Applications open January eleventh. The priority deadline is February eleventh and the last chance to apply is February twenty-second, all in 2027. If you’re reading the page in December, you can use the interest form for a reminder. You’ll still have to fill out the application once it opens.

Now, what if you’ve already had a paid internship? There’s another route on the right. CUNY Internship Programs works with city agencies. It asks for current CUNY enrollment, authorization to work in the United States and a minimum of fifteen hours a week. Recent graduates can look on that same page for full-time fellowships.

To start a search, sign in to Handshake through City Tech, enter SQL and set the location to New York. Bring one posting and your résumé to the Professional Development Center in room L-114. You could ask the adviser, “The first duty is checking reports. Should I lead with my class project or the numbers I checked at work?” Giving them the actual posting makes it easier to answer that question.

## Slide 14. Two summer 2027 internship options

Here are two summer options I’d read quite differently. We’re looking at information available on December fifteenth. If you open these links later, check whether the original posting is still accepting applications.

First, MongoDB has a software engineering internship with New York City among the locations. Before you spend an hour editing your résumé, look at the graduation dates. You need at least one academic term left after the internship. The posting lists graduation terms from fall 2027 through summer 2029. Someone graduating this coming May should look at the company’s graduate roles instead.

Now look at the job itself. Knowing how to query a collection is useful background. The team also asks for programming and a foundation in data structures, algorithms and software design. They’re looking for students pursuing a related bachelor’s or master’s degree. Can you walk somebody through a program you wrote, the data you chose to store and how you checked the result? That’s a better conversation for this role than a list of commands you’ve tried in Atlas.

With NASA, I’d open the internship page, find the OSTEM section and then look at the individual projects. You might be interested in handling research data, for example. Read the skills and location for that project. The page also describes a different program called Pathways. Make sure you’re looking at the right column when you check the GPA, enrollment rules and dates.

For the summer OSTEM cycle, the deadline is March first at eleven fifty-nine p.m. Eastern Standard Time. Do you see a difference in the two postings’ eligibility language? MongoDB asks for authorization to work in the United States. NASA’s program requires U.S. citizenship. Those conditions can lead to different answers for the same applicant.

## Slide 15. A city data analyst opening

Let’s open an actual job description now. This is a Data Analyst position with the New York City Department of Correction. The job ID is 815316. If you lose the link, that number is useful when you search the city’s jobs site. The location says Queens, and farther down it gives the actual work site as Rikers Island. I’d want to know that before I started estimating the commute.

Look at the work. They prepare reports about attendance and completion and check them against source documents. Suppose one person attended three sessions. How many attendance records is that? Three. How many people attended? One. And how many people completed the program? We can’t answer that until somebody tells us what counts as completion. It’s the ticket problem again, and this time we know who needs the answer.

Now look at a part of the posting I’d read especially carefully. It has an entry-level label. Scroll down to minimum qualifications. One route asks for a bachelor’s degree and two years of related experience in community work. There are other routes, and even the equivalency option requires at least a year of the specified experience.

If you’ve worked with a community program, read those duties carefully and see how your experience lines up. If your only relevant experience is a class project, you can use this listing to find better search terms and look for a student role with a different experience requirement. A résumé line about SQL can demonstrate the technical part of the work. The experience requirement is a separate question.

## Slide 16. Where else could you use database skills?

If you put SQL in the search box every time, you can miss jobs you’d actually enjoy. Let me give you three places where I’d try a different search.

Start right here on campus. Suppose a student changes sections on Friday. On Monday, they appear on the new roster and the old one. If you work in the registrar’s office, you might have to check the student ID, the effective date of the change and when each report last ran. Maybe one list is a day behind. You’ll need to figure that out before anybody changes the student’s record. On the CUNY jobs site I’d search for registrar coordinator, then try student records.

At a community program, you might be the person who puts together the monthly report for the organization funding it. If I tell you we logged eighty visits, how many people came through the door? We could have forty people who each came twice. A program coordinator might need both numbers. The difference matters if somebody uses that report to decide how many new people the program reached.

Now picture a museum. A photograph comes back from a loan. A collections assistant checks the number on the object against the loan record and records where the photograph went. Two prints may have the same title. Which field would you trust to tell them apart? That’s the job a unique identifier does for you.

If that last example caught your attention, take a look at the link to the Met. Its Rubio Butterfield program pays twenty-six dollars an hour for summer 2027. Current sophomores, juniors and seniors are among the groups who can apply. The full-time schedule is thirty-five hours a week, and a limited number of part-time internships run fourteen hours a week. Check the department descriptions to see where you might use those skills. A placement in collections depends on what the museum has available.

The deadline is January thirteenth, 2027, at five p.m. Eastern. Both recommendation letters have to arrive by then, including one from a professor or instructor who knows your academic work. If this one interests you, I’d ask about letters before the semester ends.

The roles in the table are examples of job titles you can search. The day-to-day tools might be a campus records system or a museum catalog. When you read the duties, look for a moment when someone has to decide whether the records make sense. You may already have a good story about doing that.

## Slide 17. How to approach a faculty mentor

Let’s say you’d like to work with data, but you haven’t decided whether you want an industry job or graduate school. Working on a research question with a faculty member can give you a way to try that kind of work while you’re still here.

City Tech has a directory where faculty list their research interests. Open the page, search for your department, and read a few descriptions. One area you’ll see in the computing section is the social impact of data science. Those sound like big subjects. You can come in with a very small question.

For instance, what happens to a neighborhood’s reported need for a service when its requests rarely receive updates? You could start by comparing two ways of counting requests in a public dataset. We already know one way a request can disappear. To turn that into a research question we’d need to know how the city records requests and what missing entries mean.

Here’s an email I’d be happy to receive. “Professor, I saw your work on the social impact of data science. In my database course I found that a report could leave out requests with no updates. I’d like to explore whether that changes comparisons across neighborhoods. Are you taking students next term, or is there something you’d recommend I read first?”

Keep it true to your own work and to the person’s interests. A directory entry tells you whom to ask. You still need to find out whether they have space, how many hours they expect and whether the work carries pay or credit.

## Slide 18. Summer research at CSI and Hunter College

You may see the letters R E U when you look for summer programs. They stand for Research Experiences for Undergraduates. Here’s a concrete example that you can look up through the College of Staten Island and Hunter College.

The first thing I would check is my graduation date. This particular summer program focuses on high performance computing. It asks that you still be an undergraduate in the fall of 2027. Someone finishing a bachelor’s degree in May might have excellent grades and plenty of relevant work, but the timing would make this particular program a poor use of their application time.

Next I’d check the rest of the eligibility list. The site specifies a STEM major, a minimum three point zero GPA and completion of the sophomore year. It also gives a citizenship or permanent residency requirement. Read the exact language on the program page for your situation.

Suppose all of that fits. The part I’d start on now is the recommendation letters. You need two and one needs to come from a faculty member in your major. Think about who’s seen you work through a problem, ask them early, and send the program link along with a reminder of the project you did with them. Tell them when the letter is due.

The program lists a six-thousand-dollar stipend. The page gives January eighteenth as the opening date. That’s when registration begins. Put a separate reminder on your calendar to check the deadline and read the project descriptions. Which two projects can you explain an interest in, and which part of your background would help you get started?

## Slide 19. Is graduate school a good next step?

If you’re finishing your degree, you’ve probably had somebody ask whether you’re going straight to graduate school. I’d turn that around and ask what you’d like to be able to do a year from now that you can’t do yet.

Say you enjoyed building a dataset but kept wondering whether the difference between two neighborhoods meant anything. A program with serious statistics and computing coursework might address that question. If what you want is experience supporting people who use a database every day, I’d also spend some time looking at jobs where you’d work on a support team.

Take City College’s master’s in Data Science and Engineering as an example. Before you spend money on an application, open your transcript. Find the two semesters of calculus, linear algebra and the semester of probability and statistics. Look for the programming course too. If you completed something comparable under a different course title, keep the catalog description and ask the program how they evaluate it.

Then I’d look at the actual course schedule. Can you attend the classes you’d need while working? What will tuition and fees cost for the number of credits you expect to take? If you see funding mentioned, find out whether you’d need a separate application and when you’d hear back.

There are two dates on this slide for the fall 2027 application rounds. Check the program’s page for the round that fits you. A conversation with the department can save you a lot of guessing about prerequisites.

## Slide 20. Is the opportunity worth your time?

Here’s a situation that comes up all the time. Somebody forwards you a screenshot. It says there’s a paid summer internship in New York. The job title sounds good, the organization’s name looks familiar and there’s a deadline in January. What else do you need before you start writing?

I want the original page. I’ll look up the organization independently, go to careers and search for the title or job ID. Sometimes the screenshot is from a previous year. Sometimes the position is for a different city. If the listing is no longer there, I’d check for the next cycle or ask the organization through a contact I found on its own site.

Now let’s say the posting is current. It asks for two days on site. Is that two full weekdays? Could those days change during the semester? If your class schedule is fixed, those are useful questions to ask early. Check the pay and the number of weeks, too. A single stipend for the summer and an hourly wage are hard to compare until you know the hours.

I’d save the original description, the deadline and a record of what I sent. If somebody calls in three weeks, I want to be able to open exactly the posting we’re talking about.

If someone asks you to pay for a job or deposit a check and send part of it elsewhere, stop there. Verify the opportunity independently before you give anyone financial information.

## Slide 21. A question a recruiter can answer

Think back to that reporting internship we made up. The description said twelve hours a week on site. You’re free Tuesday and Thursday afternoons. You could write, “Hi, I’m interested. Can you tell me more about the internship?” It’s a perfectly reasonable thing to wonder, but it leaves the person reading it to guess what you need.

I’d try something a little more specific. “Hello, I’m a City Tech student interested in the reporting internship. I’ve worked on SQL reports that keep requests with no recorded activity. I can work twelve hours across Tuesdays and Thursdays. Would that schedule fit the team’s reporting cycle?”

Now they know which role you mean, they know something you’ve done that connects to the work, and there’s one question they can answer. It might turn out that all of the reports go out Monday morning and they need somebody there. You’ve learned something important with a very short email.

If the posting gives clear application instructions, use that route. You don’t need to find somebody to email as an extra step. If the application is due tonight and you meet the requirements, send it before the deadline.

What would you ask if your concern were the work itself? You might ask, “What’s an example of a report the last intern helped prepare?” That gives you something concrete to listen for when they describe the job.

## Slide 22. What would you like to do next?

Before we finish, think about the next conversation you’d like to have. It could be with a recruiter, a professor, somebody at the career center, or a person you already know who works with data.

If you’re looking for a job right away, pick one title from today and see what turns up. Open one description and find a duty you could talk about using work you’ve already done. If the whole description feels unfamiliar, try one of the neighboring titles. You might find that the work you’re looking for has a different name.

If you have another semester ahead of you, this is a good time to check the summer programs and ask about letters. If you’re curious about research, read one faculty description and see whether it brings a question to mind.

And if the question you’re still stuck on is “What have I worked on lately?”, you can start with a single record. Tell somebody about the ticket nobody had touched, why it disappeared from a report, and how you made sure it came back. Your own example might be a restore you checked or a permission you tested. Pick the one where you remember what puzzled you.

There’s nothing to submit for this session. We’ve got time for questions. If there’s a title you’ve seen on a job board that you’re unsure about, tell me what it was. We can talk through what you’d look for in the description.
