---
type: CommandRun
title: himalaya envelope search --help output
description: Terminal help for himalaya email CLI search command
resource: agentmemory://observation/obs_my38le8s_895a1d5a0d8d
tags: ["himalaya CLI", "email search DSL", "commandrun"]
timestamp: 2026-12-25T17:00:43.228279+00:00
source: agentmemory
session_id: local-31413c47c5de16941cd2e7f23da773b03cbfd1cefbe3ef0ddb9eaf045d71b79b
importance: 2
confidence: 1
---
# Summary

The user ran himalaya envelope search --help to inspect the CLI's search capabilities. The output documents the query DSL syntax, filtering conditions, sorting options, and pagination flags for searching email envelopes regardless of backend.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope search --help 2>&1 | sed -n '1,40p' (exit code 0, duration 526 ms)
- The himalaya envelope search command uses a shared query DSL supporting conditions: date, after, from, to, subject, body, flag (seen|answered|flagged|draft)
- Query DSL supports logical operators and, or, not, parenthetical grouping, and sorting via order by date|from|to|subject [asc|desc]
- Options include -m/--mailbox, -p/--page (default 1), -s/--page-size (default 25), -w/--max-width, -r/--recipient

## Concepts
- himalaya CLI
- email search DSL

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
