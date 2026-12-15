---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempting to list emails via CLI with date filter
resource: agentmemory://observation/obs_mtupc3d5_c6f96a8c27d7
tags: ["CLI syntax error", "himalaya cli", "email search query", "commandrun"]
timestamp: 2026-09-09T23:00:37.762015+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_180016
importance: 3
confidence: 1
---
# Summary

The attempt to list envelopes for a specific date using the Himalaya CLI failed because the command-line arguments were incorrectly interpreted as part of the search query. This indicates a syntax error in how parameters are passed to the 'himalaya' tool.

## Facts
- Command used: himalaya envelope list --account default date 2026-09-09 -o json
- Error: syntax error in search query parsing
- Parser expected 'and', 'or', or end of input instead of the -o flag inside the query string

## Concepts
- CLI syntax error
- himalaya cli
- email search query

_Importance: 3 · Confidence: 1_
