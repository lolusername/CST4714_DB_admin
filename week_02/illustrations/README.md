# Read one joined row before counting it

![Ticket 1003 joins to events 5005, 5006, and 5007, with new statuses open, in_progress, and resolved. Three joined rows represent three ticket-event pairs but only one distinct ticket.](worked_example.png)

Ticket 1003 joins to events 5005, 5006, and 5007, with new statuses open, in_progress, and resolved. Three joined rows represent three ticket-event pairs but only one distinct ticket.

The values are worked teaching examples. The timestamp-tie figure uses two illustrative rows. The source script contains six course diagrams; render this week’s `JoinGrain` class with:

```sh
manim -s -r 2240,1000 teaching_stills.py JoinGrain
```

The original course diagram and its editable source code are available under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
