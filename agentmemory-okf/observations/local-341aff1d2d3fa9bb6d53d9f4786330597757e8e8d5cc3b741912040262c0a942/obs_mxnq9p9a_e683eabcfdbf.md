---
type: CommandRun
title: Explore himalaya envelope CLI
description: Inspecting help text for envelope management commands
resource: agentmemory://observation/obs_mxnq9p9a_e683eabcfdbf
tags: ["CLI help exploration", "search DSL", "himalaya envelope", "email backend protocols", "commandrun"]
timestamp: 2026-12-14T20:31:11.902987+00:00
source: agentmemory
session_id: local-341aff1d2d3fa9bb6d53d9f4786330597757e8e8d5cc3b741912040262c0a942
importance: 3
confidence: 1
---
# Summary

The user executed help commands for the `himalaya envelope` tool to understand how to list and search for mail envelopes. This provides the syntax for querying email metadata like sender, date, and subject.

## Facts
- The `himalaya envelope search` command uses a shared search query DSL.
- Search supports conditions: `date`, `after`, `from`, `to`, `subject`, `body`, and `flag` (seen|answered|flagged|draft).
- Sorting is supported via `order by <date|from|to|subject> [asc|desc]`.
- The `--backend` flag allows forcing specific protocols (imap, jmap, gmail, etc.).
- The `--mailbox` flag allows filtering by mailbox name or alias.

## Concepts
- CLI help exploration
- search DSL
- himalaya envelope
- email backend protocols

_Importance: 3 · Confidence: 1_
