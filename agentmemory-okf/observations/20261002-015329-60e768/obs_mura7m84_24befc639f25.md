---
type: subagent
title: Hermes slash-command dispatch skill documented fixes
description: skill_view for hermes-slash-command-dispatch v1.0.0
resource: agentmemory://observation/obs_mura7m84_24befc639f25
tags: ["Hermes slash command dispatch", "quick_commands profile config", "shell-quoting shlex", "subagent"]
timestamp: 2026-10-02T18:13:38.492608+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 6
confidence: 1
---
# Summary

Viewed the hermes-slash-command-dispatch skill document via skill_view. It documents three root causes for Hermes slash command failures: invalid type: slash config (only exec/alias valid), profile-scoped quick_commands, and autocomplete visibility gaps because the popover completer excludes quick_commands even though command.dispatch can run them.

## Facts
- Skill name: hermes-slash-command-dispatch, version 1.0.0, author Hermes Agent, MIT license
- Fixes slash command dispatch bugs: empty-arg errors and commands missing from autocomplete popover
- Root cause #1: quick_commands type must be exec or alias; type: slash causes "unsupported type" errors in cli.py, gateway/run.py, and tui_gateway/methods_tools.py
- Root cause #2: quick_commands are profile-specific (~/.hermes/profiles/<name>/config.yaml)
- Root cause #3: autocomplete popover (complete.slash → SlashCommandCompleter → get_skill_commands) reads skill bundles, skill commands, plugin commands, and built-in COMMANDS registry, but NOT quick_commands
- command.dispatch RPC reads quick_commands so they run but do not appear in the popover
- Tags: hermes, slash-command, dispatch, quick_commands, exec, shlex, shell-quoting

## Concepts
- Hermes slash command dispatch
- quick_commands profile config
- shell-quoting shlex

## Files
- `skills/hermes-slash-command-dispatch`

_Importance: 6 · Confidence: 1_
