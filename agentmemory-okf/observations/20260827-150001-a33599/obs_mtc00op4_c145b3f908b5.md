---
type: Search
title: Battery command codebase search
description: Searched *.py,*.ts,*.js for "/battery|battery" in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_mtc00op4_c145b3f908b5
tags: ["battery command", "status bar", "CLI config persistence", "system.battery RPC", "search"]
timestamp: 2026-08-27T20:52:03.957033+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 2
confidence: 1
---
# Summary

A codebase search for battery-related references returned 50 matches across three Python files in the Hermes agent project. The /battery command toggles a status-bar battery read-out, persists the setting as display.battery, and reads live battery data via agent.battery.read_battery. A system.battery RPC method is also exposed through tui_gateway/methods_tools.py.

## Facts
- Total match count: 50
- Matches found in cli.py, hermes_cli/focus_view.py, and tui_gateway/methods_tools.py
- cli.py defines _handle_battery_command at line 6132 and _battery_status_style at line 6123
- /battery command toggles, sets (on|off), or reports status of status-bar battery read-out; persists via save_config_value("display.battery", target)
- cli.py imports read_battery and format_battery from agent.battery at line 6143
- tui_gateway/methods_tools.py exposes @method("system.battery") at line 37 returning host battery status
- Status bar renders battery_label with category-based styling (e.g., "dim") in multiple snapshot/render paths (lines ~6307-7275)

## Concepts
- battery command
- status bar
- CLI config persistence
- system.battery RPC

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/focus_view.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 2 · Confidence: 1_
