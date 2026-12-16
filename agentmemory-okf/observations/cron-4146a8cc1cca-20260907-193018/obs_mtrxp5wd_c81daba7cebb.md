---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempting to list emails for a specific date
resource: agentmemory://observation/obs_mtrxp5wd_c81daba7cebb
tags: ["CLI syntax error", "query parsing", "himalaya cli", "commandrun"]
timestamp: 2026-09-08T00:31:25.956863+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_193018
importance: 2
confidence: 1
---
# Summary

The attempt to list emails for the date 2026-09-08 using the Himalaya CLI failed due to a syntax error in the query parser. The tool misinterpreted the --output flag as part of the search query string.

## Facts
- Command executed: himalaya envelope list --account default "date 2026-09-08" --output json
- Error: cannot parse search emails query
- The parser failed because it found '--output' where it expected 'and', 'or', or end of input

## Concepts
- CLI syntax error
- query parsing
- himalaya cli

_Importance: 2 · Confidence: 1_
