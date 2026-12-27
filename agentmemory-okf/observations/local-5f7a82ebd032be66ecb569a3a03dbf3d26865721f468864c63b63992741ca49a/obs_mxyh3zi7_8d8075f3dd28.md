---
type: CommandRun
title: Checked himalaya envelope search help
description: Retrieved CLI help for envelope search query DSL syntax
resource: agentmemory://observation/obs_mxyh3zi7_8d8075f3dd28
tags: ["himalaya CLI", "email envelope search", "query DSL", "commandrun"]
timestamp: 2026-12-22T09:00:16.639002+00:00
source: agentmemory
session_id: local-5f7a82ebd032be66ecb569a3a03dbf3d26865721f468864c63b63992741ca49a
importance: 2
confidence: 1
---
# Summary

Ran the himalaya envelope search --help command to inspect the available search query DSL and options. The output documents the condition keywords, boolean combinators, grouping, sorting, and CLI flags for searching envelopes.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --help
- Conditions: date, after, from, to, subject, body, flag (seen|answered|flagged|draft)
- Combine conditions with and, or, not; group with parentheses
- Sort with order by date|from|to|subject asc|desc
- Options: -m mailbox, -p page (default 1), -s page-size (default 25), -w max-width, -r recipient
- Exit code 0, no error

## Concepts
- himalaya CLI
- email envelope search
- query DSL

_Importance: 2 · Confidence: 1_
