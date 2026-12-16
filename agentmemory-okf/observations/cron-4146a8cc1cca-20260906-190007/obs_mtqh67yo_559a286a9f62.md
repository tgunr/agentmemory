---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempting to list emails for a specific date
resource: agentmemory://observation/obs_mtqh67yo_559a286a9f62
tags: ["CLI syntax error", "email search query", "himalaya CLI", "commandrun"]
timestamp: 2026-09-07T00:01:02.143584+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_190007
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes for a specific date using the himalaya CLI. The command failed because the arguments were incorrectly interpreted as part of the search query string.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-06 --output json
- The command failed due to a syntax error in the search query
- The parser expected 'and', 'or', or end of input instead of '--output'

## Concepts
- CLI syntax error
- email search query
- himalaya CLI

_Importance: 2 · Confidence: 1_
