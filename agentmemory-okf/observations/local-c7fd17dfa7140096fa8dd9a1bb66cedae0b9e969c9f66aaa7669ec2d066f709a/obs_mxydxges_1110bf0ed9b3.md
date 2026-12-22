---
type: CommandRun
title: himalaya email search query syntax error
description: Terminal command using himalaya to search Gmail after 2026-12-14
resource: agentmemory://observation/obs_mxydxges_1110bf0ed9b3
tags: ["himalaya", "email search CLI", "query syntax parsing", "Gmail", "commandrun"]
timestamp: 2026-12-22T07:31:13.108238+00:00
source: agentmemory
session_id: local-c7fd17dfa7140096fa8dd9a1bb66cedae0b9e969c9f66aaa7669ec2d066f709a
importance: 3
confidence: 1
---
# Summary

The terminal executed a himalaya command to search Gmail All Mail for emails after 2026-12-14. The query failed because himalaya's query parser does not accept `-w 200` directly after the date filter without a separating space or logical operator like `and`/`or`. The error message suggests proper filter separation is required.

## Facts
- Tool: terminal, command ran via himalaya envelope search --account gmail -m "[Gmail]/All Mail"
- Query attempted: after 2026-12-14 -w 200
- Error: cannot parse search email query, found '-' expected space between filters, `and`, `or`, or end of input
- Exit code: 0, duration: 2325ms, is_error: false
- Command included fallback with 2>/dev/null and head -70 but first variant failed before fallback executed

## Concepts
- himalaya
- email search CLI
- query syntax parsing
- Gmail

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
