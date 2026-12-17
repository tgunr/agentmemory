---
type: discovery
title: Skill View: hermes-slash-command-dispatch
description: Documentation for troubleshooting Hermes slash commands
resource: agentmemory://observation/obs_mvf2kvox_d8df4dc6c7d7
tags: ["slash commands", "quick_commands", "autocomplete visibility", "profile configuration", "Hermes dispatch mechanism", "discovery"]
timestamp: 2026-10-19T09:46:28.590782+00:00
source: agentmemory
session_id: 20261019_043607_c23d64
importance: 5
confidence: 1
---
# Summary

The user retrieved the documentation for the 'hermes-slash-command-dispatch' skill. This skill provides a diagnostic guide for fixing bugs related to empty argument dispatch, invalid command types, and visibility issues in the autocomplete popover.

## Facts
- Quick commands only support two types: 'exec' and 'alias'. 'type: slash' is invalid.
- Slash commands are profile-specific; they must be defined in the local profile's config.yaml.
- Autocomplete popover (SlashCommandCompleter) does not include 'quick_commands'; it only reads skills, bundles, plugins, and built-in commands.
- Command dispatch and autocomplete visibility use different logic paths.

## Concepts
- slash commands
- quick_commands
- autocomplete visibility
- profile configuration
- Hermes dispatch mechanism

## Files
- `~/.hermes/profiles/<name>/config.yaml`
- `hermes_cli/commands.py`

_Importance: 5 · Confidence: 1_
