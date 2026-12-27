---
type: CommandRun
title: Read slash.exec handler implementation in methods_tools.py
description: Lines 1139-1280 of tui_gateway/methods_tools.py in hermes-agent
resource: agentmemory://observation/obs_mt4bmyhh_9cce8b4e09a4
tags: ["slash command routing", "command.dispatch", "HERMES_HOME profile override", "skill bundles", "plugin command handler", "commandrun"]
timestamp: 2026-08-22T11:55:09.458723+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 5
confidence: 1
---
# Summary

Read the slash.exec method implementation showing how slash commands are classified and routed: live slash output, pending input commands, worker-blocked snapshot commands, skill bundles, skill commands with HERMES_HOME profile rebinding, and plugin commands. This is core TUI command dispatch logic that determines which execution path each slash command takes.

## Facts
- Command executed: sed -n '1139,1280p' tui_gateway/methods_tools.py in /Users/davec/.hermes/hermes-agent
- The @method("slash.exec") handler routes slash commands through multiple paths before falling to the slash worker
- _PENDING_INPUT_COMMANDS are routed directly to command.dispatch to avoid frontend retry failures
- _WORKER_BLOCKED_COMMANDS (snapshot restore/rewind) return error 4018 directing users to command.dispatch
- Skill bundle commands are resolved via resolve_bundle_command_key and dispatched through command.dispatch
- Skill commands trigger error 4018 (use command.dispatch) after rebinding HERMES_HOME to session's profile_home (issue #88023)
- Plugin command handling begins with get_plugin_command_handler / resolve_plugin_command_r (truncated)

## Concepts
- slash command routing
- command.dispatch
- HERMES_HOME profile override
- skill bundles
- plugin command handler

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
