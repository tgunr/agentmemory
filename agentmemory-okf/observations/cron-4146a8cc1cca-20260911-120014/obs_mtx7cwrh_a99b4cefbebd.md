---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempting to list email envelopes for a specific date
resource: agentmemory://observation/obs_mtx7cwrh_a99b4cefbebd
tags: ["CLI syntax error", "himalaya cli", "email envelope query", "commandrun"]
timestamp: 2026-09-11T17:00:41.296826+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_120014
importance: 3
confidence: 1
---
# Summary

An attempt to list email envelopes for 2026-09-11 using the himalaya CLI failed because the command syntax for filtering by date is incorrect. The tool expected logical operators instead of the provided flags within the query string.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-11 -o json
- Error: The parser failed to recognize the query syntax
- Parsing error: expected 'and', 'or', or end of input after '2026-09-11'

## Concepts
- CLI syntax error
- himalaya cli
- email envelope query

_Importance: 3 · Confidence: 1_
