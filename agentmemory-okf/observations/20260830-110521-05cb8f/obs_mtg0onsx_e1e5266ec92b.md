---
type: CommandRun
title: Ran AM to Basic Memory conversion script
description: Processed 1713 sessions, distilled 56, wrote 15 new notes
resource: agentmemory://observation/obs_mtg0onsx_e1e5266ec92b
tags: ["memory distillation", "Basic Memory", "idempotent writes", "agent session summarization", "commandrun"]
timestamp: 2026-08-30T16:21:47.262203+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 4
confidence: 1
---
# Summary

A memory distillation pipeline was run to convert agent session data into Basic Memory notes. It produced 15 new notes and skipped 41 duplicates via idempotency, indicating the incremental sync is working as intended.

## Facts
- Command: cd /Users/davec && python3 .hermes/scripts/am_to_basic_memory.py 2>&1 | tail -4
- Script reported total sessions: 1713, distillable: 56
- Result: written 15, skipped (idempotent) 41, no-content 0
- Exit code 0 with no error; notes directory: /Users/davec/.startup/basic-memory/summary/agentmemory

## Concepts
- memory distillation
- Basic Memory
- idempotent writes
- agent session summarization

## Files
- `/Users/davec/.hermes/scripts/am_to_basic_memory.py`
- `/Users/davec/.startup/basic-memory/summary/agentmemory`

_Importance: 4 · Confidence: 1_
