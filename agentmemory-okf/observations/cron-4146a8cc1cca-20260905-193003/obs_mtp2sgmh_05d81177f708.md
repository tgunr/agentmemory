---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempted to list emails for a specific date using CLI
resource: agentmemory://observation/obs_mtp2sgmh_05d81177f708
tags: ["CLI syntax error", "email query parsing", "himalaya CLI", "commandrun"]
timestamp: 2026-09-06T00:30:39.398016+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_193003
importance: 2
confidence: 1
---
# Summary

An attempt to list email envelopes for 2026-09-06 using the himalaya CLI failed due to a syntax error in the search query. The command line arguments for the query portion are not being parsed correctly by the tool.

## Facts
- Command executed: himalaya envelope list --account default date 2026-09-06 --all
- Error: CLI parser failed to process the query string
- Parser error indicates '--all' was found where 'and', 'or', or end of input was expected

## Concepts
- CLI syntax error
- email query parsing
- himalaya CLI

_Importance: 2 · Confidence: 1_
