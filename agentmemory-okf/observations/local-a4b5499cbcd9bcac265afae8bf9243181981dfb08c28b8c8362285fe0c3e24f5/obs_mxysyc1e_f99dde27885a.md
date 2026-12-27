---
type: CommandRun
title: himalaya envelope search --help executed
description: Terminal command to view himalaya CLI envelope search documentation
resource: agentmemory://observation/obs_mxysyc1e_f99dde27885a
tags: ["CLI help", "email search", "query DSL", "himalaya", "commandrun"]
timestamp: 2026-12-22T14:31:48.338601+00:00
source: agentmemory
session_id: local-a4b5499cbcd9bcac265afae8bf9243181981dfb08c28b8c8362285fe0c3e24f5
importance: 3
confidence: 1
---
# Summary

The agent executed the himalaya CLI envelope search help command to learn the search query syntax and options. The command completed successfully, showing that himalaya supports filtering email envelopes by date, sender, recipient, subject, body, and flags with boolean logic and sorting. This information is useful for understanding how to query emails programmatically using the himalaya tool.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --help 2>&1 | head -40
- Tool: terminal, exit code: 0, duration: 230 ms
- himalaya envelope search supports query DSL with conditions: date, after, from, to, subject, body, flag
- Boolean operators and/or/not and parenthesized grouping are supported
- Sorting via order by <date|from|to|subject> [asc|desc]
- Options: -m/--mailbox, -p/--page, -s/--page-size, -w/--max-width, -r/--recipient
- Default page size is 25 when not configured

## Concepts
- CLI help
- email search
- query DSL
- himalaya

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
