---
type: CommandRun
title: Failed himalaya envelope list command
description: Attempted to list envelopes with an invalid 'date' argument
resource: agentmemory://observation/obs_mummmo3o_4ce33b41cbcf
tags: ["CLI argument error", "himalaya CLI", "commandrun"]
timestamp: 2026-09-29T12:02:25.278228+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 2
confidence: 1
---
# Summary

The user attempted to filter envelope listings by a specific date using the himalaya CLI. The command failed because the 'date' argument is not recognized by the command syntax, requiring a correction of the CLI arguments.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-29 2>&1 | tail -n 40
- Error: unexpected argument 'date' found
- The 'himalaya' CLI tool does not accept 'date' as a direct positional argument for the 'envelope list' command

## Concepts
- CLI argument error
- himalaya CLI

_Importance: 2 · Confidence: 1_
