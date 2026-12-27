---
type: CommandRun
title: Displayed himalaya envelope search help
description: Terminal command to view envelope search DSL documentation
resource: agentmemory://observation/obs_my1bzl6n_b07c22d34596
tags: ["himalaya CLI", "email envelope search", "query DSL", "commandrun"]
timestamp: 2026-12-24T09:00:11.903422+00:00
source: agentmemory
session_id: local-7f067bb65a060b0c223ea3fd0fbbe43cec1b1e9fd62c8deeb43879105f1b09b5
importance: 3
confidence: 1
---
# Summary

The agent requested help for the himalaya envelope search command to learn the shared search query DSL for filtering email envelopes. The command succeeded with exit code 0 in 326ms, documenting conditions for headers and body, flag filtering, boolean logic, sorting, pagination, and account/mailbox selection options.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope search --help 2&>1 | head -60
- Tool: terminal, exit code: 0, duration: 326 ms, status: ok
- Supports query conditions: date, after, from, to, subject, body, flag (seen/answered/flagged/draft)
- Logical operators: and, or, not; grouping with parentheses; sort with order by date|from|to|subject [asc|desc]
- Options: -m/--mailbox, -p/--page, -s/--page-size, -w/--max-width, -r/--recipient, --has-attachment, -c/--config, -a/--account
- Default page size is 25 when config envelope.list.page-size is unset

## Concepts
- himalaya CLI
- email envelope search
- query DSL

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
