---
type: FileRead
title: Nightly log read shows hermes connection failures on 2026-08-14
description: Read /Users/davec/data/consolidated-okf/nightly.log
resource: agentmemory://observation/obs_mu0z2vdh_6210f59d6c17
tags: ["nightly log", "incremental indexing", "connection refused", "hermes sessions", "unified docs", "fileread"]
timestamp: 2026-09-14T08:20:00.722913+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260914_031721
importance: 5
confidence: 1
---
# Summary

Read the nightly consolidation log covering three days of runs. The first two days completed successfully with exit=0 and incremental indexing. The 2026-08-14 run shows a widespread failure where dozens of hermes markdown files could not be fetched due to Connection refused (Errno 61), indicating a downstream service was unreachable during that run.

## Facts
- Log path: /Users/davec/data/consolidated-okf/nightly.log
- Entries span 2026-08-12T01:00:41Z to 2026-08-14T08:17:20Z
- 2026-08-12: unified_docs=750, hermes_sessions=482, kilo_tasks=268, all 750 indexed, exit=0
- 2026-08-13: unified_docs grew from 754 to 765 with incremental indexing, exit=0
- 2026-08-14: unified_docs=791, hermes_sessions=523, kilo_tasks=268
- 2026-08-14 run produced many FAIL lines for hermes__*.md files with HTTP 0 urlopen error [Errno 61] Connection refused
- Output directory configured as /Users/davec/data/consolidated-okf/bundle

## Concepts
- nightly log
- incremental indexing
- connection refused
- hermes sessions
- unified docs

## Files
- `/Users/davec/data/consolidated-okf/nightly.log`

_Importance: 5 · Confidence: 1_
