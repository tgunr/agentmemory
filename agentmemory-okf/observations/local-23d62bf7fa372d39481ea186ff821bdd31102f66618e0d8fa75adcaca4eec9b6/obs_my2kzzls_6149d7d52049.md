---
type: CommandRun
title: Himalaya envelope search help output
description: Inspected CLI usage for searching email envelopes
resource: agentmemory://observation/obs_my2kzzls_6149d7d52049
tags: ["email search CLI", "himalaya", "query DSL", "commandrun"]
timestamp: 2026-12-25T06:00:13.312507+00:00
source: agentmemory
session_id: local-23d62bf7fa372d39481ea186ff821bdd31102f66618e0d8fa75adcaca4eec9b6
importance: 2
confidence: 1
---
# Summary

Ran himalaya's envelope search help to learn the query DSL and options. The command supports rich filtering by date, sender/recipient, subject, body, and flags, with boolean combination and sorting, plus JSON output and pagination.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --help
- Search supports filter/sort via trailing positional QUERY arguments
- Conditions: date, after, from, to, subject, body, flag (seen/answered/flagged/draft)
- Combine conditions with and, or, not; group with parentheses
- Sort via "order by date|from|to|subject [asc|desc]"
- Mailbox selectable via -m/--mailbox; defaults to inbox alias
- Pagination via -p/--page and -s/--page-size (default page size 25)
- Options include --recipient, --has-attachment, --json, --config, --account, --backend, --log-level

## Concepts
- email search CLI
- himalaya
- query DSL

_Importance: 2 · Confidence: 1_
