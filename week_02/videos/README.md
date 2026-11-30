# Week 2 videos

Short silent animations with on-screen captions. Each video has a matching `.srt` subtitle file. The diagrams trace the steps in each example.

## [NULL: why = NULL finds nothing](01_null_logic.mp4) (1:20)

[![NULL: why = NULL finds nothing](01_null_logic.png)](01_null_logic.mp4)

Comparing anything with NULL gives unknown, and WHERE keeps only true. IS NULL finds the two unassigned tickets, and the same logic explains why NOT IN can return no rows at all.

[Watch](01_null_logic.mp4) · [Subtitles](01_null_logic.srt)

## [What does one row mean after a join?](02_join_grain.mp4) (1:16)

[![What does one row mean after a join?](02_join_grain.png)](02_join_grain.mp4)

A join is a filtered product: 96 ticket-user pairs become 10 matches. An inner join drops unassigned tickets, a left join keeps all 12, and joining events changes the grain to 21 ticket-event rows.

[Watch](02_join_grain.mp4) · [Subtitles](02_join_grain.srt)

## [Counting workload, including zero](03_zero_counts.mp4) (1:28)

[![Counting workload, including zero](03_zero_counts.png)](03_zero_counts.mp4)

Start from staff, left join active tickets, then group. count(t.ticket_id) gives Agent 203 a zero where count(*) would say one, and moving the status test into WHERE makes 203 vanish.

[Watch](03_zero_counts.mp4) · [Subtitles](03_zero_counts.srt)

Atilio Barreda dedicates the original videos, captions, and source code to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
