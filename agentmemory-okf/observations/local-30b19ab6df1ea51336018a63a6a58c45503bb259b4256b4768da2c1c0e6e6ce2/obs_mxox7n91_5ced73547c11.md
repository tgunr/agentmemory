---
type: CommandRun
title: Himalaya envelope search failed
description: Terminal command error during email search
resource: agentmemory://observation/obs_mxox7n91_5ced73547c11
tags: ["CLI syntax error", "query parsing", "Himalaya CLI", "commandrun"]
timestamp: 2026-12-15T16:33:19.477791+00:00
source: agentmemory
session_id: local-30b19ab6df1ea51336018a63a6a58c45503bb259b4256b4768da2c1c0e6e6ce2
importance: 3
confidence: 1
---
# Summary

The attempt to search for emails from a specific date using the Himalaya CLI failed because the query parser misinterpreted the search syntax. The error indicates that the query string format is invalid for the expected search grammar.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account default "date 2026-12-15" --page-size 50 --json
- Error: cannot parse search emails query due to unexpected '-' character
- Parser expected a space, 'and', 'or', or end of input after the date filter

## Concepts
- CLI syntax error
- query parsing
- Himalaya CLI

_Importance: 3 · Confidence: 1_
