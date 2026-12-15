---
type: CommandRun
title: Failed Himalaya email search
description: Attempted to list envelopes for a specific date using CLI
resource: agentmemory://observation/obs_mtolobmp_3dd3c3bb6ae6
tags: ["CLI syntax error", "himalaya CLI", "email envelope querying", "commandrun"]
timestamp: 2026-09-05T16:31:32.826798+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_113036
importance: 2
confidence: 1
---
# Summary

The attempt to retrieve email envelopes for 2026-09-06 via the himalaya CLI failed due to a syntax error in the command construction. The tool misinterpreted the command-line flags as part of the search query string.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-06 --format json
- The CLI parser failed because it expected logical operators (and, or) instead of flag-style arguments within the search query
- Error message: found - expected `and`, `or`, or end of input

## Concepts
- CLI syntax error
- himalaya CLI
- email envelope querying

_Importance: 2 · Confidence: 1_
