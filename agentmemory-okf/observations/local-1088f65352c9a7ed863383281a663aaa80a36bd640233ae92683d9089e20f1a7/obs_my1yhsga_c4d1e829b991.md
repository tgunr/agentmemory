---
type: CommandRun
title: himalaya envelope list date filter syntax incorrect
description: Cron email listing failed for both accounts on 2026-12-23 and 2026-12-24
resource: agentmemory://observation/obs_my1yhsga_c4d1e829b991
tags: ["himalaya CLI", "email envelope listing", "CLI argument syntax", "commandrun"]
timestamp: 2026-12-24T19:30:12.682459+00:00
source: agentmemory
session_id: local-1088f65352c9a7ed863383281a663aaa80a36bd640233ae92683d9089e20f1a7
importance: 3
confidence: 1
---
# Summary

The cron task attempted to list recent emails for the default and gmail accounts but used an invalid `date` positional argument. The correct filtering flag (likely `--date` or a query option) must be discovered via `himalaya envelope list --help` before retrying.

## Facts
- Command invoked `/opt/homebrew/bin/himalaya envelope list --account $a date 2026-12-23` and `... date 2026-12-24` for accounts default and gmail
- himalaya rejected `date` as an unexpected positional argument; usage is `himalaya envelope list [OPTIONS]`
- No emails were retrieved; exit code 0 but all four invocations printed usage errors

## Concepts
- himalaya CLI
- email envelope listing
- CLI argument syntax

_Importance: 3 · Confidence: 1_
