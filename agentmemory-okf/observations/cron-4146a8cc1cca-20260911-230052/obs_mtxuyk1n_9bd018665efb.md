---
type: CommandRun
title: Himalaya envelope list command failure
description: Attempting to list emails for a specific date
resource: agentmemory://observation/obs_mtxuyk1n_9bd018665efb
tags: ["CLI syntax error", "email search query", "himalaya CLI", "commandrun"]
timestamp: 2026-09-12T04:01:22.415318+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_230052
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes for a specific date using the Himalaya CLI. The command failed because the tool incorrectly interpreted the output flag '-o' as part of the search query string rather than a CLI argument.

## Facts
- Command: himalaya envelope list --account default date 2026-09-12 -o json
- Error: Syntax error in search query parsing
- The parser expects 'and', 'or', or end of input instead of the '-o' flag within the query string

## Concepts
- CLI syntax error
- email search query
- himalaya CLI

_Importance: 3 · Confidence: 1_
