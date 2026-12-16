---
type: CommandRun
title: Failed email search query via himalaya
description: Attempting to list envelope emails for a specific date
resource: agentmemory://observation/obs_mtsdsdnw_71a810683902
tags: ["CLI syntax error", "himalaya email client", "query parsing", "commandrun"]
timestamp: 2026-09-08T08:01:49.861541+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_030030
importance: 2
confidence: 1
---
# Summary

The attempt to list emails from a specific date using the himalaya CLI failed due to a syntax error in the query string. The parser incorrectly included the output format flag as part of the search query, indicating a quoting or argument parsing issue.

## Facts
- Command used: himalaya envelope list --account default -f inbox 'date 2026-09-08' -o json
- Error: syntax error in the search query parsing
- The parser failed because it encountered '-o' where it expected 'and', 'or', or end of input

## Concepts
- CLI syntax error
- himalaya email client
- query parsing

_Importance: 2 · Confidence: 1_
