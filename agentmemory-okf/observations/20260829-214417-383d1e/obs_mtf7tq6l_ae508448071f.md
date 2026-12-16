---
type: FileRead
title: Read hermes_cli/main.py CLI definitions
description: Examining session management subcommands
resource: agentmemory://observation/obs_mtf7tq6l_ae508448071f
tags: ["CLI subcommands", "FTS5 optimization", "data migration/repair", "session management", "fileread"]
timestamp: 2026-08-30T02:53:54.762649+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 3
confidence: 1
---
# Summary

The agent is inspecting the CLI implementation in main.py, specifically focusing on session maintenance commands. This provides insight into how sessions are archived, optimized, and repaired from legacy marker bugs.

## Facts
- The CLI includes a 'sessions archive' command for soft-hiding sessions based on age filters.
- The 'sessions optimize' command reclaims disk space via FTS5 segment merging and VACUUM.
- The 'sessions clean-markers' command repairs stale tool-call markers (e.g., "[memory]") left by a bug before fix #78148.
- The marker cleaning process only modifies the 'content' column to avoid side effects on 'tool_calls'.

## Concepts
- CLI subcommands
- FTS5 optimization
- data migration/repair
- session management

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/main.py`

_Importance: 3 · Confidence: 1_
