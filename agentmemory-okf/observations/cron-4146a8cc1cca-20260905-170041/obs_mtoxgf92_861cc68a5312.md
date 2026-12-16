---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempting to list emails after a specific timestamp
resource: agentmemory://observation/obs_mtoxgf92_861cc68a5312
tags: ["CLI query parsing", "himalaya CLI", "email envelope search", "commandrun"]
timestamp: 2026-09-05T22:01:19.620813+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_170041
importance: 3
confidence: 1
---
# Summary

The attempt to list email envelopes using a timestamp filter failed because the Himalaya CLI parser could not process the 'after' query syntax. The error suggests a syntax issue in how the search query is structured or escaped.

## Facts
- Command: himalaya envelope list --account default after 2026-09-05T21:31:27Z
- Error: cannot parse search emails query
- Parser error: found end of input expected backslash

## Concepts
- CLI query parsing
- himalaya CLI
- email envelope search

_Importance: 3 · Confidence: 1_
