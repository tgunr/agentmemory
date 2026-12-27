---
type: file_edit
title: Hermes slash-command dispatch skill updated for invalid type: slash
description: Documents quick_commands type validation and per-profile Hermes config in the slash-command dispatch skill
resource: agentmemory://observation/obs_mt4iz05c_a4c8efe403d4
tags: ["Hermes slash commands", "quick_commands config validation", "exec and alias command types", "profile-specific config.yaml", "CLI gateway TUI dispatch paths", "file_edit"]
timestamp: 2026-08-22T15:20:28.795233+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 4
confidence: 1
---
# Summary

The Hermes slash-command dispatch skill was edited to document two common failure modes: invalid quick_commands type: slash and missing quick_commands in a profile config. It clarifies that only exec and alias are valid and that dispatch failures can appear differently across the CLI, gateway, and TUI paths. The edit is documentation-focused and aims to speed diagnosis and fixes.

## Facts
- The patch adds a diagnostic that an error like Quick command '/route' has unsupported type (supported: 'exec', 'alias') usually means the config entry has type: slash, which is invalid because quick_commands types accept only exec and alias.
- Unsupported-type handling occurs in cli.py, gateway/run.py, and tui_gateway/methods_tools.py command.dispatch; the exec and alias branches are skipped and the command can fall through to skill, bundle, or plugin checks before reporting not a quick/plugin/bundle/skill command.
- The fix is to set type: exec for shell commands or type: alias for redirects to another slash command; args_hint and description are optional metadata.
- The patch adds root cause #2: quick_commands are defined in each profile's own config.yaml under ~/.hermes/profiles/<name>/config.yaml, so a command missing in another profile must be added there.
- Shared scripts can be reused via absolute ~/.hermes/... paths from the default profile skills directory.
- The updated guidance says failures are either caused by the wrong config type or by the dispatch layer not passing the user's typed args into the configured shell command; empty argv and literal quote arguments remain separate symptoms.

## Concepts
- Hermes slash commands
- quick_commands config validation
- exec and alias command types
- profile-specific config.yaml
- CLI gateway TUI dispatch paths

## Files
- `/Users/davec/.hermes/skills/hermes-slash-command-dispatch/SKILL.md`

_Importance: 4 · Confidence: 1_
