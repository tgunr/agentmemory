---
type: CommandRun
title: Failed himalaya envelope list command
description: Attempted to list envelopes filtered by date
resource: agentmemory://observation/obs_mtwipwij_7b1b4be2ae76
tags: ["CLI argument parsing error", "himalaya CLI", "commandrun"]
timestamp: 2026-09-11T05:30:57.113106+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_003041
importance: 3
confidence: 1
---
# Summary

The attempt to list envelopes using the himalaya CLI failed because the argument parsing incorrectly assigned 'date' to a numeric page-size parameter. This prevents retrieving the envelope list for debugging or task progress.

## Facts
- Command executed: himalaya envelope list --account default -s date -r 2>&1 | head -60
- Error: invalid value 'date' for '--page-size <NUMBER>': invalid digit found in string
- The tool interpreted the '-s date' argument as a value for a preceding flag, likely '-r' or a misparsed positional argument

## Concepts
- CLI argument parsing error
- himalaya CLI

_Importance: 3 · Confidence: 1_
