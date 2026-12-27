---
type: FileRead
title: Read server.py command frozenset definitions
description: /Users/davec/.hermes/hermes-agent/tui_gateway/server.py lines 13340-13369
resource: agentmemory://observation/obs_mt38jvjg_898eb75579e6
tags: ["Python frozenset", "command dispatch", "TUI gateway server", "fileread"]
timestamp: 2026-08-21T17:41:00.646888+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 3
confidence: 1
---
# Summary

Read a section of the TUI gateway server.py defining command frozensets used for pending input handling and worker blocking, plus the start of a skill usage lookup function. This is routine file inspection of command routing logic.

## Facts
- Read offset 13340, limit 30, showing lines 13340-13369 of 15639 total lines; file is 651321 bytes and output was truncated
- _PENDING_INPUT_COMMANDS frozenset contains: retry, queue, q, steer, plan, goal, loop, proactive, moa, undo, learn, init, compress, compact
- _WORKER_BLOCKED_COMMANDS frozenset contains: snapshot, snap
- _skill_usage_lookup() function begins at line 13365 and builds (usage, origin) callables for the skill-command catalog
- Comment references slash.exec routing to command.dispatch internally instead of client-side fallback, citing issue #48848

## Concepts
- Python frozenset
- command dispatch
- TUI gateway server

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 3 · Confidence: 1_
