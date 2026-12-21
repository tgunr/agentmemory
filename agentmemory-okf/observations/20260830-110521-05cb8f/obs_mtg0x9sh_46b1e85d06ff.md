---
type: CommandRun
title: Verify no orphaned agent memory summary files
description: Python check compares local .md summaries against active agentmemory sessions
resource: agentmemory://observation/obs_mtg0x9sh_46b1e85d06ff
tags: ["agent memory synchronization", "orphaned file detection", "session cleanup", "basic-memory", "commandrun"]
timestamp: 2026-08-30T16:28:29.005133+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 4
confidence: 1
---
# Summary

A validation script confirmed that all local agent memory summary markdown files correspond to active sessions, with zero orphaned "straggler" files found. The script cross-references session IDs from the agentmemory API against filenames and headers in the local summary directory. This ensures the basic-memory file store stays in sync with the session backend.

## Facts
- Command ran from /Users/davec using python3 inline script
- Script imports load_secret, _get, safe_summary, is_noise from .hermes/scripts/am_to_basic_memory
- Fetches sessions from /agentmemory/sessions API and filters out noise via is_noise()
- Scans ~/.startup/basic-memory/summary/agentmemory for .md files and extracts am_session IDs from headers
- Found 0 stragglers: no local summary files lack a corresponding active session
- Exit code 0, no errors

## Concepts
- agent memory synchronization
- orphaned file detection
- session cleanup
- basic-memory

## Files
- `.hermes/scripts/am_to_basic_memory.py`
- `~/.startup/basic-memory/summary/agentmemory/`

_Importance: 4 · Confidence: 1_
