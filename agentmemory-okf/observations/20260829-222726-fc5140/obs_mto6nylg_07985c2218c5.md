---
type: discovery
title: Hermes slash command dispatch skill viewed
description: skill_view: hermes-slash-command-dispatch
resource: agentmemory://observation/obs_mto6nylg_07985c2218c5
tags: ["slash command dispatch", "Hermes quick_commands", "autocomplete completer", "profile config isolation", "discovery"]
timestamp: 2026-09-05T09:31:21.695078+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 3
confidence: 1
---
# Summary

The user viewed the hermes-slash-command-dispatch skill documentation, which describes three root causes for Hermes slash command failures: invalid type: slash configs (should be exec or alias), profile-isolated quick_commands configs, and a visibility gap where commands execute but never appear in the slash autocomplete popover because the completer does not read quick_commands.

## Facts
- Skill name: hermes-slash-command-dispatch, version 1.0.0, author Hermes Agent
- Fixes empty-arg dispatch bugs and commands missing from autocomplete popover
- Root cause #1: quick_commands type must be exec or alias; type: slash is invalid and triggers unsupported type errors
- Root cause #2: quick_commands are profile-specific in ~/.hermes/profiles/<name>/config.yaml
- Root cause #3: autocomplete popover reads skill bundles/commands and built-in registry but NOT quick_commands, so commands can run yet remain invisible in the popup
- Relevant source files: cli.py, gateway/run.py, tui_gateway/methods_tools.py, hermes_cli/commands.py
- Tags: hermes, slash-command, dispatch, quick_commands, exec, shlex, shell-quoting

## Concepts
- slash command dispatch
- Hermes quick_commands
- autocomplete completer
- profile config isolation

## Files
- `hermes-slash-command-dispatch`

_Importance: 3 · Confidence: 1_
