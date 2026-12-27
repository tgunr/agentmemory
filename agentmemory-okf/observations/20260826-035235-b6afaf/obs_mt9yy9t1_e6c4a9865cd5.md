---
type: CommandRun
title: Grep for quick_commands and command path stripping patterns
description: Searching hermes_cli config and command handling code
resource: agentmemory://observation/obs_mt9yy9t1_e6c4a9865cd5
tags: ["command parsing", "quick commands configuration", "path stripping", "CLI command handling", "commandrun"]
timestamp: 2026-08-26T10:46:39.394513+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

A terminal grep command searched the Hermes CLI codebase for quick_commands configuration and command path stripping logic. It found that config.py defines the quick_commands key at line 5172, and commands.py repeatedly strips leading slashes from command names using cmd[1:] across four lines (2228, 2238, 2251, 2321), with line 2321 explicitly documenting this behavior. This reveals how quick commands are configured and how command names are parsed by removing the leading slash prefix.

## Facts
- config.py line 5172 defines the "quick_commands" configuration key
- commands.py lines 2228, 2238, 2251, and 2321 extract command names via cmd[1:] to strip leading slashes
- commands.py line 2321 includes comment "# strip leading /" documenting the slash-stripping behavior
- init_command.py line 95 uses rstrip('/') but is unrelated to quick command handling

## Concepts
- command parsing
- quick commands configuration
- path stripping
- CLI command handling

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/commands.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/init_command.py`

_Importance: 4 · Confidence: 1_
