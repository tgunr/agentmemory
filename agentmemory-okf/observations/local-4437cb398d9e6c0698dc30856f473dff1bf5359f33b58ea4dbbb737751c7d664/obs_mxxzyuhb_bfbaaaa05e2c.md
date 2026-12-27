---
type: CommandRun
title: Explored himalaya envelope search CLI help
description: Ran himalaya envelope search --help to inspect query DSL and options
resource: agentmemory://observation/obs_mxxzyuhb_bfbaaaa05e2c
tags: ["CLI help output", "search query DSL", "himalaya email client", "commandrun"]
timestamp: 2026-12-22T01:00:23.375460+00:00
source: agentmemory
session_id: local-4437cb398d9e6c0698dc30856f473dff1bf5359f33b58ea4dbbb737751c7d664
importance: 2
confidence: 1
---
# Summary

Ran the himalaya CLI envelope search help command to learn the shared search query DSL for filtering and sorting email envelopes regardless of backend. The output documents condition syntax, logical operators, sorting, and pagination options. This exploration informs how envelope search queries can be constructed in the codebase.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --help 2&>1 | head -40
- Exit code 0, output captured successfully via terminal tool
- Search supports conditions: date, after, from, to, subject, body, flag (seen|answered|flagged|draft)
- Logical operators: and, or, not; grouping with parentheses; sorting via order by <date|from|to|subject> [asc|desc]
- Options include --mailbox, --page (default 1), --page-size (default 25), --max-width, --recipient
- Task ID: cron:4146a8cc1cca:7576fafaf7e54c3da18c915e3aec4818

## Concepts
- CLI help output
- search query DSL
- himalaya email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
