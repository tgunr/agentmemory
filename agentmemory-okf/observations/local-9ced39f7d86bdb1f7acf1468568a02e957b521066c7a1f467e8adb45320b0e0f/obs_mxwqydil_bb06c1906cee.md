---
type: CommandRun
title: himalaya envelope list fails with unexpected date argument
description: Terminal command iterating accounts default/gmail and dates 2026-12-20/2026-12-19
resource: agentmemory://observation/obs_mxwqydil_bb06c1906cee
tags: ["CLI command error", "himalaya email client argument parsing", "commandrun"]
timestamp: 2026-12-21T04:00:18.669967+00:00
source: agentmemory
session_id: local-9ced39f7d86bdb1f7acf1468568a02e957b521066c7a1f467e8adb45320b0e0f
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes via the himalaya CLI for two accounts and two dates, but failed because 'date' is not a recognized argument for `himalaya envelope list`. The error was consistent across all iterations, indicating incorrect CLI syntax rather than a transient issue.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account $acct date $d --page-size 60
- Error: unexpected argument 'date' found for all four account/date combinations
- Exit code: 2, duration: 289ms, is_error: true
- Task ID: cron:4146a8cc1cca:6d01773d43b74f69bec7eb1fce17e71a

## Concepts
- CLI command error
- himalaya email client argument parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
