---
type: CommandRun
title: Inspected himalaya envelope search help output
description: Terminal command querying himalaya CLI envelope search DSL syntax
resource: agentmemory://observation/obs_mxyw48nj_d3763eb4a097
tags: ["himalaya CLI", "email envelope search", "query DSL", "mailbox alias resolution", "[mailbox.alias]", "commandrun"]
timestamp: 2026-12-22T16:00:22.735068+00:00
source: agentmemory
session_id: local-f016ef984ad24ae19ccb43058775edf4963be6d52a1023a8a7685eb6a0627d43
importance: 4
confidence: 1
---
# Summary

The agent ran himalaya envelope search --help to inspect the CLI's envelope search query DSL. The help output confirms support for date and substring text filters, boolean logic with and/or/not and parentheses, sorting by date/from/to/subject, pagination via page/page-size, and mailbox alias resolution through [mailbox.alias]. This documents the search syntax available for querying email envelopes in himalaya.

## Facts
- Executed: export HIMALAYA=/opt/homebrew/bin/himalaya then $HIMALAYA envelope search --help 2&1 | head -40
- Exit code: 0; duration: 138ms; tool: terminal
- Search DSL supports filters: date, after, from, to, subject, body, flag (seen|answered|flagged|draft)
- Boolean operators and grouping supported: and, or, not, parentheses
- Sorting supported: order by <date|from|to|subject> [asc|desc]
- Default page size is 25 when envelope.list.page-size config is unset
- -m/--mailbox resolves names case-insensitively against [mailbox.alias], falling back to inbox alias

## Concepts
- himalaya CLI
- email envelope search
- query DSL
- mailbox alias resolution
- [mailbox.alias]

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
