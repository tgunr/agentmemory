---
type: CommandRun
title: Himalaya envelope list command failed
description: Attempted to list envelopes via CLI with date and JSON formatting
resource: agentmemory://observation/obs_mtwra62q_54da6071787c
tags: ["CLI parsing error", "himalaya CLI", "envelope management", "commandrun"]
timestamp: 2026-09-11T09:30:39.549691+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_043017
importance: 3
confidence: 1
---
# Summary

The attempt to list envelopes for a specific date using the himalaya CLI failed due to a parsing error. It appears the command-line arguments for output formatting were incorrectly interpreted as part of the search query string.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-11 -o json
- The command failed because the parser encountered unexpected flags within the search query
- Error message indicates a syntax error in the email search query: found '-' but expected 'and', 'or', or end of input

## Concepts
- CLI parsing error
- himalaya CLI
- envelope management

_Importance: 3 · Confidence: 1_
