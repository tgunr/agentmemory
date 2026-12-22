---
type: CommandRun
title: himalaya envelope list failed due to invalid date argument
description: Terminal command error while listing emails by date
resource: agentmemory://observation/obs_mxw5itv9_dae6d62f00d3
tags: ["CLI argument validation", "himalaya email client", "cron scheduled task", "command-line error handling", "commandrun"]
timestamp: 2026-12-20T18:00:21.429720+00:00
source: agentmemory
session_id: local-5e0e7b567c5ee88ecbb7b6ecb1a0a945d56053c2b74b821e8c5b94fb3e7f6316
importance: 4
confidence: 1
---
# Summary

A terminal command using the himalaya CLI to list email envelopes by date failed because the envelope list subcommand does not accept a positional date argument. The command ran for both 2026-12-19 and 2026-12-20, producing identical usage errors and exiting with code 2 after 253ms.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default date 2026-12-19 -s 100 and same for 2026-12-20
- Error: unexpected argument 'date' found; exit code 2; duration 253 ms
- Task ID: cron:4146a8cc1cca:a7da2d5fc6774e1dba1d8f0394a5c730; tool_call_id: call_5b055c3d1af7de5b1cee4571
- himalaya envelope list does not accept a positional date argument

## Concepts
- CLI argument validation
- himalaya email client
- cron scheduled task
- command-line error handling

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
