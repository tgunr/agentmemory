---
type: CommandRun
title: himalaya envelope list/search help lookup
description: Terminal command retrieved help text for himalaya CLI envelope subcommands
resource: agentmemory://observation/obs_my3qsjxz_92e1a35a2557
tags: ["himalaya email CLI", "envelope list/search subcommands", "query DSL", "command-line help", "commandrun"]
timestamp: 2026-12-26T01:30:10.295104+00:00
source: agentmemory
session_id: local-0cc4f4330cc735e0efc4dfeffbc8e3cc57774505f26b54a96e725380b117ca1d
importance: 2
confidence: 1
---
# Summary

The agent ran a terminal help command for the himalaya email CLI to learn the options and query DSL syntax for envelope list and envelope search. This matters because it documents how to list, filter, sort, and page email envelopes across backends using aliases or raw backend IDs.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --help and envelope search --help, exit code 0, duration 272ms
- envelope list orders envelopes by date descending; supports --mailbox, --page (default 1), --page-size (hard fallback 25), --max-width, --recipient, --has-attachment (opt-in)
- envelope search uses shared query DSL: conditions date, after, from, to, subject, body, flag (seen/answered/flagged/draft); combines with and/or/not, parentheses; sorts with order by
- Both commands accept --config to override config path and fall back to the inbox alias when mailbox is omitted

## Concepts
- himalaya email CLI
- envelope list/search subcommands
- query DSL
- command-line help

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
