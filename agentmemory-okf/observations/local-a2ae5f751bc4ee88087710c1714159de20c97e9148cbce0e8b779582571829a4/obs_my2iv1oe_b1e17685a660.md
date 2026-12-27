---
type: CommandRun
title: Retrieved himalaya envelope list and search CLI help
description: Terminal help output for envelope list and envelope search subcommands
resource: agentmemory://observation/obs_my2iv1oe_b1e17685a660
tags: ["himalaya CLI", "email envelope", "search query DSL", "mailbox alias", "commandrun"]
timestamp: 2026-12-25T05:00:23.486325+00:00
source: agentmemory
session_id: local-a2ae5f751bc4ee88087710c1714159de20c97e9148cbce0e8b779582571829a4
importance: 2
confidence: 1
---
# Summary

Fetched help documentation for himalaya envelope list and envelope search subcommands to understand CLI options and the shared search query DSL. The output confirms envelope listing defaults to page 1 with a hard fallback page size of 25, and search supports filtering by headers/flags plus sorting with asc/desc.

## Facts
- himalaya envelope list lists envelopes for the active account ordered by date descending
- List options include --mailbox, --page, --page-size, --max-width, --recipient, --has-attachment, --config
- Default page size falls back to 25 when config envelope.list.page-size is unset
- himalaya envelope search uses shared search query DSL with positional [QUERY] arguments
- Query DSL supports conditions: date, after, from, to, subject, body, flag seen|answered|flagged|draft
- Query DSL supports logical operators and, or, not, parentheses grouping, and order by date|from|to|subject [asc|desc]
- Search options mirror list: --mailbox, --page, --page-size, --max-width, --recipient
- Command executed via /opt/homebrew/bin/himalaya with exit code 0

## Concepts
- himalaya CLI
- email envelope
- search query DSL
- mailbox alias

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
