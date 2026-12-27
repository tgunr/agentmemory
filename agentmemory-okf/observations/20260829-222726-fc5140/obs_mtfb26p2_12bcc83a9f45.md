---
type: discovery
title: Hermes slash-command dispatch troubleshooting skill
description: Root causes for empty-arg dispatch bugs and missing autocomplete entries
resource: agentmemory://observation/obs_mtfb26p2_12bcc83a9f45
tags: ["Hermes slash command", "quick_commands", "command dispatch", "shlex shell-quoting", "autocomplete popover", "discovery"]
timestamp: 2026-08-30T04:24:28.258434+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 7
confidence: 1
---
# Summary

The skill documents three root causes: invalid type: slash (must be exec or alias), missing quick_command definitions in non-default profiles, and visibility gaps where commands execute but are absent from autocomplete because quick_commands are not part of the skill-command registry. It advises checking config type first, then profile scoping, then registration for popover visibility.

## Facts
- quick_commands type accepts only 'exec' and 'alias'; 'slash' is invalid and falls through to unsupported type errors in cli.py, gateway/run.py, and tui_gateway/methods_tools.py
- quick_commands are defined per profile in ~/.hermes/profiles/<name>/config.yaml and do not propagate across profiles
- Autocomplete popover (complete.slash → SlashCommandCompleter → get_skill_commands()) reads skill bundles, skill commands, plugin commands, and built-in COMMANDS registry, but NOT quick_commands
- command.dispatch reads quick_commands, so unregistered quick_commands still run when typed but are not offered in the popover
- args_hint and description are optional metadata on quick_command entries

## Concepts
- Hermes slash command
- quick_commands
- command dispatch
- shlex shell-quoting
- autocomplete popover

_Importance: 7 · Confidence: 1_
