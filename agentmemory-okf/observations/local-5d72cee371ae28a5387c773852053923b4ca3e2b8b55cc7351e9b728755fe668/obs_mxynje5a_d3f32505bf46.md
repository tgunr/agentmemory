---
type: CommandRun
title: Himalaya envelope list command failed with invalid 'date' argument
description: Terminal command returned exit code 2 for himalaya CLI
resource: agentmemory://observation/obs_mxynje5a_d3f32505bf46
tags: ["CLI command error", "himalaya email client", "argument parsing", "commandrun"]
timestamp: 2026-12-22T12:00:13.150460+00:00
source: agentmemory
session_id: local-5d72cee371ae28a5387c773852053923b4ca3e2b8b55cc7351e9b728755fe668
importance: 3
confidence: 1
---
# Summary

The terminal command attempted to list himalaya email envelopes for specific dates using a positional 'date' argument, but the himalaya envelope list subcommand does not accept that argument. Both invocations failed with exit code 2 and identical usage errors, indicating incorrect CLI syntax for date-based filtering.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account default date 2026-12-21 and date 2026-12-22
- Error message: unexpected argument 'date' found
- Exit code: 2, duration: 227 ms, is_error: true
- Both date invocations (2026-12-21 and 2026-12-22) failed identically

## Concepts
- CLI command error
- himalaya email client
- argument parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
