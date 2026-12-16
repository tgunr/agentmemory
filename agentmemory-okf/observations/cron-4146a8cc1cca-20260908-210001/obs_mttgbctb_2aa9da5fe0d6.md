---
type: CommandRun
title: himalaya email list command failure
description: Attempting to list envelopes via terminal
resource: agentmemory://observation/obs_mttgbctb_2aa9da5fe0d6
tags: ["CLI syntax error", "himalaya CLI", "email search query", "commandrun"]
timestamp: 2026-09-09T02:00:20.633237+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_210001
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes for a specific date using the himalaya CLI tool. The command failed because the search query syntax is incorrect, specifically regarding how the limit parameter is combined with the date filter.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-09 -s 50
- Error: Query syntax error in email search
- Parser expected 'and', 'or', or end of input after the date parameter

## Concepts
- CLI syntax error
- himalaya CLI
- email search query

_Importance: 2 · Confidence: 1_
