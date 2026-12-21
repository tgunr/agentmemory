---
type: FileRead
title: Memory provider plugin discovery documentation
description: Read first 60 of 778 lines from plugins/memory/__init__.py
resource: agentmemory://observation/obs_mtbkbp79_6d74ef48219a
tags: ["memory provider plugin discovery", "Python entry points", "plugin precedence order", "fileread"]
timestamp: 2026-08-27T13:32:43.987098+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 4
confidence: 1
---
# Summary

Read the header docstring and imports of the memory provider discovery module, which defines how memory provider plugins are located and loaded across four sources with a specific precedence order where bundled providers take priority to prevent shadowing of shipped providers.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/plugins/memory/__init__.py
- File size: 30,385 bytes, 778 total lines (output truncated at line 60)
- Scans four sources for memory provider plugins: bundled providers, user-installed providers, project-local providers, and pip-installed entry points
- Precedence order is deliberately bundled wins, then user, then project, then entry point (reverse of general PluginManager order)
- Changing this precedence order is a breaking change, not a cleanup
- Only ONE provider can be active at a time, selected via memory.provider in config.yaml
- Entry point group: hermes_agent.memory_providers; synthetic user namespace: _hermes_user_memory
- Usage imports: from plugins.memory import discover_memory_providers, load_memory_provider

## Concepts
- memory provider plugin discovery
- Python entry points
- plugin precedence order

## Files
- `/Users/davec/.hermes/hermes-agent/plugins/memory/__init__.py`

_Importance: 4 · Confidence: 1_
