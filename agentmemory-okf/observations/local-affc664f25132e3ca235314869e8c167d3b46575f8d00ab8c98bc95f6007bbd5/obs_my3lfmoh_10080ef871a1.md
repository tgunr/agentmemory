---
type: CommandRun
title: himalaya envelope list and search CLI help inspected
description: Terminal execution of himalaya help commands
resource: agentmemory://observation/obs_my3lfmoh_10080ef871a1
tags: ["CLI help documentation", "email envelope", "search query DSL", "himalaya email client", "commandrun"]
timestamp: 2026-12-25T23:00:09.233210+00:00
source: agentmemory
session_id: local-affc664f25132e3ca235314869e8c167d3b46575f8d00ab8c98bc95f6007bbd5
importance: 2
confidence: 1
---
# Summary

A terminal command displayed help output for the himalaya email CLI's envelope list and envelope search subcommands. The output documents flags for mailbox selection, paging, width, recipient rendering, and the shared search query DSL used to filter and sort email envelopes. This matters for understanding how to query email data through the himalaya tool.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --help and envelope search --help
- Exit code: 0, no error, duration 387ms
- envelope list options: -m/--mailbox, -p/--page, -s/--page-size, -w/--max-width, -r/--recipient, --has-attachment, -c/--config
- envelope search options: -m/--mailbox, -p/--page, -s/--page-size, -w/--max-width, -r/--recipient
- Search DSL supports conditions: date, after, from, to, subject, body, flag; combinators: and, or, not; sort via order by date|from|to|subject
- Default page size falls back to 25 when config unset

## Concepts
- CLI help documentation
- email envelope
- search query DSL
- himalaya email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
