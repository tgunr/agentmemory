---
type: Search
title: Search for command dispatch and quick_commands code paths
description: Grep across hermes_cli, tui_gateway, gateway for dispatch/quick_commands references
resource: agentmemory://observation/obs_mtok820g_ec41ad49b90b
tags: ["command dispatch", "quick_commands", "slash command routing", "TUI gateway", "search"]
timestamp: 2026-09-05T15:50:54.179587+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

Grepped the hermes-agent codebase for dispatch and quick_commands references to map out how slash commands and quick commands are resolved. Found that command.dispatch is the central fallback used by both the TUI gateway (slash.exec routing) and session notifications, while quick_commands are configured in config_defaults and surfaced in CLI info, bang_shell, and the TUI catalog. This maps the dispatch pipeline for further investigation.

## Facts
- quick_commands config default is in hermes_cli/config_defaults.py:1538
- cli_info_mixin.py:335-338 displays configured quick commands
- bang_shell.py:93/117 reuses quick_commands sanitizer and shell=True execution
- tui_gateway/server.py:3118: slash.exec routes to command.dispatch
- tui_gateway/session_notifications.py:157 calls _methods["command.dispatch"]
- tui_gateway/methods_slash.py:232 compress session shared by command.dispatch
- tui_gateway/methods_tools.py:158 command.dispatch display-only result; :368 _catalog_quick_commands
- tui_gateway/AGENTS.md documents slash command flow: slash.exec → _SlashWorker; command.dispatch fallback

## Concepts
- command dispatch
- quick_commands
- slash command routing
- TUI gateway

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_info_mixin.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_notifications.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_slash.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/AGENTS.md`

_Importance: 4 · Confidence: 1_
