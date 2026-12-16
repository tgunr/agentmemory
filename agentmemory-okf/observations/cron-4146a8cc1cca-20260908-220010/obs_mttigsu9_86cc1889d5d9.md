---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempting to list emails for a specific date
resource: agentmemory://observation/obs_mttigsu9_86cc1889d5d9
tags: ["CLI syntax error", "himalaya email client", "query parsing", "commandrun"]
timestamp: 2026-09-09T03:00:33.914579+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_220010
importance: 2
confidence: 1
---
# Summary

The user attempted to list envelopes for a specific date using the himalaya CLI, but the command failed due to a syntax error in the query parser. The parser did not recognize the '-s 50' flag as valid within the search query context.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-09 -s 50 2&>1
- Error: Syntax error in search query
- Expected 'and', 'or', or end of input instead of '-s 50'

## Concepts
- CLI syntax error
- himalaya email client
- query parsing

_Importance: 2 · Confidence: 1_
