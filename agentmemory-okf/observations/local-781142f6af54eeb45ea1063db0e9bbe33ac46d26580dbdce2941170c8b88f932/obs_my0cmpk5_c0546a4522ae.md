---
type: CommandRun
title: himalaya envelope search help
description: CLI help output for email envelope search
resource: agentmemory://observation/obs_my0cmpk5_c0546a4522ae
tags: ["email search DSL", "CLI envelope query", "commandrun"]
timestamp: 2026-12-23T16:30:24.485138+00:00
source: agentmemory
session_id: local-781142f6af54eeb45ea1063db0e9bbe33ac46d26580dbdce2941170c8b88f932
importance: 2
confidence: 1
---
# Summary

The help output documents himalaya's envelope search query language and available filtering, sorting, pagination, rendering, and account/mailbox options. It is a routine CLI reference lookup with no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --help exited 0
- Searches envelopes for the active account using a shared query DSL
- Positional query filters/sorts Date header for date clauses and case-insensitive substrings for text clauses
- Conditions include date, after, from, to, subject, body, and flag; combine with and, or, not, and parentheses
- Sort with order by date|from|to|subject [asc|desc]
- Options include mailbox, page, page-size, max-width, recipient, has-attachment, config, and account

## Concepts
- email search DSL
- CLI envelope query

_Importance: 2 · Confidence: 1_
