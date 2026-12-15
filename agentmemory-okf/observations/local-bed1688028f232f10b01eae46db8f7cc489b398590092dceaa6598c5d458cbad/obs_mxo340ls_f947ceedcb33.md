---
type: CommandRun
title: Failed Himalaya command execution
description: Attempted to list gmail envelopes for a specific date
resource: agentmemory://observation/obs_mxo340ls_f947ceedcb33
tags: ["CLI argument parsing", "himalaya CLI", "email envelope management", "commandrun"]
timestamp: 2026-12-15T02:30:41.680018+00:00
source: agentmemory
session_id: local-bed1688028f232f10b01eae46db8f7cc489b398590092dceaa6598c5d458cbad
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes from a specific date using the himalaya CLI. The command failed because the date argument was passed in an unrecognized format or position, triggering a usage error.

## Facts
- Command executed: himalaya envelope list --account gmail --page-size 30 "date 2026-12-14"
- Error: unexpected argument 'date 2026-12-14' found
- The command syntax for filtering by date in 'himalaya' is incorrect

## Concepts
- CLI argument parsing
- himalaya CLI
- email envelope management

_Importance: 3 · Confidence: 1_
