---
type: CommandRun
title: Failed email search with himalaya
description: Attempting to list envelopes by date
resource: agentmemory://observation/obs_mtspqxnx_6a30ca13382d
tags: ["CLI syntax error", "himalaya CLI", "email search query", "commandrun"]
timestamp: 2026-09-08T13:36:37.859371+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_083019
importance: 2
confidence: 1
---
# Summary

An attempt was made to list email envelopes for a specific date using the himalaya CLI. The command failed due to a syntax error in the search query, where the tool expected boolean operators instead of the -s flag within the query string.

## Facts
- Command executed: himalaya envelope list 'date 2026-09-08' -s 25
- The query parser failed because it found -s instead of expected 'and', 'or', or end of input
- The error suggests the search query syntax is incorrectly structured when combined with flags

## Concepts
- CLI syntax error
- himalaya CLI
- email search query

_Importance: 2 · Confidence: 1_
