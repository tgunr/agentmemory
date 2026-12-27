---
type: Search
title: Search for slash command handlers in cli_commands_mixin.py
description: Grepped for "def _handle_" to find registered command handlers
resource: agentmemory://observation/obs_munxhf2o_9a2d622cafc0
tags: ["slash command handlers", "CLI command registry", "command dispatch pattern", "search"]
timestamp: 2026-09-30T09:54:02.254280+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 4
confidence: 1
---
# Summary

Searched the CLI commands mixin for all registered slash command handlers. The result enumerates 38 handler methods following the _handle_<name>_command pattern. Notably, no compress command handler exists, indicating the 'compress' slash command is either handled elsewhere or not yet implemented.

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/hermes_cli/cli_commands_mixin.py
- 38 handler methods found, ranging from _handle_rollback_command to _handle_wake_command
- No _handle_compress_command exists in the handler list
- Handlers follow naming convention _handle_<command>_command

## Concepts
- slash command handlers
- CLI command registry
- command dispatch pattern

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_commands_mixin.py`

_Importance: 4 · Confidence: 1_
