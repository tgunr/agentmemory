---
type: CommandRun
title: Grep search for command dispatch patterns in methods_tools.py
description: Searched command.dispatch, _PENDING_INPUT, resolve_bundle, _cmd_base in tui_gateway/methods_tools.py
resource: agentmemory://observation/obs_mt342hay_ad75a6d3c19d
tags: ["command dispatch", "slash command routing", "_PENDING_INPUT_COMMANDS", "resolve_bundle_command_key", "commandrun"]
timestamp: 2026-08-21T15:35:30.578447+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

A terminal grep was run to locate command dispatch routing logic in methods_tools.py. The results reveal how slash commands are processed: _cmd_base is extracted from command parts, pending input commands route to command.dispatch, blocked commands return errors, bundle commands use resolve_bundle_command_key, and unknown commands fall back to plugin handlers. This is exploration of the TUI gateway's command dispatch mechanism.

## Facts
- Command: grep -n "command.dispatch\|_PENDING_INPUT\|resolve_bundle\|_cmd_base" /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py | head -30
- Exit code: 0, no error
- Line 432: @method("command.dispatch") decorator definition
- Line 1142: _cmd_base = (_cmd_parts[0] if _cmd_parts else "").lower() — extracts base command from parts
- Line 1151-1155: _cmd_base in _PENDING_INPUT_COMMANDS routes directly to command.dispatch instead of error
- Line 1164-1170: _WORKER_BLOCKED_COMMANDS check blocks snapshot restore, suggests command.dispatch
- Line 1174-1179: resolve_bundle_command_key(_cmd_base) used to resolve skill bundle commands
- Line 1221-1228: Fallback to get_plugin_command_handler(_cmd_base) if _cmd_base is non-empty

## Concepts
- command dispatch
- slash command routing
- _PENDING_INPUT_COMMANDS
- resolve_bundle_command_key

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
