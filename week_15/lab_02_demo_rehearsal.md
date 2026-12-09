# Day 2 lab — Rehearse a six-minute database demonstration

Your audience has never opened your project. By the end of six minutes, they should know who uses it, how you represented the data, what one query tells them, and why one operating decision matters. Use the project you are already building. Keep today's notes in your existing project guide or personal notes.

Check your **Brightspace presentation slot**. If you present today, use your class slot for your one required 5–7 minute demonstration. If your slot is later, use this lab to rehearse today and present at that scheduled meeting. What to submit (any format) and the rubric are in the [final-project brief](../final_project/README.md).

## 1. Choose a question you can show someone · 8 minutes

Open the notebook or code for your own project, whether it uses Atlas, Supabase, or both. Pick one question that a person using your system would actually ask. Find one seed record that helps explain your result. Put the query and its output next to each other. Keep the rest of your queries available in the project package.

For example, in the Week 15 ticket system a shift lead might ask, “Who has room to take the next ticket?” The staff report includes Agent 203 with zero active assignments. A report starting only from active tickets leaves that agent out. One specific row lets the audience see why the choice matters.

## 2. Prepare the evidence and a fallback · 10 minutes

- Open a shareable view of the model. Pick the two fields, related tables, or embedded document that your query depends on. Identify what one record represents.
- Run your chosen query on your project's seed data, or open output saved from a previous run. Copy a short, readable result or take a cropped screenshot with the query and result visible. Keep this fallback locally where you can open it even if Colab or the network drops. Check the frame for connection strings, passwords, keys, personal records and secret settings.
- Choose one operational decision you can explain. For example, if you verified a restore, show an identifier and field you compared on both sides. If you designed an index, show the query it should support. Call a planned check **planned**. A measured speed claim needs an actual measurement.
- **Simulate the interruption.** Switch away from the live notebook, open the saved result, point to the same row or value, and explain what it shows. If a live query fails during the demo, say when you captured the saved output and continue from it.

## 3. Deliver one timed run · 12 minutes

Use a six-minute timer. Pair up if a classmate is available, taking one turn each. You can also rehearse aloud on your own. A prepared notebook, code file, or saved result is enough to present from.

| Time in your demonstration | What to show and explain |
|---|---|
| 0:00–0:45 | Name the user, their decision, and the question your project answers. |
| 0:45–1:45 | Show one record and the model choice that lets your query use it. |
| 1:45–3:15 | Show one query and its result. Point to a row, value, or missing case the audience should notice. |
| 3:15–4:45 | Explain one index, access, or recovery decision. Show what you tested or explain how you would test it. |
| 4:45–6:00 | State one lesson you learned, the tradeoff you accepted, and a useful next check. |

If you're watching an assigned presentation, ask “Which record convinced you?” or “What would make that result change?” afterward. For a solo rehearsal, answer one of them aloud as soon as the timer stops.

## 4. Write two sentences and retry the weakest minute · 10 minutes

In the first sentence, name the decision you made and one precise result that supports it. In the second, name a limitation or a check you would try next. A listener can help by telling you which value they remember and where they lost the thread. If you're working alone, cover your notes and see whether you can point to your evidence in 30 seconds.

Take the minute that was hardest to follow. Choose one improvement. You might enlarge a result row, replace a term with an example, or open the fallback before you begin. Run that minute again. Save the revised display and notes for your slot.

**Before you leave, check that you have** one timed run, a locally available saved result, and a two-sentence explanation you can use when someone asks about your decision. Day 2 is in-class practice. Keep those materials for your scheduled demonstration and your final project submission; the lab adds no separate Brightspace upload or public repository.
