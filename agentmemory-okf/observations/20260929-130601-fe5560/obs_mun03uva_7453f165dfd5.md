---
type: Search
title: Search for cron/system notification injection in Hermes TUI gateway
description: Explored how system notices get injected into live desktop sessions, using the Hermes agent's TUI gateway as a model
resource: agentmemory://observation/obs_mun03uva_7453f165dfd5
tags: ["PluginContext.inject_message", "Ink TUI", "desktop session injection", "cron notification pattern", "Python subprocess grep", "regex escape sequence warning", "search"]
timestamp: 2026-09-29T18:19:42.209835+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

The agent investigated how cron/system notifications inject messages into live desktop sessions, using the Hermes TUI gateway as the model. The grep located a single relevant file, plugin_inject.py, which hosts an Ink TUI/desktop implementation of PluginContext.inject_message, giving a concrete reference for synthetic row injection.

## Facts
- Grep searched /Users/davec/.hermes/hermes-agent/tui_gateway/ across *.py for patterns: system_notice, notice.insert, inject_message, append_notice.
- Only one matching file was found: plugin_inject.py.
- plugin_inject.py is described as an Ink TUI / desktop host for PluginContext.inject_message.
- The captured stdout was only 130 bytes (truncated at 3000 chars but effectively one file hit).
- A SyntaxWarning was emitted: "\|\|" is an invalid escape sequence in the regex; the fix is a raw string or double backslashes.
- The execute_code call completed successfully with exit_code 0 and duration 0.07 seconds.

## Concepts
- PluginContext.inject_message
- Ink TUI
- desktop session injection
- cron notification pattern
- Python subprocess grep
- regex escape sequence warning

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/plugin_inject.py`

_Importance: 3 · Confidence: 1_
