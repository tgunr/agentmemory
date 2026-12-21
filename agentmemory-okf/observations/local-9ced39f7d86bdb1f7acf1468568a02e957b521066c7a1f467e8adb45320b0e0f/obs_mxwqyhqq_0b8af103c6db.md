---
type: CommandRun
title: himalaya email search failed due to argument parsing error
description: Terminal command searching emails across 2 accounts and 2 dates exited with code 1
resource: agentmemory://observation/obs_mxwqyhqq_0b8af103c6db
tags: ["CLI argument parsing", "himalaya email client", "shell loop", "commandrun"]
timestamp: 2026-12-21T04:00:24.146860+00:00
source: agentmemory
session_id: local-9ced39f7d86bdb1f7acf1468568a02e957b521066c7a1f467e8adb45320b0e0f
importance: 4
confidence: 1
---
# Summary

A shell loop attempted to search emails via the himalaya CLI for two accounts and two dates, but every invocation failed because `--page-size 60` was treated as part of the date query string rather than a separate flag. The himalaya query parser requires `and`, `or`, or end of input after a date filter, so the leading dash of `--page-size` caused a parse error. The command needs restructuring to pass `--page-size` before the query or use proper separator syntax.

## Facts
- Command: nested loop over accounts (default, gmail) and dates (2026-12-20, 2026-12-19) running `/opt/homebrew/bin/himalaya envelope search --account $acct date $d --page-size 60`
- All 4 searches failed identically with parse error: "cannot parse search emails query `date 2026-12-20 --page-size 60`"
- Parser error detail: found '-' expected space between filters, `and`, `or`, or end of input
- Exit code: 1, status: error, duration: 2355ms
- Task ID: cron:4146a8cc1cca:6d01773d43b74f69bec7eb1fce17e71a

## Concepts
- CLI argument parsing
- himalaya email client
- shell loop

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
