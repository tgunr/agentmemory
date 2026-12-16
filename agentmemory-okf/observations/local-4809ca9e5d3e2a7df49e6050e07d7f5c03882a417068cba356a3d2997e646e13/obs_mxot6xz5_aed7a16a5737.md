---
type: Error
title: Himalaya envelope search command failed
description: Terminal command error due to malformed query syntax
resource: agentmemory://observation/obs_mxot6xz5_aed7a16a5737
tags: ["CLI query parsing", "himalaya envelope", "search syntax error", "error"]
timestamp: 2026-12-15T14:40:48.257623+00:00
source: agentmemory
session_id: local-4809ca9e5d3e2a7df49e6050e07d7f5c03882a417068cba356a3d2997e646e13
importance: 4
confidence: 1
---
# Summary

An attempt to search Gmail via the Himalaya CLI failed because the search query syntax was incorrectly parsed. The error indicates that the parser expected a logical operator or end of input instead of the dash found in the date or the subsequent flag.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account gmail "after 2026-12-14" --json
- Error message: cannot parse search emails query `after 2026-12-14 --json`
- Parser error: found '-' expected space between filters, `and`, `or`, or end of input
- The query parser is misinterpreting the date or trailing flags as part of the search string

## Concepts
- CLI query parsing
- himalaya envelope
- search syntax error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
