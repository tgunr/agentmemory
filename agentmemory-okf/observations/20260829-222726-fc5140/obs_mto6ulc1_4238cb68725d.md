---
type: Observation
title: Loaded hermes-slash-command-dispatch skill
description: Skill documentation for fixing Hermes slash commands that error or are missing from autocomplete
resource: agentmemory://observation/obs_mto6ulc1_4238cb68725d
tags: ["Hermes slash commands", "quick_commands configuration", "command dispatch", "shlex and shell quoting", "SlashCommandCompleter", "per-profile config", "observation"]
timestamp: 2026-09-05T09:36:31.101527+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 4
confidence: 1
---
# Summary

Loaded the Hermes slash-command dispatch skill to diagnose failing slash commands. It identifies three root causes: invalid quick_commands type: slash, missing per-profile config entries, and autocomplete popover registration that ignores quick_commands. The guidance covers fixing dispatch and visibility issues for Hermes command handling.

## Facts
- Skill hermes-slash-command-dispatch is version 1.0.0, authored by Hermes Agent, MIT licensed, supported on macOS and Linux; tags include hermes, slash-command, dispatch, quick_commands, exec, shlex, shell-quoting.
- quick_commands type accepts only exec and alias; type: slash is invalid and triggers "Quick command 'X' has unsupported type (supported: 'exec', 'alias')" in cli.py, gateway/run.py, and tui_gateway/methods_tools.py command.dispatch.
- Fix for invalid type is setting type: exec for shell commands or type: alias for redirects to another slash command; args_hint and description are optional metadata.
- Each profile has its own config.yaml at ~/.hermes/profiles/<name>/config.yaml, so a quick_command defined in one profile may be missing from another; scripts can be shared via absolute ~/.hermes paths.
- Autocomplete uses complete.slash to SlashCommandCompleter in hermes_cli/commands.py and get_skill_commands(), which reads skill bundles, skill commands, plugin commands, and built-in COMMANDS but does not read quick_commands; command.dispatch reads quick_commands, so a quick_command can run yet be absent from the popover.
- Symptom "No prompt. Usage: optimize.py \"your text\"" means the script received empty argv; literal quote characters in arguments indicate a shlex/shell-quoting problem.
- A command working directly in a terminal but failing through the slash handler indicates the dispatch layer is not passing typed arguments into the configured shell command.

## Concepts
- Hermes slash commands
- quick_commands configuration
- command dispatch
- shlex and shell quoting
- SlashCommandCompleter
- per-profile config

## Files
- `cli.py`
- `gateway/run.py`
- `tui_gateway/methods_tools.py`
- `hermes_cli/commands.py`
- `~/.hermes/profiles/<name>/config.yaml`

_Importance: 4 · Confidence: 1_
