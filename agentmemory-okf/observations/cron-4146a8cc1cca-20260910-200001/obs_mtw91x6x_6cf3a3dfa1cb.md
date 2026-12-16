---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempted to list emails for a specific date in JSON format
resource: agentmemory://observation/obs_mtw91x6x_6cf3a3dfa1cb
tags: ["CLI syntax error", "search query parsing", "himalaya CLI", "commandrun"]
timestamp: 2026-09-11T01:00:21.700327+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_200001
importance: 3
confidence: 1
---
# Summary

The user attempted to query emails for a specific date using the Himalaya CLI. The command failed because the search query parser incorrectly interpreted the '-o json' flag as part of the search string.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-11 -o json
- Error: Syntax error in search query. The parser expected 'and', 'or', or end of input instead of '-o json'.
- The tool failed to distinguish between search query arguments and CLI flags.

## Concepts
- CLI syntax error
- search query parsing
- himalaya CLI

_Importance: 3 · Confidence: 1_
