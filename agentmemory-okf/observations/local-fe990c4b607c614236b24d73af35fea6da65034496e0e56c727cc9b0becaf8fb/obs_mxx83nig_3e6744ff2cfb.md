---
type: CommandRun
title: Inspected himalaya envelope list and search CLI help
description: Ran terminal command to view himalaya envelope list/search options and query DSL syntax
resource: agentmemory://observation/obs_mxx83nig_3e6744ff2cfb
tags: ["himalaya email CLI", "envelope list/search", "query DSL", "commandrun"]
timestamp: 2026-12-21T12:00:18.376471+00:00
source: agentmemory
session_id: local-fe990c4b607c614236b24d73af35fea6da65034496e0e56c727cc9b0becaf8fb
importance: 2
confidence: 1
---
# Summary

Ran a terminal command to display help output for himalaya's envelope list and envelope search subcommands. The output documents CLI options for listing/searching email envelopes across backends, including mailbox alias resolution, pagination, and the shared search query DSL for filtering and sorting. This is reference information for building email CLI integration.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --help and envelope search --help
- Tool: terminal, status: ok, duration: 238ms
- envelope list options: --mailbox, --page, --page-size, --max-width, --recipient, --has-attachment, --config, --account
- envelope search supports QUERY positional with conditions: date, after, from, to, subject, body, flag (seen|answered|flagged|draft)
- Search supports logical operators and/or/not, parentheses, and order by date|from|to|subject [asc|desc]
- Default page-size fallback is 25 when config not set

## Concepts
- himalaya email CLI
- envelope list/search
- query DSL

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
