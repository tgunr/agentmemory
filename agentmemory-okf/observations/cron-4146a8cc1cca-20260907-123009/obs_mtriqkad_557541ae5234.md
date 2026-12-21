---
type: CommandRun
title: himalaya envelope list fails due to flag placement
description: CLI search query misinterprets --output flag as part of query
resource: agentmemory://observation/obs_mtriqkad_557541ae5234
tags: ["CLI argument flag ordering", "himalaya email client", "search query parsing", "commandrun"]
timestamp: 2026-09-07T17:32:37.034203+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_123009
importance: 4
confidence: 1
---
# Summary

A himalaya CLI command intended to list email envelopes for account default on 2026-09-07 with JSON output failed because the --output flag was placed after the date query argument. The search query parser consumed --output json as part of the query string, causing a parse error expecting `and`, `or`, or end of input after the date.

## Facts
- Command: himalaya envelope list --account default date 2026-09-07 --output json
- Error: cannot parse search emails query `date 2026-09-07 --output json`
- Parser error at position 17: found `--`, expected `and`, `or`, or end of input
- Exit code was 0 with error text in stdout output, not a process error
- The --output json flag must be placed before the search query arguments

## Concepts
- CLI argument flag ordering
- himalaya email client
- search query parsing

_Importance: 4 · Confidence: 1_
