---
type: CommandRun
title: himalaya envelope search help displayed
description: Ran himalaya envelope search --help to inspect CLI query DSL
resource: agentmemory://observation/obs_mxwt4ycb_a3d3daa10416
tags: ["CLI help inspection", "query DSL", "himalaya email client", "commandrun"]
timestamp: 2026-12-21T05:01:24.827007+00:00
source: agentmemory
session_id: local-715e281d1d1f07d6f2fee558a2067f39086af1f7eb0539d706a42a7a01b68041
importance: 3
confidence: 1
---
# Summary

Executed the help command for himalaya envelope search to understand the CLI query DSL and available options. The command succeeded with exit code 0 in 360ms, revealing supported filter conditions, logical operators, sorting syntax, and pagination/output options for envelope searching.

## Facts
- Command executed: cd ~ && /opt/homebrew/bin/himalaya envelope search --help 2>&1 | head -40
- Exit code: 0, duration: 360ms, status: ok, no error
- Tool: himalaya envelope search — searches envelopes for active account using shared search query DSL
- Supported query conditions: date, after, from, to, subject, body, flag (seen/answered/flagged/draft)
- Query logic: and, or, not, parentheses grouping, order by date|from|to|subject [asc|desc]
- CLI options: -m/--mailbox, -p/--page (default 1), -s/--page-size, -w/--max-width, -r/--recipient
- Task ID: cron:4146a8cc1cca:6ed585e85cde42cca6e8393e5f9f86f6

## Concepts
- CLI help inspection
- query DSL
- himalaya email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
