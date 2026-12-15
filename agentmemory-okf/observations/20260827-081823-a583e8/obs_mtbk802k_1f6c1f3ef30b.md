---
type: Search
title: Search for Memory Provider and Status patterns
description: Searching codebase for memory management and status handling
resource: agentmemory://observation/obs_mtbk802k_1f6c1f3ef30b
tags: ["memory provider", "status management", "MCP status", "task status", "search"]
timestamp: 2026-08-27T13:29:51.450281+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 3
confidence: 1
---
# Summary

The agent searched for "Memory Provider" and "status" patterns to locate relevant code for memory management and status tracking. The search revealed how status is handled in MCP pickers, Kanban tasks, and web models.

## Facts
- Found 'memory_provider' in web_models.py at line 747.
- Identified multiple status-related constants and logic in mcp_picker.py (_STATUS_INSTALLED, _STATUS_ENABLED, etc.).
- kanban_decompose.py contains logic checking for task status != "triage".
- focus_view.py contains status bar segment management logic.

## Concepts
- memory provider
- status management
- MCP status
- task status

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_decompose.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/focus_view.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_models.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/mcp_picker.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/oneshot.py`

_Importance: 3 · Confidence: 1_
