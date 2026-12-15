---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempted to list envelopes sorted by date using CLI
resource: agentmemory://observation/obs_mtw3q17x_28e72ad315c6
tags: ["CLI argument parsing", "himalaya CLI", "envelope management", "commandrun"]
timestamp: 2026-09-10T22:31:08.965783+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_173038
importance: 3
confidence: 1
---
# Summary

An attempt to list envelopes sorted by date failed because the CLI interpreted 'date' as the page size value. This indicates a syntax error in the command arguments or a change in the CLI's argument parsing logic.

## Facts
- Command used: himalaya envelope list --account default -s date -o json -p 1
- Error: invalid value 'date' for '--page-size <NUMBER>'
- The CLI misparsed the '-s date' flag as the argument for '--page-size' (likely due to argument ordering or flag mismatch)

## Concepts
- CLI argument parsing
- himalaya CLI
- envelope management

_Importance: 3 · Confidence: 1_
