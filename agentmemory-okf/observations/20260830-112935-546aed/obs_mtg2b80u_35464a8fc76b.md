---
type: CommandRun
title: System health and data integrity check
description: Investigating data loss and symlink status in basic-memory repository
resource: agentmemory://observation/obs_mtg2b80u_35464a8fc76b
tags: ["git object recovery", "data integrity", "symlink loss", "sqlite database emptiness", "commandrun"]
timestamp: 2026-08-30T17:07:19.511626+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 8
confidence: 1
---
# Summary

A diagnostic command was run to assess the extent of data loss. The results indicate significant loss: summary files are gone, symlinks are missing, and the local SQLite memory database is empty, though some git objects remain intact.

## Facts
- Git status reports 0 changed or untracked files.
- The 96 summary files in summary/agentmemory/ are missing (count is 0).
- Git object a710701e is still an intact tree, suggesting blobs might be recoverable.
- .claude/agents-sdk symlinks are missing (GONE).
- The SQLite database note_content table is empty (0 rows).

## Concepts
- git object recovery
- data integrity
- symlink loss
- sqlite database emptiness

## Files
- `/Users/davec/basic-memory/summary/agentmemory/`
- `/Users/davec/.claude/agents-sdk`
- `/Users/davec/.basic-memory/memory.db`

_Importance: 8 · Confidence: 1_
