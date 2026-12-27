---
type: CommandRun
title: himalaya envelope list and search help inspected
description: Ran himalaya CLI help to discover envelope command options and search DSL
resource: agentmemory://observation/obs_my2bczbs_1d45427f4390
tags: ["himalaya CLI", "email envelope", "search query DSL", "terminal command", "commandrun"]
timestamp: 2026-12-25T01:30:23.320652+00:00
source: agentmemory
session_id: local-a8b84040e9ec95f33ea5dbb3be64d33f8f69557a38907a7d7e24a799c847250d
importance: 4
confidence: 1
---
# Summary

The agent ran himalaya CLI help commands to learn the options for listing and searching email envelopes. This documents the available flags and the shared search query DSL, including filter conditions, boolean operators, and sorting syntax, which is relevant for building email querying functionality.

## Facts
- Executed `himalaya envelope list --help` and `himalaya envelope search --help` via terminal at /tmp
- `envelope list` lists envelopes ordered by date descending; supports -m/--mailbox, -p/--page (default 1), -s/--page-size (default 25), -w/--max-width, -r/--recipient, --has-attachment, -c/--config
- `envelope search` supports shared query DSL with conditions: date <yyyy-mm-dd>, after <yyyy-mm-dd>, from, to, subject, body, flag <seen|answered|flagged|draft>, combined with and/or/not, parenthesized, sorted with `order by <date|from|to|subject> [asc|desc]`
- Both commands accept -m/--mailbox, -p/--page, -s/--page-size, -w/--max-width, -r/--recipient options
- Command completed with exit code 0, no error, duration 256 ms

## Concepts
- himalaya CLI
- email envelope
- search query DSL
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
