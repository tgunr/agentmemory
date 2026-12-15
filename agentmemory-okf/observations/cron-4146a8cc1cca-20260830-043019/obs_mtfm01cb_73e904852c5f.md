---
type: CommandRun
title: Himalaya CLI search query failure
description: Attempted to list email envelopes via terminal
resource: agentmemory://observation/obs_mtfm01cb_73e904852c5f
tags: ["CLI syntax error", "himalaya cli", "query parsing", "commandrun"]
timestamp: 2026-08-30T09:30:43.783390+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260830_043019
importance: 3
confidence: 1
---
# Summary

The attempt to list email envelopes for a specific date failed due to a malformed search query syntax in the Himalaya CLI. The command failed to correctly parse the combination of the date filter and the search limit/size flag.

## Facts
- Command used: himalaya envelope list --account default date 2026-08-30 -s 40
- Error: syntax error in search query parser
- The parser expected 'and', 'or', or end of input instead of the '-s' flag within the query string

## Concepts
- CLI syntax error
- himalaya cli
- query parsing

_Importance: 3 · Confidence: 1_
