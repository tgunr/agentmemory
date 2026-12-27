---
type: Search
title: SlashCommandCompleter class and get_completions method located
description: In hermes_cli/commands.py autocomplete implementation
resource: agentmemory://observation/obs_mtf7z8zk_eb5210f3d886
tags: ["slash command autocomplete", "prompt-toolkit Completer", "@ context completion", "search"]
timestamp: 2026-08-30T02:58:12.413020+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 4
confidence: 1
---
# Summary

A search for SlashCommandCompleter, quick_commands, and get_completions in the commands.py file located the completer class at line 1565 and its get_completions method at line 2205. The method handles slash command prefix detection and falls back to @ context completion for non-slash input.

## Facts
- SlashCommandCompleter class defined at line 1565 in /Users/davec/.hermes/hermes-agent/hermes_cli/commands.py
- get_completions method defined at line 2205
- get_completions checks if text starts with "/" for slash command completion
- Fallback to @ context completion (Claude Code-style) when text doesn't start with "/"
- Search returned 14 total matches across the file

## Concepts
- slash command autocomplete
- prompt-toolkit Completer
- @ context completion

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/commands.py`

_Importance: 4 · Confidence: 1_
