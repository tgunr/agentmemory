---
type: Error
title: Himalaya envelope search command failed
description: Failed to parse Gmail search query via CLI
resource: agentmemory://observation/obs_mxp1fmxh_17478e2656bc
tags: ["CLI syntax error", "Gmail search query", "himalaya envelope", "error"]
timestamp: 2026-12-15T18:31:30.773812+00:00
source: agentmemory
session_id: local-eb68aa9046af4c36029cbe4f36b403a28f10de83580417e40b554850a8171b1b
importance: 4
confidence: 1
---
# Summary

An attempt to search Gmail emails using the Himalaya CLI failed due to a syntax error in the query string. The parser incorrectly interpreted the date format or the transition to the next flag, suggesting a need for corrected query delimiters or logical operators.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail "after 2026-12-14" --page-size 50 --json
- Error: Parser expected space, `and`, `or`, or end of input instead of '-'
- The search query syntax `after 2026-12-14` is causing a parsing error within the Himalaya tool

## Concepts
- CLI syntax error
- Gmail search query
- himalaya envelope

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
