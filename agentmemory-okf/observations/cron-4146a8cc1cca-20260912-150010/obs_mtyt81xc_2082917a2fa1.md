---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempting to list email envelopes for a specific date
resource: agentmemory://observation/obs_mtyt81xc_2082917a2fa1
tags: ["CLI argument parsing", "himalaya CLI", "email envelope search", "commandrun"]
timestamp: 2026-09-12T20:00:32.444437+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_150010
importance: 3
confidence: 1
---
# Summary

An attempt to list email envelopes for 2026-09-12 using the himalaya CLI failed due to a syntax error in the query parsing. The tool is treating the output flag as part of the search string, indicating either incorrect argument ordering or a bug in how the query is constructed.

## Facts
- Command: himalaya envelope list --account default date 2026-09-12 -o json
- Error: parser failed at '-o' because it expected 'and', 'or', or end of input
- The CLI tool interprets 'date 2026-09-12' as part of the search query, and '-o json' is being incorrectly parsed as part of that query instead of a flag

## Concepts
- CLI argument parsing
- himalaya CLI
- email envelope search

_Importance: 3 · Confidence: 1_
