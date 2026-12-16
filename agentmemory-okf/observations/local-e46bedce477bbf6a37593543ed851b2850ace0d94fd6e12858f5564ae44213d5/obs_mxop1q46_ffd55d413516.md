---
type: CommandRun
title: Himalaya CLI command failure
description: Attempted to list Gmail envelopes with an invalid date argument
resource: agentmemory://observation/obs_mxop1q46_ffd55d413516
tags: ["CLI argument error", "himalaya CLI", "commandrun"]
timestamp: 2026-12-15T12:44:46.326439+00:00
source: agentmemory
session_id: local-e46bedce477bbf6a37593543ed851b2850ace0d94fd6e12858f5564ae44213d5
importance: 3
confidence: 1
---
# Summary

The user attempted to filter himalaya envelope lists by date using a 'date' argument, but the CLI syntax is incorrect. The tool output indicates that 'date' is not a recognized argument for the 'envelope list' command.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account gmail date 2026-12-15
- Error: unexpected argument 'date' found
- Exit code: 2

## Concepts
- CLI argument error
- himalaya CLI

_Importance: 3 · Confidence: 1_
