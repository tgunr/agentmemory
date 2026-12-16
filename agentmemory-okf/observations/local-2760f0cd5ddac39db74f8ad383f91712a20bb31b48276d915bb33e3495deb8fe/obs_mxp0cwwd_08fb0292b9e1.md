---
type: Error
title: Himalaya envelope search command failed
description: CLI error during email search query execution
resource: agentmemory://observation/obs_mxp0cwwd_08fb0292b9e1
tags: ["CLI query parsing", "himalaya CLI", "email search syntax", "error"]
timestamp: 2026-12-15T18:01:24.109042+00:00
source: agentmemory
session_id: local-2760f0cd5ddac39db74f8ad383f91712a20bb31b48276d915bb33e3495deb8fe
importance: 4
confidence: 1
---
# Summary

The attempt to search for emails using a date filter via the Himalaya CLI failed due to a syntax error in the query parsing. The parser rejected the query format, suggesting that the date string or its surrounding syntax is invalid for the envelope search command.

## Facts
- Command run: /opt/homebrew/bin/himalaya envelope search --account default "date 2026-12-15" --page-size 50
- Error: cannot parse search emails query `date 2026-12-15 --page-size 50`
- Parsing error indicates expected space between filters, `and`, `or`, or end of input near the date string
- The CLI tool is 'himalaya'

## Concepts
- CLI query parsing
- himalaya CLI
- email search syntax

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
