---
type: CommandRun
title: himalaya envelope search --help output captured
description: Ran terminal command to view himalaya envelope search help documentation
resource: agentmemory://observation/obs_my1hcj8s_da26ab1909af
tags: ["CLI help documentation", "email envelope search", "query DSL", "himalaya email client", "commandrun"]
timestamp: 2026-12-24T11:30:13.996822+00:00
source: agentmemory
session_id: local-13bfc11f9eec750229641c763b53ba7df89ffe4e50c41fb176c44efda7e4619a
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to retrieve the help text for `himalaya envelope search`. The output documents the query DSL for searching email envelopes, including filter conditions, logical operators, sorting, and pagination options. This information establishes how to construct search queries for the himalaya email client.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account default --help 2&>1 | head -40
- Exit code: 0, status: ok, duration: 214ms
- Usage: himalaya envelope search [OPTIONS] [QUERY]...
- Supported conditions: date, after, from, to, subject, body, flag (seen|answered|flagged|draft)
- Logical operators: and, or, not; grouping with parentheses; sort with order by <date|from|to|subject> [asc|desc]
- Options: -m/--mailbox, -p/--page (default 1), -s/--page-size (default 25), -w/--max-width, -r/--recipient

## Concepts
- CLI help documentation
- email envelope search
- query DSL
- himalaya email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
