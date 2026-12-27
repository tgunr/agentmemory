---
type: CommandRun
title: himalaya envelope search help inspection
description: Retrieved CLI usage for envelope search command
resource: agentmemory://observation/obs_mxz6u5fa_2a9d9cbcdb4b
tags: ["himalaya CLI", "email search query DSL", "commandrun"]
timestamp: 2026-12-22T21:00:27.766908+00:00
source: agentmemory
session_id: local-cc2efce1e01d9e76b5b10dd93082f4ff80b18dcc0411babfce72754f9bb010b0
importance: 2
confidence: 1
---
# Summary

The himalaya CLI envelope search help was queried to understand available search query syntax and options. The tool supports a rich query DSL with date/text filters, boolean combinators, sorting, pagination, and mailbox selection.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default --help
- Exit code: 0, duration: 267ms
- Supports filter/sort query DSL targeting Date header and case-insensitive substring matching
- Conditions: date, after, from, to, subject, body, flag (seen|answered|flagged|draft)
- Combine with and, or, not; group with parentheses; sort with "order by date|from|to|subject [asc|desc]"
- Options: -m mailbox, -p page (default 1), -s page-size (default 25), -w max-width, -r recipient (show To instead of From)

## Concepts
- himalaya CLI
- email search query DSL

_Importance: 2 · Confidence: 1_
