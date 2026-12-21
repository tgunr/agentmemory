---
type: CommandRun
title: Found observation memory files in state store
description: Searched state_store.db for mem:obs binary files
resource: agentmemory://observation/obs_mrxfafex_af9a27451411
tags: ["agent memory storage", "state store", "observation files", "binary file storage", "commandrun"]
timestamp: 2026-07-23T11:23:17.765335+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 4
confidence: 1
---
# Summary

The terminal searched the state_store.db directory for observation memory files matching mem:obs*. It found 10 binary files with URL-encoded names, indicating the agent memory system stores observations as individual .bin files with either timestamp or event-ID based naming.

## Facts
- Command: find /Users/davec/data/agentmemory/data/state_store.db -name 'mem%3Aobs*' 2>/dev/null | head -10
- Found 10 .bin files matching mem:obs pattern under state_store.db
- Files use URL-encoded names (mem%3Aobs%)
- Two naming conventions: timestamp-based (mem%3Aobs%3A20260720_141942_a3ced1.bin) and event-based (mem%3Aobs%3Aevt_f8be3913f001EVksKvuVmOt7nQ.bin)
- Exit code 0, no errors

## Concepts
- agent memory storage
- state store
- observation files
- binary file storage

## Files
- `/Users/davec/data/agentmemory/data/state_store.db`

_Importance: 4 · Confidence: 1_
