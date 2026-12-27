---
type: CommandRun
title: Looked up himalaya envelope search help
description: Cron task inspected CLI help for email search syntax
resource: agentmemory://observation/obs_my1ns1vn_cffc66b2e1d2
tags: ["himalaya CLI", "email search query DSL", "commandrun"]
timestamp: 2026-12-24T14:30:15.683886+00:00
source: agentmemory
session_id: local-3948ae970a9e867cf7021c1eb80a346304ed5c820822d2e68f39a9864e5a2172
importance: 3
confidence: 1
---
# Summary

Ran himalaya envelope search --help to learn the email search query DSL. The output documents available filters, combinators, sorting, and pagination options for searching envelopes.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --help
- Exit code 0, no error
- Supports query filters: date, after, from, to, subject, body, flag
- Supports combinators: and, or, not, parentheses
- Supports sorting: order by date|from|to|subject [asc|desc]
- Options: -m mailbox, -p page (default 1), -s page-size (default 25), -w max-width, -r recipient

## Concepts
- himalaya CLI
- email search query DSL

_Importance: 3 · Confidence: 1_
