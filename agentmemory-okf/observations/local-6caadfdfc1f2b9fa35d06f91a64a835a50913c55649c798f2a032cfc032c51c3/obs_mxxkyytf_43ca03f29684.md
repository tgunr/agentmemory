---
type: CommandRun
title: himalaya envelope search help inspected
description: Terminal command to view CLI help for email envelope searching
resource: agentmemory://observation/obs_mxxkyytf_43ca03f29684
tags: ["himalaya CLI", "email envelope search", "query DSL", "commandrun"]
timestamp: 2026-12-21T18:00:34.755294+00:00
source: agentmemory
session_id: local-6caadfdfc1f2b9fa35d06f91a64a835a50913c55649c798f2a032cfc032c51c3
importance: 3
confidence: 1
---
# Summary

The agent retrieved help text for the himalaya CLI envelope search subcommand to learn its query syntax and options. The output describes a shared search query DSL for filtering email envelopes by headers and body, with pagination and rendering controls. This matters for understanding how to construct email search queries in the codebase.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope search --help 2&>1 | head -40 via terminal tool
- Exit code: 0, status: ok, no error
- Query DSL supports conditions: date, after, from, to, subject, body, flag (seen|answered|flagged|draft)
- Logical operators: and, or, not; grouping with parentheses; sort with order by date|from|to|subject [asc|desc]
- Options: -m/--mailbox, -p/--page (default 1), -s/--page-size (fallback 25), -w/--max-width, -r/--recipient

## Concepts
- himalaya CLI
- email envelope search
- query DSL

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
