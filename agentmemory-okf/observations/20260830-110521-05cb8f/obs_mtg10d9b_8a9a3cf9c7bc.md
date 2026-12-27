---
type: CommandRun
title: Ran agentmemory-to-basic-memory sync script
description: 56 distillable sessions already synced; no new notes written
resource: agentmemory://observation/obs_mtg10d9b_8a9a3cf9c7bc
tags: ["agent memory", "basic memory", "idempotent sync", "session distillation", "commandrun"]
timestamp: 2026-08-30T16:30:53.466987+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 4
confidence: 1
---
# Summary

The sync script completed successfully but found no new distillable content because all 56 candidate sessions had already been written. The target notes directory exists, but no files matched the expected sid-named timestamp filename pattern.

## Facts
- Command executed from /Users/davec
- Script reported 1714 total sessions and 56 distillable sessions
- 0 notes written because all 56 distillable sessions were already synced idempotently
- 0 sessions had no content
- Notes directory: /Users/davec/.startup/basic-memory/summary/agentmemory
- 0 files in that directory matched the sid-named pattern ^20[0-9]{6}_[0-9]{6}_[0-9]+\.md$

## Concepts
- agent memory
- basic memory
- idempotent sync
- session distillation

## Files
- `/Users/davec/.hermes/scripts/am_to_basic_memory.py`
- `/Users/davec/.startup/basic-memory/summary/agentmemory`

_Importance: 4 · Confidence: 1_
