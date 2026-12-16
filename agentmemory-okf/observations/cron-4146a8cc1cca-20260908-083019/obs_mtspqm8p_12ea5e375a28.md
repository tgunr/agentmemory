---
type: CommandRun
title: Failed email search with himalaya
description: Attempting to list envelopes by date
resource: agentmemory://observation/obs_mtspqm8p_12ea5e375a28
tags: ["CLI syntax error", "himalaya CLI", "email search query", "commandrun"]
timestamp: 2026-09-08T13:36:23.049908+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_083019
importance: 3
confidence: 1
---
# Summary

The attempt to list email envelopes for a specific date failed because the 'himalaya' CLI misinterpreted the '--page-size' flag as part of the search query string. This indicates a syntax error in how arguments are being passed to the envelope list command.

## Facts
- Command executed: himalaya envelope list 'date 2026-09-08' --page-size 25
- Error: syntax error in the search query
- The parser expected 'and', 'or', or end of input instead of the flag '--page-size' within the query context

## Concepts
- CLI syntax error
- himalaya CLI
- email search query

_Importance: 3 · Confidence: 1_
