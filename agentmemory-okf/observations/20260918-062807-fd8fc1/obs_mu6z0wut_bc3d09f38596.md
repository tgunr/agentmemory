---
type: discovery
title: Hermes slash command dispatch skill documentation
description: Viewed hermes-slash-command-dispatch skill (v1.0.0)
resource: agentmemory://observation/obs_mu6z0wut_bc3d09f38596
tags: ["Hermes slash commands", "quick_commands dispatch", "autocomplete popover", "SlashCommandCompleter", "config profiles", "discovery"]
timestamp: 2026-09-18T13:05:06.388190+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 5
confidence: 1
---
# Summary

Viewed the hermes-slash-command-dispatch skill documentation detailing three root causes for Hermes slash command failures: invalid type: slash config (only exec and alias are supported), profile-scoped quick_commands missing from active profiles, and quick_commands absent from the autocomplete popover because SlashCommandCompleter does not read them. The skill provides fixes across cli.py, gateway/run.py, tui_gateway/methods_tools.py, and hermes_cli/commands.py.

## Facts
- Skill name: hermes-slash-command-dispatch, version 1.0.0, author Hermes Agent
- Tags: hermes, slash-command, dispatch, quick_commands, exec, shlex, shell-quoting
- Root cause #1: quick_commands.<name>.type accepts only exec and alias; type: slash is invalid and causes unsupported type errors in cli.py, gateway/run.py, and tui_gateway/methods_tools.py
- Root cause #2: quick_commands are profile-scoped in ~/.hermes/profiles/<name>/config.yaml; scripts can be shared via absolute ~/.hermes paths
- Root cause #3: autocomplete popover (SlashCommandCompleter in hermes_cli/commands.py) reads skill bundles, skill commands, plugin commands, and built-in COMMANDS registry but NOT quick_commands, so quick_commands run but never appear in the / popup
- Fix: set type to exec for shell commands or alias for redirect; add quick_command block to each profile's config.yaml

## Concepts
- Hermes slash commands
- quick_commands dispatch
- autocomplete popover
- SlashCommandCompleter
- config profiles

## Files
- `cli.py`
- `gateway/run.py`
- `tui_gateway/methods_tools.py`
- `hermes_cli/commands.py`
- `~/.hermes/profiles/<name>/config.yaml`

_Importance: 5 · Confidence: 1_
