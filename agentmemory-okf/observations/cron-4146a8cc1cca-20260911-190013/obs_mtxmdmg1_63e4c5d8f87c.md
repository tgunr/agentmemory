---
type: CommandRun
title: Failed email search with himalaya CLI
description: Attempting to list envelopes from 2026-09-11
resource: agentmemory://observation/obs_mtxmdmg1_63e4c5d8f87c
tags: ["CLI syntax error", "himalaya CLI", "email query parsing", "commandrun"]
timestamp: 2026-09-12T00:01:08.829924+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_190013
importance: 3
confidence: 1
---
# Summary

An attempt to list email envelopes for a specific date using the himalaya CLI failed due to a syntax error in the query string. The CLI's parser is misinterpreting the search arguments, suggesting the query syntax requires explicit logical operators or different formatting.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-11 -s 50
- Error: parser failed at the '-s' flag within the search query
- The parser expected 'and', 'or', or end of input instead of the -s argument

## Concepts
- CLI syntax error
- himalaya CLI
- email query parsing

_Importance: 3 · Confidence: 1_
