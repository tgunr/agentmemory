---
type: CommandRun
title: Failed himalaya envelope list command
description: Attempted to list envelopes with a date argument
resource: agentmemory://observation/obs_mxnn1p8p_5a8cbdd18f4f
tags: ["CLI argument error", "himalaya CLI", "commandrun"]
timestamp: 2026-12-14T19:00:59.785241+00:00
source: agentmemory
session_id: local-005d2ce693dbc9d7ff9770d337117f2f597cb752404cf4c58f8f1607438f11fa
importance: 3
confidence: 1
---
# Summary

The user attempted to list envelopes for a specific date using the himalaya CLI, but the command failed because 'date' is not a valid argument for the 'envelope list' subcommand. The tool output provides the correct usage hint: 'himalaya envelope list [OPTIONS]'.

## Facts
- Command executed: himalaya --account default envelope list --account default date 2026-12-14 2&>1 | head -60
- Error: unexpected argument 'date' found
- The 'himalaya' CLI does not support 'date' as a direct argument for 'envelope list'

## Concepts
- CLI argument error
- himalaya CLI

_Importance: 3 · Confidence: 1_
