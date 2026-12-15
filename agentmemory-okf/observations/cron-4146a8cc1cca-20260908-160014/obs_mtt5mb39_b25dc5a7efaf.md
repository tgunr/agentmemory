---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempting to list emails for a specific date via CLI
resource: agentmemory://observation/obs_mtt5mb39_b25dc5a7efaf
tags: ["CLI syntax error", "search query parsing", "himalaya cli", "commandrun"]
timestamp: 2026-09-08T21:00:55.818325+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_160014
importance: 2
confidence: 1
---
# Summary

An attempt to list emails for a specific date using the Himalaya CLI failed because the shell arguments were incorrectly parsed as part of the search query. The CLI interpreted '-o json' as part of the email search string rather than a flag.

## Facts
- Command executed: himalaya envelope list --account default "date 2026-09-08" -o json
- The error indicates a syntax error in the search query parser
- Parser expected 'and', 'or', or end of input instead of '-o json'

## Concepts
- CLI syntax error
- search query parsing
- himalaya cli

_Importance: 2 · Confidence: 1_
