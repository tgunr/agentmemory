---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempted to list emails for a specific date using CLI
resource: agentmemory://observation/obs_mtsttyff_b68120fe29ad
tags: ["CLI syntax error", "himalaya CLI", "email search query", "commandrun"]
timestamp: 2026-09-08T15:30:57.286881+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_103032
importance: 3
confidence: 1
---
# Summary

An attempt to list email envelopes for 2026-09-08 using the himalaya CLI failed because the command syntax incorrectly included output formatting flags within the search query argument. This prevents retrieving email metadata for the current date.

## Facts
- Command: himalaya envelope list --account default date 2026-09-08 -o json
- Error: Syntax error in search query. The parser expected 'and', 'or', or end of input after the date.
- The '-o json' flag was incorrectly interpreted as part of the search query string.

## Concepts
- CLI syntax error
- himalaya CLI
- email search query

_Importance: 3 · Confidence: 1_
