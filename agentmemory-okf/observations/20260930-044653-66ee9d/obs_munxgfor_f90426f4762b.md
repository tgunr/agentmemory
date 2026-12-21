---
type: Search
title: Locate COMMAND_REGISTRY definition for "branch" dispatch
description: Attempted grep in cli.py failed; registry found in commands.py
resource: agentmemory://observation/obs_munxgfor_f90426f4762b
tags: ["COMMAND_REGISTRY", "command dispatch", "CLI subcommands", "CommandDef", "gateway platform commands", "Ctrl+P command palette", "search"]
timestamp: 2026-09-30T09:53:16.392940+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 4
confidence: 1
---
# Summary

The search for where the "branch" command is dispatched assumed cli.py was the main CLI module, but that file does not exist. Grepping for COMMAND_REGISTRY instead revealed the registry lives in hermes_cli/commands.py, with consumers in cli_modal_mixin.py (Ctrl+P palette) and commands_platforms.py (gateway platform command derivations). This redirects the investigation toward commands.py as the source of truth for command definitions and dispatch.

## Facts
- /Users/davec/.hermes/hermes-agent/hermes_cli/cli.py does not exist (grep: No such file or directory, exit_code 0)
- COMMAND_REGISTRY is defined as `COMMAND_REGISTRY: list[CommandDef] = [` at /Users/davec/.hermes/hermes-agent/hermes_cli/commands.py:51
- commands.py:4 notes subcommand mapping, autocomplete, and registry-driven behavior; adding a command means adding to COMMAND_REGISTRY
- commands.py:345 and :352 iterate COMMAND_REGISTRY to build lookup maps keyed by cmd.name, *cmd.aliases
- commands.py:373-374 build `f"/{_cmd.name}": list(_cmd.subcommands)` for commands with subcommands
- commands_platforms.py:1,12,26 derives Telegram/Discord/Slack gateway platform commands from COMMAND_REGISTRY, filtered by _is_gateway_available
- cli_modal_mixin.py:407 builds flat (command, category, desc) rows for the Ctrl+P palette from COMMAND_REGISTRY
- Other referenced helpers: _iter_plugin_command_entries, _resolve_config_gates

## Concepts
- COMMAND_REGISTRY
- command dispatch
- CLI subcommands
- CommandDef
- gateway platform commands
- Ctrl+P command palette

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/commands.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/commands_platforms.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_modal_mixin.py`

_Importance: 4 · Confidence: 1_
