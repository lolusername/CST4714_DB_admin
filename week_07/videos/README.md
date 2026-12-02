# Week 7 videos

Short silent animations with on-screen captions. Each video has a matching `.srt` subtitle file. The diagrams trace the steps in each example.

## [When does an index help?](01_index_usefulness.mp4) (1:44)

[![When does an index help?](01_index_usefulness.png)](01_index_usefulness.mp4)

A last-name index can locate matching names before fetching their table rows. The shown SELECT * without a filter still needs every row. Other queries may benefit from an index for ordering or an index-only scan; check the actual plan. Inserts also maintain the index.

[Watch](01_index_usefulness.mp4) · [Subtitles](01_index_usefulness.srt)

## [Reading a query plan](02_reading_a_query_plan.mp4) (0:55)

[![Reading a query plan](02_reading_a_query_plan.png)](02_reading_a_query_plan.mp4)

SQL describes the answer and the plan describes the work. Read the plan tree inside out and follow 100,000 rows down to 20, then compare EXPLAIN with EXPLAIN ANALYZE.

[Watch](02_reading_a_query_plan.mp4) · [Subtitles](02_reading_a_query_plan.srt)

## [Selectivity: why a Seq Scan can beat an index](03_selectivity.mp4) (1:07)

[![Selectivity: why a Seq Scan can beat an index](03_selectivity.png)](03_selectivity.mp4)

Tables are read in pages. An index can reduce page visits when few rows match, but scattered matches may still touch many pages. When most rows are needed, a sequential scan can be cheaper. The percentages in the diagram illustrate a workload, not a universal cutoff.

[Watch](03_selectivity.mp4) · [Subtitles](03_selectivity.srt)

## [How a B-tree index finds rows](04_btree_index.mp4) (0:58)

[![How a B-tree index finds rows](04_btree_index.png)](04_btree_index.mp4)

Root, internal, and leaf pages narrow an equality search to a few page reads. Linked leaves serve ranges and ORDER BY, and the depth grows very slowly.

[Watch](04_btree_index.mp4) · [Subtitles](04_btree_index.srt)

## [Composite indexes: column order matters](05_composite_index.mp4) (1:08)

[![Composite indexes: column order matters](05_composite_index.png)](05_composite_index.mp4)

An index on (status, opened_at DESC) can supply the newest open tickets through an ordered index scan, avoiding a full-table scan and a separate sort when the planner chooses it. An opened_at-only filter has matches across status groups, so check its plan separately.

[Watch](05_composite_index.mp4) · [Subtitles](05_composite_index.srt)

## [Testing an index hypothesis](06_index_experiment.mp4) (1:03)

[![Testing an index hypothesis](06_index_experiment.png)](06_index_experiment.mp4)

Baseline, hypothesis, add index, remeasure, decide: the textbook's worked example, comparing plan shape, rows, sort, and buffers, and checking for the same answer.

[Watch](06_index_experiment.mp4) · [Subtitles](06_index_experiment.srt)

For the qualifications above, see PostgreSQL’s [index ordering](https://www.postgresql.org/docs/15/indexes-ordering.html) and [index-only scan](https://www.postgresql.org/docs/15/indexes-index-only-scans.html) explanations.

Editable source: `course/animations/week_07/` in the course authoring folder. Atilio Barreda dedicates the original videos, captions, and source code to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
