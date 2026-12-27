---
type: CommandRun
title: himalaya envelope list rejected invalid date argument
description: Terminal command failed with unexpected argument 'date'
resource: agentmemory://observation/obs_my2iv02p_b2980e8c94d8
tags: ["himalaya CLI", "command line argument error", "commandrun"]
timestamp: 2026-12-25T05:00:21.409729+00:00
source: agentmemory
session_id: local-a2ae5f751bc4ee88087710c1714159de20c97e9148cbce0e8b779582571829a4
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to list email envelopes via the himalaya CLI for 2026-12-24, but himalaya rejected the `date` positional argument as unexpected. The tool call itself succeeded (status ok, exit code 0), but the underlying command syntax is invalid for `envelope list` and must be corrected.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default date 2026-12-24 --page-size 40 2>&1 | tail -30
- himalaya returned: error: unexpected argument 'date' found
- himalaya envelope list does not accept a positional date argument
- Tool status ok, exit code 0, duration 435 ms, timeout 180 s

## Concepts
- himalaya CLI
- command line argument error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
