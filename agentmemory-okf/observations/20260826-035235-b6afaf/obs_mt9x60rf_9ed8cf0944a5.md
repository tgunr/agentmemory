---
type: FileRead
title: Read Hermes default profile config.yaml (first 10 lines)
description: /Users/davec/.hermes/profiles/default/config.yaml
resource: agentmemory://observation/obs_mt9x60rf_9ed8cf0944a5
tags: ["Hermes config", "quick_commands", "command_allowlist", "fileread"]
timestamp: 2026-08-26T09:56:41.688956+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 2
confidence: 1
---
# Summary

Read the beginning of the Hermes default profile config.yaml, revealing command_allowlist and the start of quick_commands definitions (route, classify). Only the first 10 lines were shown; the full file is 185 lines.

## Facts
- File has 185 total lines and 6330 bytes; read was truncated to first 10 lines
- Config defines a command_allowlist entry for shell commands via -c/-lc flag
- Config defines quick_commands: route (executes router.py with $1) and classify

## Concepts
- Hermes config
- quick_commands
- command_allowlist

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 2 · Confidence: 1_
