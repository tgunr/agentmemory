---
type: Search
title: KANBAN environment variable usage across codebase
description: Searched *.py files in hermes-agent for kanban guidance terms
resource: agentmemory://observation/obs_muqkp9sd_5ef7b6747cff
tags: ["KANBAN environment variable isolation", "dispatcher-owned worker task gating", "HERMES_KANBAN_TASK", "kanban worktree path matching", "search"]
timestamp: 2026-10-02T06:19:32.171520+00:00
source: agentmemory
session_id: 20261002_011838_908e51
importance: 5
confidence: 1
---
# Summary

A file search for KANBAN-related terms in the hermes-agent codebase revealed extensive use of HERMES_KANBAN_* environment variables across scheduler, gateway, TUI, and tools modules. The dispatcher controls board/env scoping, worker tools gate operations on HERMES_KANBAN_TASK ownership, and project tree logic identifies kanban worktrees via a path regex. This establishes the kanban task isolation and environment inheritance model used by the agent.

## Facts
- Search found 30 total matches across 6 Python files
- Key env vars referenced: HERMES_KANBAN_TASK, HERMES_KANBAN_BOARD, HERMES_KANBAN_DB, HERMES_KANBAN_RUN_ID
- gateway/kanban_watchers_dispatcher.py manages HERMES_KANBAN_BOARD env var lifecycle (set/pop/restore)
- tools/kanban_tools.py defines KANBAN_LIST_DEFAULT_LIMIT=50 and KANBAN_LIST_MAX_LIMIT=200
- tui_gateway/project_tree.py uses regex _KANBAN_DIR_RE to match KANBAN-TASK worktree paths
- Only files with HERMES_KANBAN_TASK set and dispatcher-owned workers can mutate kanban task env

## Concepts
- KANBAN environment variable isolation
- dispatcher-owned worker task gating
- HERMES_KANBAN_TASK
- kanban worktree path matching

## Files
- `/Users/davec/.hermes/hermes-agent/cron/scheduler.py`
- `/Users/davec/.hermes/hermes-agent/gateway/kanban_watchers_dispatcher.py`
- `/Users/davec/.hermes/hermes-agent/gateway/kanban_watchers_notifier.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/project_tree.py`
- `/Users/davec/.hermes/hermes-agent/tools/kanban_tools.py`

_Importance: 5 · Confidence: 1_
