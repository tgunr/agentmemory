---
type: CommandRun
title: Failed email search with himalaya CLI
description: Attempting to list envelopes for a specific date
resource: agentmemory://observation/obs_mtyr2tbv_55a3cfa0ddbc
tags: ["CLI syntax error", "himalaya CLI", "query parsing", "commandrun"]
timestamp: 2026-09-12T19:00:28.755592+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_140005
importance: 2
confidence: 1
---
# Summary

An attempt to list recent envelopes for a specific date using the himalaya CLI failed due to a syntax error in the search query. The parser misidentified the '-s' flag as part of the query string rather than a command-line argument.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-12 -s 50
- The parser failed because it expected 'and', 'or', or end of input instead of the '-s' flag
- The error indicates a syntax issue in how the query string is constructed for the himalaya tool

## Concepts
- CLI syntax error
- himalaya CLI
- query parsing

_Importance: 2 · Confidence: 1_
