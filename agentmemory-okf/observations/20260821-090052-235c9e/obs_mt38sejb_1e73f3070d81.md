---
type: Search
title: Found command.dispatch usage in methods_tools.py
description: grep for command.dispatch references in tui_gateway methods
resource: agentmemory://observation/obs_mt38sejb_1e73f3070d81
tags: ["command dispatch pattern", "method routing", "tui_gateway", "search"]
timestamp: 2026-08-21T17:47:38.516857+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

Searched for command.dispatch references in methods_tools.py to understand how command routing works in the tui_gateway. Found the main handler decorated at line 445 and multiple call sites (lines 1169, 1197, 1225) that route snapshot restore and skill commands through command.dispatch rather than returning errors.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- Line 445: @method("command.dispatch") decorator registers the command dispatch handler
- Line 17: comment notes command.dispatch is used by _handle_message quick_commands exec paths
- Lines 1166-1197: code routes directly to command.dispatch for snapshot restore and skill commands instead of returning errors
- Line 1225: skill command path uses command.dispatch with _cmd_key
- grep exit_code: 0, no errors

## Concepts
- command dispatch pattern
- method routing
- tui_gateway

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
