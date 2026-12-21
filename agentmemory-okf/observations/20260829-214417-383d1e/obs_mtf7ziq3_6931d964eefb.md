---
type: FileRead
title: Read slash-command completion logic in hermes_cli/commands.py
description: Lines 2205+ of get_completions method handling / command autocompletion
resource: agentmemory://observation/obs_mtf7ziq3_6931d964eefb
tags: ["slash command autocompletion", "CLI command completion", "skill commands", "subcommands", "fileread"]
timestamp: 2026-08-30T02:58:25.032023+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 4
confidence: 1
---
# Summary

Read the get_completions method which implements slash-command autocompletion in the Hermes CLI. It routes input to context, path, stacked-skill, dynamic (/skin, /personality, /tools, /handoff), static subcommand, or base-command completion depending on the text prefix and command structure.

## Facts
- File: /Users/davec/.hermes/hermes-agent/hermes_cli/commands.py
- Method get_completions handles slash-command (/) autocompletion for the Hermes CLI
- Supports @ context completion (Claude Code-style) via _context_completions
- Supports file path completion via _path_completions for non-slash input
- Handles stacked slash-skill invocations (e.g., /skill-a /skill-b) via _stacked_skill_completions
- Dynamic completions exist for /skin, /personality, /tools, and /handoff commands
- Static subcommand completions come from SUBCOMMANDS dict, gated by _command_allowed
- Base command completions iterate COMMANDS dict and skill bundles via _iter_skill_bundles

## Concepts
- slash command autocompletion
- CLI command completion
- skill commands
- subcommands

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/commands.py`

_Importance: 4 · Confidence: 1_
