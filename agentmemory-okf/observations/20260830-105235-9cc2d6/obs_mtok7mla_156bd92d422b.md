---
type: discovery
title: Hermes slash-command dispatch skill viewed
description: skill_view for hermes-slash-command-dispatch
resource: agentmemory://observation/obs_mtok7mla_156bd92d422b
tags: ["Hermes slash command dispatch", "quick_commands configuration", "slash command autocomplete", "discovery"]
timestamp: 2026-09-05T15:50:34.261040+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

The user viewed the hermes-slash-command-dispatch skill, which documents root causes and fixes for Hermes slash command dispatch bugs. It covers invalid type: slash config entries, profile-scoped quick_commands, and commands that run but are missing from the autocomplete popover because the completer does not read quick_commands.

## Facts
- Skill hermes-slash-command-dispatch v1.0.0 by Hermes Agent, MIT license, platforms macos/linux
- Config quick_commands.{name}.type accepts only exec and alias; type: slash causes unsupported type errors in cli.py, gateway/run.py, tui_gateway/methods_tools.py
- Each profile has its own config at ~/.hermes/profiles/{profile}/config.yaml; quick_commands are profile-scoped
- Autocomplete via SlashCommandCompleter (hermes_cli/commands.py) get_skill_commands reads skill bundles/commands, plugins, built-in COMMANDS but NOT quick_commands
- command.dispatch reads quick_commands so they execute but never appear in the / popover
- Symptoms include empty argv to scripts, literal quote characters in args, and terminal-vs-slash-handler failures

## Concepts
- Hermes slash command dispatch
- quick_commands configuration
- slash command autocomplete

## Files
- `cli.py`
- `gateway/run.py`
- `tui_gateway/methods_tools.py`
- `hermes_cli/commands.py`
- `methods_tools.py`
- `~/.hermes/profiles/{profile}/config.yaml`

_Importance: 5 · Confidence: 1_
