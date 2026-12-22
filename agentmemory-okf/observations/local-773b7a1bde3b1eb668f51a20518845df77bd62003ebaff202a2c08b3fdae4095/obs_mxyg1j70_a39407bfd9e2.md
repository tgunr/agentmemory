---
type: CommandRun
title: himalaya envelope search help retrieved
description: Terminal command executed at /Users/davec with exit code 0
resource: agentmemory://observation/obs_mxyg1j70_a39407bfd9e2
tags: ["CLI help", "email search", "himalaya", "query DSL", "commandrun"]
timestamp: 2026-12-22T08:30:22.572570+00:00
source: agentmemory
session_id: local-773b7a1bde3b1eb668f51a20518845df77bd62003ebaff202a2c08b3fdae4095
importance: 3
confidence: 1
---
# Summary

The user ran `himalaya envelope search --help` to inspect the CLI reference for the envelope search subcommand. The command completed successfully, returning the query DSL syntax, supported filter conditions, sort options, and available flags for searching email envelopes across mailboxes.

## Facts
- Command: himalaya envelope search --help (binary at /opt/homebrew/bin/himalaya)
- Exit code: 0, duration: 111ms, no error
- Query DSL supports conditions: date, after, from, to, subject, body, flag (seen|answered|flagged|draft)
- Logical operators: and, or, not; grouping with parentheses; sort with order by date|from|to|subject [asc|desc]
- Options include: --mailbox, --page, --page-size, --max-width, --recipient, --has-attachment, --config, --account

## Concepts
- CLI help
- email search
- himalaya
- query DSL

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
