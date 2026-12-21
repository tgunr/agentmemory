---
type: FileRead
title: SlashCommandCompleter class read from commands.py
description: Lines 1565+ of hermes_cli/commands.py, slash command autocomplete logic
resource: agentmemory://observation/obs_mtf7zi8s_03e44627dcef
tags: ["slash command autocomplete", "stacked skill commands", "skill command normalization", "hermes_cli", "fileread"]
timestamp: 2026-08-30T02:58:24.407993+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 5
confidence: 1
---
# Summary

Read the SlashCommandCompleter class from the Hermes CLI commands module. The class implements slash-command autocompletion including stacked skill-command chaining with a depth cap, skill token normalization, and providers for skill commands and bundles. This is core CLI UX infrastructure for invoking skills via slash commands.

## Facts
- Class SlashCommandCompleter(Completer) provides autocomplete for built-in slash commands, subcommands, and skill commands
- Constructor accepts skill_commands_provider, command_filter, and skill_bundles_provider callables; initializes a file cache for fuzzy @ completions
- _normalize_skill_token() canonicalizes skill tokens to hyphenated/slug form, treating underscores and hyphens as interchangeable, mirroring resolve_skill_command_key() in agent/skill_commands.py
- _stacked_skill_completions() supports chaining multiple skill commands (e.g. /skill-a /skill-b do XYZ), capped at _MAX_STACKED_SKILLS (default 5) imported from agent.skill_commands
- Skill chain completion stops when a non-skill token appears, the cap is reached, or the user types plain instruction text

## Concepts
- slash command autocomplete
- stacked skill commands
- skill command normalization
- hermes_cli

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/commands.py`

_Importance: 5 · Confidence: 1_
