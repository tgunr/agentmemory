---
type: discovery
title: Skill View: hermes-slash-command-dispatch
description: Documentation for troubleshooting Hermes slash commands
resource: agentmemory://observation/obs_mu6vsqks_f1ee0cb7908f
tags: ["slash commands", "quick_commands", "command dispatch", "autocomplete visibility", "profile configuration", "discovery"]
timestamp: 2026-09-18T11:34:46.152045+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 5
confidence: 1
---
# Summary

The agent retrieved the 'hermes-slash-command-dispatch' skill, which provides troubleshooting steps for Hermes slash command failures. It identifies common issues like incorrect command types, profile-specific configuration gaps, and autocomplete visibility problems.

## Facts
- Slash commands with `type: slash` are invalid; only `exec` and `alias` are supported.
- Quick commands are profile-specific and must be defined in each profile's `config.yaml`.
- Autocomplete popover (SlashCommandCompleter) does not read `quick_commands`, only skill bundles, skill commands, plugin commands, and built-in commands.
- `command.dispatch` uses `quick_commands` for execution, creating a discrepancy between command visibility and command availability.

## Concepts
- slash commands
- quick_commands
- command dispatch
- autocomplete visibility
- profile configuration

## Files
- `~/.hermes/profiles/<name>/config.yaml`
- `hermes_cli/commands.py`

_Importance: 5 · Confidence: 1_
