---
type: CommandRun
title: Basic memory nightly sync completed
description: Cron job ran am_to_basic_memory.py and logged stats to nightly.log
resource: agentmemory://observation/obs_mxvmyfyv_d724d376a1c8
tags: ["terminal cron job", "Basic Memory ingestion", "session distillation", "idempotent writes", "nightly logging", "commandrun"]
timestamp: 2026-12-20T09:20:37.207417+00:00
source: agentmemory
session_id: local-1daa25a953025b15d6ad1876dbe8826b51e931a49434d40201abf9f7dda5df08
importance: 4
confidence: 1
---
# Summary

A cron-triggered terminal job ran the am_to_basic_memory.py script and appended results to the nightly log. The run indexed 41 of 1496 items, failed 0, and wrote 255 new notes while skipping 9998 idempotent entries; 10253 of 10693 sessions were distillable. The final log exit was 0, indicating the command succeeded despite an older exit=1 line in the tail.

## Facts
- Ran /home/davec/.hermes/scripts/am_to_basic_memory.py from /home/davec, appending output and exit status to /home/davec/data/okf/nightly.log, then tailed the last 12 lines.
- Script stats: indexed 41, skipped 1455, failed 0, total 1496.
- Session stats: total sessions 10693, distillable 10253; written 255, skipped idempotent 9998, no-content 0.
- Notes directory: /home/davec/.startup/basic-memory/summary/agentmemory.
- Log tail contained an earlier exit=1 line and a final exit=0; the tool reported status ok with exit_code 0 and completed in 12390 ms.

## Concepts
- terminal cron job
- Basic Memory ingestion
- session distillation
- idempotent writes
- nightly logging

## Files
- `/home/davec/.hermes/scripts/am_to_basic_memory.py`
- `/home/davec/data/okf/nightly.log`
- `/home/davec/.startup/basic-memory/summary/agentmemory`

_Importance: 4 · Confidence: 1_
