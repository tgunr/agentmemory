---
type: CommandRun
title: Himalaya CLI query failure
description: Attempted to list emails for a specific date
resource: agentmemory://observation/obs_mtuuq8of_94eb74ecddaf
tags: ["CLI syntax error", "query parsing", "himalaya cli", "commandrun"]
timestamp: 2026-09-10T01:31:35.912064+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260909_203040
importance: 2
confidence: 1
---
# Summary

The user attempted to list emails from 2026-09-09 using the Himalaya CLI, but the command failed due to a syntax error in the query string. The parser expects explicit logical operators like 'and' or 'or' instead of space-separated parameters.

## Facts
- Command: himalaya envelope list --account default date 2026-09-09 -s 100
- Error: Parser error in the search query
- Missing logical operator (and/or) between date and size constraints

## Concepts
- CLI syntax error
- query parsing
- himalaya cli

_Importance: 2 · Confidence: 1_
