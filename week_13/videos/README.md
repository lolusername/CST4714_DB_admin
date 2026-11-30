# Week 13 videos

Short silent animations with on-screen captions. Each video has a matching `.srt` subtitle file. The diagrams trace the steps in each example.

## [Capacity: measure before you scale](01_capacity_before_scaling.mp4) (1:17)

[![Capacity: measure before you scale](01_capacity_before_scaling.png)](01_capacity_before_scaling.mp4)

Twenty invented requests average 93 ms while the 95th percentile is 500 ms. Then compare the scaling options by what each one leaves behind, and see why three replicas are copies while three shards are portions.

[Watch](01_capacity_before_scaling.mp4) · [Subtitles](01_capacity_before_scaling.srt)

## [Shard keys: distribution and targeting](02_shard_keys.mp4) (1:37)

[![Shard keys: distribution and targeting](02_shard_keys.png)](02_shard_keys.mp4)

Using the 75-record CISA fixture, a ranged dateAdded key sends all 15 later records to the last range, while a hashed cveID spreads them 3, 3, 6, 3. Hashing cannot split a repeated value, and a query without the shard key goes to every shard.

[Watch](02_shard_keys.mp4) · [Subtitles](02_shard_keys.srt)

## [A repeatable Python import](03_repeatable_import.mp4) (1:28)

[![A repeatable Python import](03_repeatable_import.png)](03_repeatable_import.mp4)

A Python client connects with a hidden URI, TLS checks on, and timeouts, then imports by a stable key so a second run leaves 75 records instead of 150. A failed write shows the difference between a transaction's rollback and a rerunnable, per-document loop.

[Watch](03_repeatable_import.mp4) · [Subtitles](03_repeatable_import.srt)

Atilio Barreda dedicates the original videos, captions, and source code to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
