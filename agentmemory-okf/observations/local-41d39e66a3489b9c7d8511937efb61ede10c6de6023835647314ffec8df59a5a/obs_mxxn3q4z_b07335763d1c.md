---
type: CommandRun
title: himalaya envelope search help displayed
description: Terminal command showing search options for email envelopes
resource: agentmemory://observation/obs_mxxn3q4z_b07335763d1c
tags: ["CLI email client", "himalaya", "envelope search query DSL", "commandrun"]
timestamp: 2026-12-21T19:00:16.019484+00:00
source: agentmemory
session_id: local-41d39e66a3489b9c7d8511937efb61ede10c6de6023835647314ffec8df59a5a
importance: 3
confidence: 1
---
# Summary

A terminal command displayed the help for `himalaya envelope search`, revealing the shared search query DSL for filtering and sorting email envelopes across backends. The output includes supported conditions, boolean operators, sorting syntax, and CLI options for pagination and rendering. This matters for understanding how to query emails programmatically in this system.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --help
- Exit code: 0, status: ok, duration: 259ms
- Supports query DSL conditions: date, after, from, to, subject, body, flag (seen|answered|flagged|draft)
- Boolean operators and/or/not with parentheses; sort with order by date|from|to|subject [asc|desc]
- Options: -m/--mailbox, -p/--page, -s/--page-size, -w/--max-width, -r/--recipient, --has-attachment, -c/--config

## Concepts
- CLI email client
- himalaya
- envelope search query DSL

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
