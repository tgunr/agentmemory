---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempted to list emails for a specific date
resource: agentmemory://observation/obs_mtr2m7jk_e1a02506170b
tags: ["CLI syntax error", "email query parsing", "himalaya cli", "commandrun"]
timestamp: 2026-09-07T10:01:20.038565+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_050016
importance: 2
confidence: 1
---
# Summary

The user attempted to list email envelopes for a specific date using the Himalaya CLI. The command failed because the query syntax does not support the `limit` keyword directly within the date query string.

## Facts
- Command used: `himalaya envelope list --account default date 2026-09-07 limit 20 2>&1`
- Error: syntax error in query parser
- Parser expected `and`, `or`, or end of input instead of `limit`

## Concepts
- CLI syntax error
- email query parsing
- himalaya cli

_Importance: 2 · Confidence: 1_
