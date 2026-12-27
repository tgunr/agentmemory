---
type: CommandRun
title: himalaya envelope search help retrieved
description: Ran terminal command to inspect himalaya envelope search options
resource: agentmemory://observation/obs_mxw5ixie_ef5a87aaea39
tags: ["himalaya CLI", "email search DSL", "terminal command", "commandrun"]
timestamp: 2026-12-20T18:00:26.150122+00:00
source: agentmemory
session_id: local-5e0e7b567c5ee88ecbb7b6ecb1a0a945d56053c2b74b821e8c5b94fb3e7f6316
importance: 3
confidence: 1
---
# Summary

Retrieved help output for the himalaya CLI envelope search subcommand. The output documents the shared search query DSL, including filter conditions, boolean operators, sorting syntax, and available flags for mailbox, pagination, width, and recipient rendering. This information is useful for understanding how to query emails programmatically using himalaya.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --help 2&>1 | head -40
- Exit code: 0, duration: 253ms, tool call ID: call_5010131681790b37c1e6527a
- himalaya envelope search supports a shared search query DSL for filtering and sorting envelopes
- Query conditions include: date, after, from, to, subject, body, flag (seen, answered, flagged, draft)
- Boolean operators supported: and, or, not; grouping with parentheses; sort with order by date|from|to|subject [asc|desc]
- CLI options: -m/--mailbox, -p/--page, -s/--page-size, -w/--max-width, -r/--recipient
- Default page size falls back to config envelope.list.page-size, then hardcoded 25

## Concepts
- himalaya CLI
- email search DSL
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
