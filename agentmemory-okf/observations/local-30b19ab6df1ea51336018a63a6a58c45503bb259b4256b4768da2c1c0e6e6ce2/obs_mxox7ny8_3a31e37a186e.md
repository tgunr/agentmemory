---
type: CommandRun
title: Himalaya envelope search failed
description: Attempted to search emails by date via CLI
resource: agentmemory://observation/obs_mxox7ny8_3a31e37a186e
tags: ["CLI query syntax", "himalaya envelope", "email search filtering", "commandrun"]
timestamp: 2026-12-15T16:33:20.384002+00:00
source: agentmemory
session_id: local-30b19ab6df1ea51336018a63a6a58c45503bb259b4256b4768da2c1c0e6e6ce2
importance: 3
confidence: 1
---
# Summary

The attempt to search for emails using a date filter in the Himalaya CLI failed because the query parser misidentified the syntax. The error suggests the query structure for 'date' requires specific operators like 'and' or 'or' between filter components.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default "date 2026-12-14" --page-size 50 --json
- Error: cannot parse search emails query due to syntax error
- Parser error: found '-' expected space between filters, 'and', 'or', or end of input

## Concepts
- CLI query syntax
- himalaya envelope
- email search filtering

_Importance: 3 · Confidence: 1_
