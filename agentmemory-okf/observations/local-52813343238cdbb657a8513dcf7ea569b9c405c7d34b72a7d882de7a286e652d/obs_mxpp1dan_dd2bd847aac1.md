---
type: Error
title: Himalaya envelope search command failed
description: Terminal command execution error during email search
resource: agentmemory://observation/obs_mxpp1dan_dd2bd847aac1
tags: ["CLI error parsing", "himalaya envelope", "query syntax", "error"]
timestamp: 2026-12-16T05:32:15.887843+00:00
source: agentmemory
session_id: local-52813343238cdbb657a8513dcf7ea569b9c405c7d34b72a7d882de7a286e652d
importance: 3
confidence: 1
---
# Summary

The attempt to search for emails using the Himalaya CLI failed because the query string "date 2026-12-15" was parsed incorrectly. The error suggests that the parser encountered a character it didn't expect or requires explicit logical operators between filters.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account default "date 2026-12-15" --page-size 50 --json
- Error: cannot parse search emails query
- Parser error: found '-' expected space between filters, 'and', 'or', or end of input
- The issue stems from the query syntax being incorrectly interpreted or missing necessary logical operators

## Concepts
- CLI error parsing
- himalaya envelope
- query syntax

_Importance: 3 · Confidence: 1_
