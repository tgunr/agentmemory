---
type: FileRead
title: Read TUI gateway methods
description: Examining slash command metadata registry logic
resource: agentmemory://observation/obs_mtf7tqs9_e4117d5209ab
tags: ["command registry", "metadata mapping", "slash commands", "deduplication logic", "TUI gateway", "fileread"]
timestamp: 2026-08-30T02:53:55.541655+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 5
confidence: 1
---
# Summary

The user is inspecting how the TUI gateway builds its list of available slash commands. This involves merging core registry commands, extra TUI commands, and user-configured quick commands into a categorized metadata structure.

## Facts
- The code constructs a metadata registry for TUI slash commands.
- It uses COMMAND_REGISTRY and SUBCOMMANDS from hermes_cli.commands.
- Commands are categorized into cat_map and organized by cat_order.
- A 'canon' dictionary tracks canonical command names and aliases for deduplication.
- It handles '_TUI_EXTRA' commands and user-defined 'quick_commands' from configuration.
- Includes a deduplication guard to ensure registry entries take precedence over extras.

## Concepts
- command registry
- metadata mapping
- slash commands
- deduplication logic
- TUI gateway

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
