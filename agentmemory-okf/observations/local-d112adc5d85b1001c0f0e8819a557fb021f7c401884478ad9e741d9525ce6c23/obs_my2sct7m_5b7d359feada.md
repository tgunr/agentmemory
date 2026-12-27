---
type: CommandRun
title: Nightly log bundle indexing status checked via grep
description: Ran terminal command to inspect /home/davec/data/okf/nightly.log for indexing runs
resource: agentmemory://observation/obs_my2sct7m_5b7d359feada
tags: ["terminal command", "nightly log", "bundle docs indexing", "cron job", "commandrun"]
timestamp: 2026-12-25T09:26:08.866923+00:00
source: agentmemory
session_id: local-d112adc5d85b1001c0f0e8819a557fb021f7c401884478ad9e741d9525ce6c23
importance: 5
confidence: 1
---
# Summary

A terminal grep command inspected the nightly log to review bundle indexing status. The output shows multiple cron-driven runs on 2026-12-24 and 2026-12-25, with indexed document counts ranging from 2 to 18 and bundle docs written to /home/davec/data/okf/bundle. The most recent entry (2026-12-25T09:17:54Z) recorded exit=1, indicating a failure, while prior runs exited 0.

## Facts
- Command executed: grep -n "^=== \|indexed\|bundle docs\|converted=\|exit=" /home/davec/data/okf/nightly.log | tail -20
- Tool: terminal, status: ok, duration: 152ms, exit_code: 0
- Task ID: cron:df2ba22a5941:8175fa38d44e4fd293a6e6778f647e64
- Log entries span 2026-12-24T08:43:56Z through 2026-12-25T09:17:54Z
- Indexed counts observed: 8, 5, 2, and 18 across separate runs
- Bundle docs written path: /home/davec/data/okf/bundle
- Exit codes: 0 for 2026-12-24 runs and one 2026-12-25 run; exit=1 on the final 2026-12-25T09:17:54Z entry
- converted=0 empty=0 errors=0 total=0 in all visible entries

## Concepts
- terminal command
- nightly log
- bundle docs indexing
- cron job

## Files
- `/home/davec/data/okf/nightly.log`

_Importance: 5 · Confidence: 1_
