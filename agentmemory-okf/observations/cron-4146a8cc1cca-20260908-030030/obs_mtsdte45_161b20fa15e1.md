---
type: CommandRun
title: Himalaya envelope list failed
description: Attempting to list emails for a specific date
resource: agentmemory://observation/obs_mtsdte45_161b20fa15e1
tags: ["CLI syntax error", "himalaya CLI", "email search query", "commandrun"]
timestamp: 2026-09-08T08:02:37.092505+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_030030
importance: 2
confidence: 1
---
# Summary

The attempt to list emails for a specific date using the himalaya CLI failed due to a syntax error in the query string. The parser incorrectly interpreted the page flag as part of the search query rather than a CLI argument.

## Facts
- Command used: himalaya envelope list --account default -f inbox 'date 2026-09-08' -p 2
- Error: Syntax error in search query; found `-p` when `and`, `or`, or end of input was expected
- The search query parser does not support combining the date filter and page flag in the same expression

## Concepts
- CLI syntax error
- himalaya CLI
- email search query

_Importance: 2 · Confidence: 1_
