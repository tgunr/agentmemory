---
type: FileRead
title: Read methods_tools.py commands.catalog implementation (lines 250-350)
description: Registry-backed slash command catalog builder for TUI
resource: agentmemory://observation/obs_mt2zkdfj_f8cc9eb9507b
tags: ["slash command catalog", "TUI RPC method", "command registry", "quick commands", "skill commands", "fileread"]
timestamp: 2026-08-21T13:29:27.285292+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 4
confidence: 1
---
# Summary

The commands.catalog RPC builds a categorized slash-command catalog for the TUI by combining the registry, TUI extras (deduped), user quick_commands, and skill commands. It canonicalizes aliases and surfaces metadata needed for rendering and ranking.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py
- Method registered as @method("commands.catalog")
- Imports COMMAND_REGISTRY, SUBCOMMANDS, _build_description from hermes_cli.commands
- Skips commands in _TUI_HIDDEN set or with gateway_only=True
- Builds canon dict mapping lowercased command and alias names to canonical form
- Iterates _TUI_EXTRA list with dedup guard against canon collisions (e.g. /compact, /sessions)
- Loads quick_commands from config; buckets them under "User commands" category
- Quick command descriptions truncated to 120 chars with ellipsis
- Scans skill commands via agent.skill_commands.scan_skill_commands with usage and origin metadata
- Output includes all_pairs, categorized cat_map, cat_order, and skills dict

## Concepts
- slash command catalog
- TUI RPC method
- command registry
- quick commands
- skill commands

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 4 · Confidence: 1_
