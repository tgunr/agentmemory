---
type: Search
title: Search 'triage' across Python files in hermes-agent
description: Content-mode search in /Users/davec/.hermes/hermes-agent, 30 matches across kanban-related modules
resource: agentmemory://observation/obs_muqkpcp9_1bbc5a2f1de9
tags: ["kanban board task states", "triage workflow", "auto-decompose via auxiliary LLM", "dashboard drag-drop", "search"]
timestamp: 2026-10-02T06:19:35.947496+00:00
source: agentmemory
session_id: 20261002_011838_908e51
importance: 3
confidence: 1
---
# Summary

A content search for 'triage' across Python files in the hermes-agent codebase surfaced how the kanban board uses triage as a distinct task state and workflow stage. The matches show triage serves both as a landing state for new or ambiguous tasks and as an auto-decompose trigger handled by the auxiliary LLM.

## Facts
- Search pattern 'triage' in *.py under /Users/davec/.hermes/hermes-agent returned total_count 30 with limit 30.
- plugin_api.py defines BOARD_COLUMNS = ["triage", "todo", "scheduled", "ready", "running", "blocked", "review", "done"] at line 169.
- kanban_tools.py parses a boolean 'triage' arg (lines 1048-1049) and passes it through to task creation; the schema at lines 431-432 says true means the task lands in 'triage' instead of 'todo'.
- Dashboard drag-drop logic treats 'triage' specially: no current-state query is needed (plugin_api.py lines 568-591).
- gateway/kanban_watchers_dispatcher.py auto-decomposes triage tasks into child tasks via the auxiliary LLM (list_triage_ids at line 261, per-tick cap) before dispatch fans out.
- kanban_watchers_notifier.py treats status in {"blocked", "triage"} as notifiable and pings triage decision/attention via gateway.kanban.ping.triage (lines 419-432).
- cron/blueprint_catalog.py line 152 associates the 'email-inbox-triage' skill with a cron job.

## Concepts
- kanban board task states
- triage workflow
- auto-decompose via auxiliary LLM
- dashboard drag-drop

## Files
- `/Users/davec/.hermes/hermes-agent/plugins/kanban/dashboard/plugin_api.py`
- `/Users/davec/.hermes/hermes-agent/tools/kanban_tools.py`
- `/Users/davec/.hermes/hermes-agent/tools/kanban_tools_schemas.py`
- `/Users/davec/.hermes/hermes-agent/gateway/kanban_watchers_dispatcher.py`
- `/Users/davec/.hermes/hermes-agent/gateway/kanban_watchers_notifier.py`
- `/Users/davec/.hermes/hermes-agent/cron/blueprint_catalog.py`

_Importance: 3 · Confidence: 1_
