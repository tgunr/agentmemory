---
type: Search
title: Searched cwd follow patterns in terminal_tool.py
description: Found per-session cwd records comment block at lines 1137-1147
resource: agentmemory://observation/obs_msaini53_c3eb62377b95
tags: ["per-session cwd records", "cwd rearchitecture", "wrong-worktree bug", "terminal session state management", "search"]
timestamp: 2026-08-01T15:18:26.957703+00:00
source: agentmemory
session_id: 20260801_094203_7f3ac6
importance: 4
confidence: 1
---
# Summary

Searched terminal_tool.py for cwd session follow patterns and found 11 matches, with the primary block at lines 1137-1147 documenting a per-session cwd records rearchitecture. The comments identify env.cwd as a global mutable timeshare between sessions that causes wrong-worktree bugs, with current workarounds including env.cwd_owner stamping, _last_known_cwd, and the file_tools ownership ladder. Step 1 of the rearchitecture is dual-write only.

## Facts
- Searched pattern: session_cwd_follow|cwd.*follow|terminal.*session.*cwd
- Target file: /Users/davec/.hermes/hermes-agent/tools/terminal_tool.py
- Total match count: 11
- Matches located at lines 1137-1147 documenting per-session cwd records (cwd rearchitecture, step 1)
- Step 1 is dual-write only; every site that learns a session's cwd writes to the per-session record
- Wrong-worktree bug class attributed to env.cwd being global mutable state shared across sessions
- Existing patches cited: env.cwd_owner stamping, _last_known_cwd, and ownership ladder in file_tools

## Concepts
- per-session cwd records
- cwd rearchitecture
- wrong-worktree bug
- terminal session state management

## Files
- `/Users/davec/.hermes/hermes-agent/tools/terminal_tool.py`

_Importance: 4 · Confidence: 1_
