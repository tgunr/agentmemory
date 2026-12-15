---
type: discovery
title: Skill View: hermes-slash-command-dispatch
description: Troubleshooting guide for Hermes slash command dispatch errors
resource: agentmemory://observation/obs_mtkdjj7o_6655eef9717a
tags: ["slash commands", "quick_commands", "shell quoting", "autocomplete visibility", "profile configuration", "hermes slash-command dispatch", "discovery"]
timestamp: 2026-09-02T17:32:47.745425+00:00
source: agentmemory
session_id: 20260902_121428_4f936f
importance: 5
confidence: 1
---
# Summary

The user inspected the `hermes-slash-command-dispatch` skill to understand why slash commands might fail or be missing from autocomplete. The skill provides detailed root cause analysis for unsupported types, profile configuration mismatches, and autocomplete visibility issues.

## Facts
- The valid types for `quick_commands` are only `exec` and `alias`. `type: slash` is invalid and causes unsupported type errors.
- Quick commands are profile-specific and must be defined in each profile's `~/.hermes/profiles/<name>/config.yaml`.
- `quick_commands` do not appear in the autocomplete popover because the autocomplete mechanism (`SlashCommandCompleter`) only reads skill bundles, skill commands, plugins, and built-in commands, not `quick_commands`.
- Dispatch logic is handled in `cli.py`, `gateway/run.py`, and `tui_gateway/methods_tools.py`.

## Concepts
- slash commands
- quick_commands
- shell quoting
- autocomplete visibility
- profile configuration
- hermes slash-command dispatch

## Files
- `~/.hermes/profiles/<name>/config.yaml`

_Importance: 5 · Confidence: 1_
