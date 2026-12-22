---
type: FileRead
title: Read methods_tools.py lines 26-50
description: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
resource: agentmemory://observation/obs_mt4gsytk_a792ad77f85a
tags: ["@method decorator RPC registration", "shell variable substitution ($1, $@)", "battery status monitoring", "TUI gateway methods", "fileread"]
timestamp: 2026-08-22T14:19:47.909312+00:00
source: agentmemory
session_id: 20260822_091420_0f58d0
importance: 3
confidence: 1
---
# Summary

Read a slice of the TUI gateway methods file showing shell argument substitution logic and the system.battery method handler. The battery method delegates to agent.battery and returns a structured status payload for the status-bar read-out, illustrating the @method decorator pattern used to expose host capabilities to the TUI.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py, 2599 total lines, 101755 bytes
- Lines 26-30: shell command placeholder substitution for $1/$@ with double-quoted, single-quoted, and bare variants
- Line 33: @method("system.battery") decorator registers a TUI gateway RPC method
- Lines 34-50: battery handler imports agent.battery (battery_category, read_battery) and returns available/percent/plugged status
- Read was offset=26 limit=25, output shows lines 26-50 of 2599

## Concepts
- @method decorator RPC registration
- shell variable substitution ($1, $@)
- battery status monitoring
- TUI gateway methods

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 3 · Confidence: 1_
