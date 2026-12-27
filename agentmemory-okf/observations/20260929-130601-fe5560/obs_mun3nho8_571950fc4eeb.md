---
type: FileRead
title: Viewed hermes-slash-command-dispatch skill
description: Debugging guide for Hermes slash command dispatch and autocomplete visibility
resource: agentmemory://observation/obs_mun3nho8_571950fc4eeb
tags: ["quick_commands", "slash command dispatch", "autocomplete popover", "shlex", "shell quoting", "Hermes profiles", "fileread"]
timestamp: 2026-09-29T19:58:57.074319+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 6
confidence: 1
---
# Summary

The skill documents three root causes for Hermes slash command failures: invalid type: slash (only exec/alias are valid), per-profile config scoping, and an autocomplete visibility gap where quick_commands execute via dispatch but are never listed by SlashCommandCompleter. It advises checking the config type first. Content was truncated mid-way through Root cause #3.

## Facts
- Skill covers empty-arg dispatch bugs and commands that run but are missing from the autocomplete popover
- Root cause 1: quick_commands type must be exec or alias; type: slash is invalid and errors in cli.py, gateway/run.py, and tui_gateway/methods_tools.py
- Root cause 2: quick_commands are per-profile, defined in ~/.hermes/profiles/<name>/config.yaml; shared scripts can use absolute ~/.hermes paths
- Root cause 3: autocomplete popover (complete.slash -> SlashCommandCompleter -> get_skill_commands) does not read quick_commands; only skill bundles/commands, plugin commands, and built-in COMMANDS
- command.dispatch RPC does read quick_commands, so unregistered quick_commands still run when typed but are not offered in the popover
- Tags: hermes, slash-command, dispatch, quick_commands, exec, shlex, shell-quoting

## Concepts
- quick_commands
- slash command dispatch
- autocomplete popover
- shlex
- shell quoting
- Hermes profiles

## Files
- `~/.hermes/profiles/<name>/config.yaml`

_Importance: 6 · Confidence: 1_
