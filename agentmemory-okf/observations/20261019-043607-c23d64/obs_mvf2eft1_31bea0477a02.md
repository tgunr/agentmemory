---
type: discovery
title: Skill Knowledge: Hermes Slash Command Dispatch
description: Troubleshooting guide for Hermes slash command failures and visibility
resource: agentmemory://observation/obs_mvf2eft1_31bea0477a02
tags: ["slash command dispatch", "quick_commands", "autocomplete visibility", "Hermes profiles", "shell-quoting", "discovery"]
timestamp: 2026-10-19T09:41:28.065302+00:00
source: agentmemory
session_id: 20261019_043607_c23d64
importance: 5
confidence: 1
---
# Summary

The user retrieved the 'hermes-slash-command-dispatch' skill, which serves as a troubleshooting guide for Hermes slash command issues. It identifies root causes for dispatch failures (invalid types, missing profile configs) and visibility issues in the autocomplete UI.

## Facts
- Quick command types are restricted to 'exec' and 'alias'; 'type: slash' is invalid and causes dispatch errors.
- Quick commands are profile-specific and must be defined in the active profile's config.yaml (~/.hermes/profiles/<name>/config.yaml).
- Autocomplete popover visibility is driven by SlashCommandCompleter, which reads skills, bundles, and plugins, but NOT quick_commands.
- Dispatch errors often stem from incorrect shell quoting or empty argv when passing arguments to scripts.

## Concepts
- slash command dispatch
- quick_commands
- autocomplete visibility
- Hermes profiles
- shell-quoting

## Files
- `~/.hermes/profiles/<name>/config.yaml`

_Importance: 5 · Confidence: 1_
