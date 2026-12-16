---
type: CommandRun
title: Failed Himalaya email search
description: Attempting to list envelopes via CLI
resource: agentmemory://observation/obs_mtvip7a5_34b8b31ed416
tags: ["CLI syntax error", "himalaya CLI", "search query parsing", "commandrun"]
timestamp: 2026-09-10T12:42:38.231015+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_073356
importance: 2
confidence: 1
---
# Summary

The user attempted to list envelopes for a specific date using the himalaya CLI, but the search query syntax was invalid. The parser failed because it expected logical operators instead of the provided arguments.

## Facts
- Command: himalaya envelope list --account default date 2026-09-10 -s 20
- Error: Syntax error in search query
- Expected 'and', 'or', or end of input at position 17

## Concepts
- CLI syntax error
- himalaya CLI
- search query parsing

_Importance: 2 · Confidence: 1_
