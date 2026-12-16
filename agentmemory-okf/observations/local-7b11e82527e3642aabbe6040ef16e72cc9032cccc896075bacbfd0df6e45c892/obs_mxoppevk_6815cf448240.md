---
type: Error
title: Himalaya envelope search command failed
description: Attempted to search emails using a date filter
resource: agentmemory://observation/obs_mxoppevk_6815cf448240
tags: ["CLI syntax error", "email search query", "himalaya CLI", "error"]
timestamp: 2026-12-15T13:03:11.504816+00:00
source: agentmemory
session_id: local-7b11e82527e3642aabbe6040ef16e72cc9032cccc896075bacbfd0df6e45c892
importance: 3
confidence: 1
---
# Summary

The terminal command to search for emails using the Himalaya CLI failed due to a syntax error in the search query parser. The tool interpreted the flag '--page-size' as part of the search query string rather than a command-line argument.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default "after 2026-12-13" --page-size 50
- Error: cannot parse search emails query `after 2026-12-13 --page-size 50`
- The parser expected space, 'and', 'or', or end of input instead of '-'

## Concepts
- CLI syntax error
- email search query
- himalaya CLI

_Importance: 3 · Confidence: 1_
