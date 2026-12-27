---
type: CommandRun
title: Agent memory to basic memory migration run
description: Idempotent sync of 10983 sessions completed with no new writes
resource: agentmemory://observation/obs_my1czz1h_de058b1d6e5a
tags: ["memory migration", "idempotent sync", "agent memory", "basic memory", "session synchronization", "commandrun"]
timestamp: 2026-12-24T09:28:29.477949+00:00
source: agentmemory
session_id: local-29e64b662543a6672c5300472f5822814b2d84365982ebaf92b4684cd4309cf5
importance: 4
confidence: 1
---
# Summary

The am_to_basic_memory.py script was run to synchronize agent memory sessions into basic memory format. All 10736 distillable sessions were already present and skipped idempotently, resulting in zero new writes. The operation completed successfully in approximately 13 seconds.

## Facts
- Command: python3 ~/.hermes/scripts/am_to_basic_memory.py executed via terminal with 600s timeout
- Duration: 13100 ms, exit code 0, status ok
- Total sessions: 10983 across 22 pages; distillable: 10736
- Written: 0; skipped (idempotent): 10736; no-content: 0
- Notes directory: /home/davec/.startup/basic-memory/summary/agentmemory
- Tool call ID: call_801cd1b59ea0102c0742f1a5; task ID: cron:df2ba22a5941:f0cd9a509f7a4bf6b8be6e19dfbab18a

## Concepts
- memory migration
- idempotent sync
- agent memory
- basic memory
- session synchronization

## Files
- `/home/davec/.hermes/scripts/am_to_basic_memory.py`
- `/tmp/am_to_bm_run.log`
- `/home/davec/.startup/basic-memory/summary/agentmemory`

_Importance: 4 · Confidence: 1_
