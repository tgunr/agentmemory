---
type: CommandRun
title: himalaya envelope search --help output captured
description: Terminal command executed to inspect himalaya email CLI search syntax
resource: agentmemory://observation/obs_mxwjgbk1_c2114cf3e167
tags: ["himalaya CLI", "email envelope search", "query DSL", "commandrun"]
timestamp: 2026-12-21T00:30:19.009734+00:00
source: agentmemory
session_id: local-2814a9d36deaa12237bb17b6c1cad46c90cc32fead3ac63a5a1d9b062aca1f14
importance: 2
confidence: 1
---
# Summary

A terminal command was run to display the help text for himalaya envelope search. The output documents the shared search query DSL for filtering email envelopes by date, sender, recipient, subject, body, and flags, with boolean logic and sorting. This matters because it defines the query syntax used for searching email in the himalaya CLI client.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --help 2&>1 | head -60
- Exit code: 0, duration: 285 ms, status: ok
- Usage: himalaya envelope search [OPTIONS] [QUERY]...
- Query conditions: date, after, from, to, subject, body, flag (seen|answered|flagged|draft)
- Boolean operators: and, or, not; grouping with parentheses; sort with order by date|from|to|subject [asc|desc]
- Options: -m/--mailbox, -p/--page (default 1), -s/--page-size (default 25), -w/--max-width, -r/--recipient, --has-attachment, -c/--config, -a/--account
- Config path supports HIMALAYA_CONFIG env var and multiple paths delimited by :

## Concepts
- himalaya CLI
- email envelope search
- query DSL

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
