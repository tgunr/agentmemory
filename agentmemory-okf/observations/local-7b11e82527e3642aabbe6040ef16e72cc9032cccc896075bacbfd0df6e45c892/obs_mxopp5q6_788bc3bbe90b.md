---
type: Error
title: Himalaya CLI Search Syntax Error
description: Terminal command failed during envelope search
resource: agentmemory://observation/obs_mxopp5q6_788bc3bbe90b
tags: ["CLI syntax error", "himalaya cli", "email search query", "error"]
timestamp: 2026-12-15T13:02:59.646304+00:00
source: agentmemory
session_id: local-7b11e82527e3642aabbe6040ef16e72cc9032cccc896075bacbfd0df6e45c892
importance: 3
confidence: 1
---
# Summary

The attempt to search for emails using the Himalaya CLI failed because the search query syntax was incorrectly formatted. The parser failed to interpret the flag-style arguments passed directly as part of the search query string.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account default --date after 2026-12-13 --limit 50
- Error: cannot parse search emails query
- Parser expected keywords like 'not', 'date', 'after', 'from', 'to', 'subject', 'body', or 'flag' but encountered '-'
- Exit code: 1

## Concepts
- CLI syntax error
- himalaya cli
- email search query

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
