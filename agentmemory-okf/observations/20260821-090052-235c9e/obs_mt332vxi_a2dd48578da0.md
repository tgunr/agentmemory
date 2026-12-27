---
type: FileRead
title: Read slash.exec handler in methods_tools.py
description: Lines 1120-1208 of tui_gateway/methods_tools.py
resource: agentmemory://observation/obs_mt332vxi_a2dd48578da0
tags: ["slash command dispatch", "command routing", "HERMES_HOME override", "TUI gateway", "fileread"]
timestamp: 2026-08-21T15:07:49.922616+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 4
confidence: 1
---
# Summary

Read the slash.exec method implementation showing how slash commands are dispatched in the Hermes TUI gateway, including live output checks, pending input routing, worker-blocked command restrictions, and bundle/skill command resolution with profile-specific HERMES_HOME binding.

## Facts
- slash.exec method handles slash command execution in the Hermes TUI gateway
- Live slash commands are checked via _live_slash_command_output before worker routing
- Pending input commands (_PENDING_INPUT_COMMANDS) route directly to command.dispatch to avoid frontend retry failures
- Worker-blocked commands (_WORKER_BLOCKED_COMMANDS) reject snapshot restore/rewind subcommands since they mutate live config/state
- Bundle commands are resolved via resolve_bundle_command_key when not a standard CLI command, then dispatched via command.dispatch
- Skill commands use get_skill_commands with HERMES_HOME override bound to the session's profile_home (#88023 context)
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py

## Concepts
- slash command dispatch
- command routing
- HERMES_HOME override
- TUI gateway

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 4 · Confidence: 1_
