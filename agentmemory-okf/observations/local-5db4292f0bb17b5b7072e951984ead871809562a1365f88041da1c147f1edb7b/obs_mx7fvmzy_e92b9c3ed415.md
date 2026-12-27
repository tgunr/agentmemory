---
type: CommandRun
title: Ran Himalaya envelope search help
description: Inspected available search query syntax and options
resource: agentmemory://observation/obs_mx7fvmzy_e92b9c3ed415
tags: ["Himalaya CLI", "email search query DSL", "envelope search", "commandrun"]
timestamp: 2026-12-03T10:56:00.814341+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 3
confidence: 1
---
# Summary

The help output documents Himalaya's shared envelope search DSL and command options. It confirms date/text filtering, boolean logic, sorting, pagination, mailbox selection, and JSON output are available.

## Facts
- Command: himalaya envelope search --help
- Exit code: 0
- Search supports filters: date, after, from, to, subject, body, flag; boolean operators and, or, not; grouping with parentheses; sorting via order by date|from|to|subject asc|desc.
- Options include mailbox, page, page-size, recipient rendering, attachment flag, config, account, backend, and JSON output.

## Concepts
- Himalaya CLI
- email search query DSL
- envelope search

_Importance: 3 · Confidence: 1_
