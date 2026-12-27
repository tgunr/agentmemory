---
type: CommandRun
title: am_to_basic_memory.py memory distillation completed
description: Cron task processed 11,049 sessions; wrote 102 new memories, skipped 10,736 idempotent
resource: agentmemory://observation/obs_my2scjt1_04f8ea72487e
tags: ["memory distillation", "idempotent migration", "basic-memory", "cron task", "commandrun"]
timestamp: 2026-12-25T09:25:56.677732+00:00
source: agentmemory
session_id: local-d112adc5d85b1001c0f0e8819a557fb021f7c401884478ad9e741d9525ce6c23
importance: 5
confidence: 1
---
# Summary

A memory distillation script executed successfully as a scheduled cron task, processing over 11,000 sessions and writing 102 new memory entries while skipping 10,736 already-processed (idempotent) sessions. No sessions lacked content. The operation finished in about 21 seconds with exit code 0, populating the basic-memory notes directory.

## Facts
- Command: python3 /home/davec/.hermes/scripts/am_to_basic_memory.py run from /home/davec
- Total sessions: 11049 across 23 pages; distillable: 10838
- Written: 102 | skipped (idempotent): 10736 | no-content: 0
- Notes directory: /home/davec/.startup/basic-memory/summary/agentmemory
- Exit code: 0 (STEP3_EXIT=0); duration: 20864 ms; no error
- Task ID: cron:df2ba22a5941:8175fa38d44e4fd293a6e6778f647e64

## Concepts
- memory distillation
- idempotent migration
- basic-memory
- cron task

## Files
- `/home/davec/.hermes/scripts/am_to_basic_memory.py`
- `/home/davec/.startup/basic-memory/summary/agentmemory`

_Importance: 5 · Confidence: 1_
