---
type: CommandRun
title: himalaya envelope list fails with unexpected date argument
description: Terminal command run in cron task returned exit code 2
resource: agentmemory://observation/obs_mxynjeci_b6504728d13c
tags: ["CLI argument parsing", "himalaya email client", "cron task", "commandrun"]
timestamp: 2026-12-22T12:00:13.410867+00:00
source: agentmemory
session_id: local-5d72cee371ae28a5387c773852053923b4ca3e2b8b55cc7351e9b728755fe668
importance: 5
confidence: 1
---
# Summary

A terminal command attempted to list himalaya email envelopes for two dates by passing `date` as a positional argument, but `himalaya envelope list` accepts only options. Both invocations for 2026-12-21 and 2026-12-22 failed with exit code 2, indicating invalid CLI syntax that must be corrected to use supported flags.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail date 2026-12-21 and date 2026-12-22
- Error: unexpected argument 'date' found; Usage: himalaya envelope list [OPTIONS]
- Exit code: 2, is_error: true, status: error
- Task ID: cron:4146a8cc1cca:649f42cc5e2a4da5b25fbdb7e859b5d7
- Both date queries failed identically with the same CLI usage error

## Concepts
- CLI argument parsing
- himalaya email client
- cron task

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
