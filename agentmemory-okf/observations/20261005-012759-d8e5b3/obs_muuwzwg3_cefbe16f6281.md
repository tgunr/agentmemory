---
type: CommandRun
title: Session database statistics via SQLite
description: Queried ~/.hermes/state.db to summarize session counts, sources, months, and duplicate titles.
resource: agentmemory://observation/obs_muuwzwg3_cefbe16f6281
tags: ["SQLite session database", "session archival and hidden flags", "estimated cost tracking", "monthly aggregation", "commandrun"]
timestamp: 2026-10-05T07:14:48.192532+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 3
confidence: 1
---
# Summary

A read-only SQLite analysis summarized the local session database. It showed a heavily archived corpus dominated by cron sessions and negative estimated costs for several non-cron sources. The monthly and duplicate-title checks provide a baseline for understanding session history and data quality.

## Facts
- Query completed successfully with exit code 0 in 0.43 seconds and 4 tool calls.
- Session totals were 1905 total, 1643 archived, 3 hidden, 261 live, 19 with zero messages, and 239 with fewer than 3 messages.
- By source, cron had 932 sessions and 843 archived with 0.0 cost_k; desktop had 283 and 201 with -12844.7 cost_k; claude had 282 and 282 with 0.0; tui had 265 and 239 with -4376.8; kanban had 48 and 2 with -1333.6; cli had 38 and 38 with -33.2; oneshot had 18 and 0 with -185.7; webui had 15 and 14 with -459.1; telegram had 13 and 13 with 0.0; bluebubbles had 8 and 8 with 0.0; acp had 2 and 2 with 0.0; unknown had 1 and 1 with 0.0.
- Non-archived session counts by month were 2026-10: 73, 2026-09: 179, 2026-08: 1, 2026-07: 1, and 2026-06: 8.
- There were 0 duplicate title groups among sessions with non-null titles.

## Concepts
- SQLite session database
- session archival and hidden flags
- estimated cost tracking
- monthly aggregation

## Files
- `~/.hermes/state.db`

_Importance: 3 · Confidence: 1_
