---
type: CommandRun
title: himalaya envelope search and list help output
description: Ran himalaya envelope search --help and envelope list --help via terminal
resource: agentmemory://observation/obs_mxx712e0_971ceaf2694b
tags: ["himalaya", "CLI email client", "envelope search", "query DSL", "himalaya envelope list", "commandrun"]
timestamp: 2026-12-21T11:30:18.072599+00:00
source: agentmemory
session_id: local-153f1e4b92e2ed4c727db71961a006cded8af9b31b57ba7747cf577613fc6896
importance: 3
confidence: 1
---
# Summary

The agent executed help commands for the himalaya CLI's envelope search and list subcommands to learn their syntax. The output documents a shared search query DSL for filtering and sorting email envelopes by headers and flags, plus pagination and display options. This matters because it establishes how email querying works in the himalaya email client.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --help 2&>1 | head -40 and envelope list --help
- Exit code: 0, status ok, no error
- envelope search supports query DSL with conditions: date <yyyy-mm-dd>, after <yyyy-mm-dd>, from <pattern>, to <pattern>, subject <pattern>, body <pattern>, flag <seen|answered|flagged|draft>
- Search DSL combines with and/or/not, parentheses, and order by <date|from|to|subject> [asc|desc]
- envelope list orders envelopes by date descending (most recent first)
- Both commands support -m/--mailbox, -p/--page, -s/--page-size, -w/--max-width, -r/--recipient options
- Default page size is 25 when config envelope.list.page-size is unset
- envelope list has optional --has-attachment and -c/--config flags

## Concepts
- himalaya
- CLI email client
- envelope search
- query DSL
- himalaya envelope list

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
