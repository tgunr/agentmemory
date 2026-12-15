---
type: CommandRun
title: himalaya envelope list command failed
description: Attempting to list emails after a specific timestamp
resource: agentmemory://observation/obs_mtrdch5n_44a103bba5ca
tags: ["CLI error parsing", "email search query syntax", "himalaya cli", "commandrun"]
timestamp: 2026-09-07T15:01:41.713020+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_100051
importance: 3
confidence: 1
---
# Summary

The user attempted to list emails using the himalaya CLI with a time-based filter. The command failed because the query syntax for the timestamp is incorrect or incomplete according to the parser.

## Facts
- Command executed: himalaya envelope list --account default after 2026-09-07T13:01:30 2&>1
- Error: cannot parse search emails query
- Parsing error indicates end of input was reached where a backslash was expected

## Concepts
- CLI error parsing
- email search query syntax
- himalaya cli

_Importance: 3 · Confidence: 1_
