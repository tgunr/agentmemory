---
type: FileRead
title: Read methods_tools.py implementation details
description: Inspecting command discovery and deduplication logic
resource: agentmemory://observation/obs_mtf7soxa_64ede6bd7865
tags: ["command discovery", "deduplication logic", "plugin architecture", "TUI command registry", "fileread"]
timestamp: 2026-08-30T02:53:06.475938+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 4
confidence: 1
---
# Summary

The user is inspecting how commands are aggregated and categorized within the TUI gateway. This reveals the hierarchy of command discovery including config-based quick commands and external plugins.

## Facts
- The code implements a deduplication guard to prevent TUI extras from colliding with canonical registry commands.
- Commands are categorized into buckets: default registry, "User commands" (from quick_commands config), and "Plugin commands".
- Quick commands support 'exec' (with command) and 'alias' (with target) types.
- Plugin commands are loaded via hermes_cli.plugins.get_plugin_commands().
- Command descriptions are truncated to 120 characters for UI display.

## Concepts
- command discovery
- deduplication logic
- plugin architecture
- TUI command registry

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 4 · Confidence: 1_
