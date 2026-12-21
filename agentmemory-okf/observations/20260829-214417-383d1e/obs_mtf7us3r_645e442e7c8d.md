---
type: FileRead
title: Read TUI gateway tool methods: env reload handler and commands catalog
description: Partial read of methods_tools.py lines 265-289 of 2643
resource: agentmemory://observation/obs_mtf7us3r_645e442e7c8d
tags: ["TUI gateway RPC methods", "environment reload", "slash command registry", "command catalog metadata", "credential resolution", "fileread"]
timestamp: 2026-08-30T02:54:43.906951+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 3
confidence: 1
---
# Summary

This read inspected the TUI gateway's RPC method implementations, revealing an environment reload handler that delegates to hermes_cli.config.reload_env and a newly-started commands.catalog method that builds categorized slash-command metadata from hermes_cli.commands. It documents the design that env reload does not rebuild the running agent, matching the CLI's /reload behavior, with /new needed for fresh credential resolution.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py (2643 lines, 102851 bytes)
- An env reload RPC handler imports reload_env from hermes_cli.config, calls it, and returns _ok(rid, {"updated": int(count)})
- Reload errors are returned via _err(rid, 5015, str(e))
- Docstring notes the agent does not auto-rebuild (same as classic CLI /reload); users wanting fresh credential resolution should follow with /new
- New method @method("commands.catalog") starts at line 278, described as "Registry-backed slash metadata for the TUI — categorized, no aliases."
- commands.catalog imports COMMAND_REGISTRY, SUBCOMMANDS, _build_description, command_desktop_meta from hermes_cli.commands and initializes all_pairs: list[list[str]] = []
- Read was truncated; hint suggests continuing at offset=290

## Concepts
- TUI gateway RPC methods
- environment reload
- slash command registry
- command catalog metadata
- credential resolution

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `hermes_cli/config.py`
- `hermes_cli/commands.py`

_Importance: 3 · Confidence: 1_
