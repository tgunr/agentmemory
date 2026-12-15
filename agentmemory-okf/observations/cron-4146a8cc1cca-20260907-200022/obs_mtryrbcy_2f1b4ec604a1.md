---
type: CommandRun
title: Failed himalaya envelope list query
description: Attempted to list emails by date using himalaya CLI
resource: agentmemory://observation/obs_mtryrbcy_2f1b4ec604a1
tags: ["CLI query syntax", "ISO 8601 timestamp parsing", "himalaya CLI", "commandrun"]
timestamp: 2026-09-08T01:01:05.969110+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_200022
importance: 3
confidence: 1
---
# Summary

The attempt to filter emails by a specific ISO timestamp using the himalaya CLI failed because the query parser expected a backslash escape or a different syntax. This indicates a syntax error in how the date filter is constructed for the himalaya search query.

## Facts
- Command: himalaya envelope list --account default date "2026-09-07T19:00:57+00:00"
- Error: cannot parse search emails query
- Error Detail: found end of input expected backslash at the end of the date string

## Concepts
- CLI query syntax
- ISO 8601 timestamp parsing
- himalaya CLI

_Importance: 3 · Confidence: 1_
