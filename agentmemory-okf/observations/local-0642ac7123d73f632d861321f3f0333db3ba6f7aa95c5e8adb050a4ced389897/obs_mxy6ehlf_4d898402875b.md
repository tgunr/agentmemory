---
type: CommandRun
title: himalaya envelope search help output
description: Ran terminal command to view himalaya email CLI search syntax
resource: agentmemory://observation/obs_mxy6ehlf_4d898402875b
tags: ["himalaya", "CLI email client", "search query DSL", "email filtering", "commandrun"]
timestamp: 2026-12-22T04:00:30.867817+00:00
source: agentmemory
session_id: local-0642ac7123d73f632d861321f3f0333db3ba6f7aa95c5e8adb050a4ced389897
importance: 2
confidence: 1
---
# Summary

Ran `himalaya envelope search --help` to inspect the search query DSL and available options for filtering email envelopes in the himalaya CLI email client. The output documents condition syntax, logical operators, sorting, and pagination/mailbox options. This matters for understanding how to construct email search queries against the active account.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope search --help 2&>1 | head -40
- Tool: terminal, exit code 0, status ok, duration 210ms
- himalaya is a CLI email client with a shared search query DSL for envelopes
- Query conditions: date, after, from, to, subject, body, flag (seen/answered/flagged/draft)
- Logical operators: and, or, not; grouping with parentheses; sort with order by [asc|desc]
- Options: -m/--mailbox, -p/--page (default 1), -s/--page-size (default 25), -w/--max-width, -r/--recipient

## Concepts
- himalaya
- CLI email client
- search query DSL
- email filtering

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
