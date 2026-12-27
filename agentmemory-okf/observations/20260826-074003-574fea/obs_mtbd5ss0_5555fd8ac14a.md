---
type: CommandRun
title: Listed Hermes CLI sessions via terminal
description: hermes sessions list output captured
resource: agentmemory://observation/obs_mtbd5ss0_5555fd8ac14a
tags: ["CLI session management", "hermes sessions", "commandrun"]
timestamp: 2026-08-27T10:12:11.311274+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 3
confidence: 1
---
# Summary

Ran hermes sessions list through the terminal to inspect active and recent sessions. The command succeeded and returned 20 rows showing session titles, workspaces, last active timestamps, and unique IDs. This provides visibility into session history and workspace distribution for debugging or session management.

## Facts
- Command executed: hermes sessions list 2&>1 | head -20
- Exit code: 0, no error returned
- Output table columns: Title, Workspace, Last Active, ID
- 20 session rows displayed in the list
- Workspaces observed: davec, Epoxy, and — (empty)
- Session ID formats include YYYYMMDD_HHMMSS_hash and cron_ prefix
- Recently active sessions include Standoff cones #3, hello #2, and Turboquant model work

## Concepts
- CLI session management
- hermes sessions

## Files
- `none`

_Importance: 3 · Confidence: 1_
