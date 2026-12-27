---
type: CommandRun
title: himalaya envelope search help output
description: Ran `/opt/homebrew/bin/himalaya envelope search --help` to inspect CLI search capabilities
resource: agentmemory://observation/obs_mxxjvwty_276f4589737f
tags: ["himalaya CLI", "email envelope search", "query DSL", "TOML config", "commandrun"]
timestamp: 2026-12-21T17:30:12.598302+00:00
source: agentmemory
session_id: local-5894e3911f619e69a2644487bbebb2a90d96d4af1bd803807a794f431f212449
importance: 2
confidence: 1
---
# Summary

Retrieved help text for the `himalaya envelope search` command to understand its query syntax and options. The output documents the DSL for filtering/sorting email envelopes and the available CLI flags, including mailbox, pagination, width, recipient rendering, attachment population, config override, and account selection.

## Facts
- Tool used: terminal; exit code 0; no error
- Command searches envelopes for the active account using a shared search query DSL
- Supported conditions: date, after, from, to, subject, body, flag (seen|answered|flagged|draft)
- Logical operators: and, or, not; grouping with parentheses; sort with order by date|from|to|subject [asc|desc]
- Options: -m/--mailbox, -p/--page, -s/--page-size (default fallback 25), -w/--max-width, -r/--recipient, --has-attachment, -c/--config (env HIMALAYA_CONFIG), -a/--account
- Config is TOML with account entries at root level; mailbox aliases are case-insensitive

## Concepts
- himalaya CLI
- email envelope search
- query DSL
- TOML config

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
