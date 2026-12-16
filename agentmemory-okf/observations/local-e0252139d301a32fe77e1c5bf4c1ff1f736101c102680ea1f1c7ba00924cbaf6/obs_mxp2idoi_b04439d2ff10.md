---
type: Error
title: Terminal Command Failure: Himalaya Envelope Search
description: Failed to execute Gmail email search via CLI
resource: agentmemory://observation/obs_mxp2idoi_b04439d2ff10
tags: ["CLI argument parsing", "Gmail search query syntax", "himalaya envelope", "error"]
timestamp: 2026-12-15T19:01:38.370009+00:00
source: agentmemory
session_id: local-e0252139d301a32fe77e1c5bf4c1ff1f736101c102680ea1f1c7ba00924cbaf6
importance: 4
confidence: 1
---
# Summary

The attempt to search Gmail using the Himalaya CLI failed because the search query string was parsed incorrectly, likely due to how the arguments were passed or quoted. The parser treated the subsequent flags as part of the search filter, causing a syntax error.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail "after 2026-12-14" --json --page-size 50
- Error: cannot parse search emails query `after 2026-12-14 --json --page-size 50`
- Parser expected space between filters, `and`, `or`, or end of input at the '-' character
- The search query string appears to have incorrectly swallowed the CLI flags as part of the query

## Concepts
- CLI argument parsing
- Gmail search query syntax
- himalaya envelope

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
