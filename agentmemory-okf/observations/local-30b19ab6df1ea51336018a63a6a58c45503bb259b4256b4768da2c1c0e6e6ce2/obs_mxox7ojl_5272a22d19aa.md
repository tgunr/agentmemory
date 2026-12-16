---
type: Error
title: Himalaya envelope search command failed
description: Failed attempt to search Gmail emails via terminal
resource: agentmemory://observation/obs_mxox7ojl_5272a22d19aa
tags: ["CLI syntax error", "himalaya envelope", "Gmail search query parsing", "error"]
timestamp: 2026-12-15T16:33:21.153111+00:00
source: agentmemory
session_id: local-30b19ab6df1ea51336018a63a6a58c45503bb259b4256b4768da2c1c0e6e6ce2
importance: 4
confidence: 1
---
# Summary

The attempt to search Gmail using the Himalaya CLI failed because the search query syntax for the date was incorrectly parsed. The parser misinterprets the hyphen in the date string, suggesting a syntax error in how filters are concatenated.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account gmail "date 2026-12-15" --page-size 50 --json
- Error: cannot parse search emails query `date 2026-12-15 --page-size 50 --json`
- Parser expected space between filters, `and`, `or`, or end of input at the '-' character in the date
- Exit code: 1

## Concepts
- CLI syntax error
- himalaya envelope
- Gmail search query parsing

_Importance: 4 · Confidence: 1_
