---
type: CommandRun
title: himalaya envelope search help inspected
description: Terminal command to view CLI search syntax for email envelopes
resource: agentmemory://observation/obs_my2eklpu_d04d8d811c4f
tags: ["himalaya CLI", "email envelope search", "query DSL", "commandrun"]
timestamp: 2026-12-25T03:00:17.778016+00:00
source: agentmemory
session_id: local-0113c5ea1fdfa3c6e4801e0bd21b9c9a75549fb8c154830127ea667b525a0429
importance: 3
confidence: 1
---
# Summary

The agent requested the help text for `himalaya envelope search` to understand the CLI's envelope search query DSL. The output documents filter conditions, boolean logic, sorting, and pagination options for searching email envelopes across backends. This information is relevant for building or integrating email search functionality.

## Facts
- Executed `/opt/homebrew/bin/himalaya envelope search --help 2>&1 | head -40` with exit code 0 in 261ms
- Supports filter conditions: date, after, from, to, subject, body, flag (seen|answered|flagged|draft)
- Logical operators and, or, not and parentheses are supported for grouping conditions
- Sorting via order by <date|from|to|subject> [asc|desc]
- Options include -m/--mailbox, -p/--page, -s/--page-size, -w/--max-width, -r/--recipient
- Default page size falls back to 25 when config is unset

## Concepts
- himalaya CLI
- email envelope search
- query DSL

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
