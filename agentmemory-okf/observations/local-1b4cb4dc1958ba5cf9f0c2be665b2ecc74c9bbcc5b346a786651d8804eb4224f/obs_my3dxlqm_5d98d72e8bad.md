---
type: CommandRun
title: himalaya envelope list/search help retrieved
description: Terminal command ran --help for himalaya envelope list and envelope search subcommands
resource: agentmemory://observation/obs_my3dxlqm_5d98d72e8bad
tags: ["CLI help documentation", "email envelope listing", "query DSL", "himalaya", "commandrun"]
timestamp: 2026-12-25T19:30:10.894059+00:00
source: agentmemory
session_id: local-1b4cb4dc1958ba5cf9f0c2be665b2ecc74c9bbcc5b346a786651d8804eb4224f
importance: 2
confidence: 1
---
# Summary

A terminal command retrieved help text for the himalaya CLI's envelope list and envelope search subcommands. This information-gathering step documents the available flags and query DSL syntax for listing and searching email envelopes, useful for understanding how to interact with the email backend through this tool.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --help and /opt/homebrew/bin/himalaya envelope search --help
- Exit code 0, no error, duration 223ms
- envelope list lists envelopes ordered by date descending; options include --mailbox, --page (default 1), --page-size (hard fallback 25), --max-width, --recipient, --has-attachment, --config
- envelope search uses shared query DSL supporting conditions: date, after, from, to, subject, body, flag (seen|answered|flagged|draft); combinators and/or/not; parentheses; order by date|from|to|subject [asc|desc]
- Both commands target the active account regardless of underlying backend

## Concepts
- CLI help documentation
- email envelope listing
- query DSL
- himalaya

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
