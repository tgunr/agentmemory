---
type: CommandRun
title: Inspected himalaya envelope list and search CLI help
description: Ran himalaya envelope list --help and envelope search --help via terminal
resource: agentmemory://observation/obs_my2un6hw_c0830973c53e
tags: ["himalaya CLI email client", "envelope list", "envelope search query DSL", "commandrun"]
timestamp: 2026-12-25T10:30:11.876518+00:00
source: agentmemory
session_id: local-965b1cacec3cd861135667010d4c25117802148291f563967792cd08273c4c32
importance: 3
confidence: 1
---
# Summary

The agent queried the CLI help for himalaya's envelope list and envelope search subcommands to understand available options and the search query DSL. This matters because it reveals how to filter, sort, and paginate email envelopes programmatically, including the default page-size fallback of 25 and flag-based filtering.

## Facts
- Tool: terminal; command checked himalaya envelope list and envelope search help; exit_code 0, status ok
- himalaya envelope list lists envelopes for the active account, ordered by date descending (most recent first)
- List options: --mailbox, --page (default 1), --page-size (fallback 25), --max-width, --recipient, --config, --has-attachment
- himalaya envelope search uses shared search query DSL with conditions: date, after, from, to, subject, body, flag (seen|answered|flagged|draft); combinators and/or/not; order by date|from|to|subject [asc|desc]
- Search options mirror list options: --mailbox, --page, --page-size, --max-width, --recipient
- Binary located at /opt/homebrew/bin/himalaya

## Concepts
- himalaya CLI email client
- envelope list
- envelope search query DSL

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
