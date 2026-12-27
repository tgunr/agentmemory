---
type: CommandRun
title: himalaya envelope list rejects date argument
description: Terminal command attempted to filter emails by date for default and gmail accounts
resource: agentmemory://observation/obs_mxymhuja_54648c848bd2
tags: ["himalaya CLI", "email envelope list", "command-line argument validation", "commandrun"]
timestamp: 2026-12-22T11:31:01.462576+00:00
source: agentmemory
session_id: local-dea1310f72e43336f462f1e5b099633e2862eae3624ad05b96e1041d6652de4b
importance: 3
confidence: 1
---
# Summary

A terminal command tried to list today's email envelopes (2026-12-22) using himalaya CLI for both default and gmail accounts, but the date argument is not supported by himalaya envelope list. Both invocations returned usage/help output instead of email results, indicating incorrect CLI syntax for date filtering.

## Facts
- Command executed: himalaya envelope list --account default date 2026-12-22 --page-size 60
- Command executed: himalaya envelope list --account gmail date 2026-12-22 --page-size 60
- Error returned: unexpected argument 'date' found for himalaya envelope list
- Both default and gmail account invocations returned usage/help output instead of email results
- Exit code: 0, duration: 174ms, status: ok

## Concepts
- himalaya CLI
- email envelope list
- command-line argument validation

_Importance: 3 · Confidence: 1_
