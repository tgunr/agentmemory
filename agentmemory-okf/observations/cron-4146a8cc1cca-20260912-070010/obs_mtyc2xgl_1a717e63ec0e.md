---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempted to list email envelopes after a specific date
resource: agentmemory://observation/obs_mtyc2xgl_1a717e63ec0e
tags: ["CLI syntax error", "email query parsing", "himalaya cli", "commandrun"]
timestamp: 2026-09-12T12:00:39.904575+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_070010
importance: 3
confidence: 1
---
# Summary

An attempt to list email envelopes using the Himalaya CLI failed because the query syntax was misinterpreted. The tool's parser likely treated the output format flag as part of the search query string.

## Facts
- Command used: himalaya envelope list --account default "after 2026-09-11" -o json
- Error: Query parser failed to handle the '-o json' flag within the query context
- The error indicates the parser expected 'and', 'or', or end of input after the date

## Concepts
- CLI syntax error
- email query parsing
- himalaya cli

_Importance: 3 · Confidence: 1_
