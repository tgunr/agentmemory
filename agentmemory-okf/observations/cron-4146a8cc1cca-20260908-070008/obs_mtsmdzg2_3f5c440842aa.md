---
type: CommandRun
title: Failed Himalaya envelope search
description: Attempting to list emails for a specific date in JSON format
resource: agentmemory://observation/obs_mtsmdzg2_3f5c440842aa
tags: ["CLI syntax error", "himalaya CLI", "email query parsing", "commandrun"]
timestamp: 2026-09-08T12:02:34.795023+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_070008
importance: 2
confidence: 1
---
# Summary

An attempt to fetch emails for a specific date using the himalaya CLI failed due to a syntax error in the command construction. The parser incorrectly included the output format flag within the email search query string.

## Facts
- Command executed: himalaya envelope list --account default --folder inbox 'date 2026-09-08' -o json
- Error: parser failed to interpret '-o json' as part of the command, treating it as part of the search query
- The search query engine expected 'and', 'or', or end of input instead of the flag

## Concepts
- CLI syntax error
- himalaya CLI
- email query parsing

_Importance: 2 · Confidence: 1_
