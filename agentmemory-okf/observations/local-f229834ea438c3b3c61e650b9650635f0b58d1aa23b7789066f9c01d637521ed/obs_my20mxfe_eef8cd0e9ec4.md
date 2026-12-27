---
type: CommandRun
title: himalaya envelope search help retrieved via terminal
description: Ran /opt/homebrew/bin/himalaya envelope search --help to inspect CLI query DSL
resource: agentmemory://observation/obs_my20mxfe_eef8cd0e9ec4
tags: ["himalaya CLI", "email envelope search", "query DSL", "terminal command", "commandrun"]
timestamp: 2026-12-24T20:30:11.642113+00:00
source: agentmemory
session_id: local-f229834ea438c3b3c61e650b9650635f0b58d1aa23b7789066f9c01d637521ed
importance: 3
confidence: 1
---
# Summary

The agent executed a terminal command to display the help text for himalaya envelope search. The output documents the shared search query DSL for filtering email envelopes by headers and body, with optional sorting, pagination, and account/mailbox targeting. This defines the query syntax usable for email retrieval in the himalaya CLI.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --help 2&>1 | head -60
- Exit code: 0, status: ok, duration: 297ms
- Supports filter conditions: date, after, from, to, subject, body, flag (seen|answered|flagged|draft)
- Supports logical operators: and, or, not, parentheses grouping
- Supports sorting: order by <date|from|to|subject> [asc|desc]
- Options include -m/--mailbox, -p/--page, -s/--page-size, -w/--max-width, -r/--recipient, --has-attachment, -c/--config, -a/--account
- Default page-size fallback is 25 when config envelope.list.page-size is unset

## Concepts
- himalaya CLI
- email envelope search
- query DSL
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
