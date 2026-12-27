---
type: CommandRun
title: himalaya envelope list failed: unexpected argument 'after'
description: CLI command error in cron task
resource: agentmemory://observation/obs_mxxceifw_0af9e640658e
tags: ["CLI argument parsing error", "himalaya email client", "cron task", "commandrun"]
timestamp: 2026-12-21T14:00:43.484469+00:00
source: agentmemory
session_id: local-20b4b6f128ccbfa3201ace029180b7216f531a7b177987ba9c34fa516b0d7b72
importance: 4
confidence: 1
---
# Summary

A terminal command using the himalaya CLI to list email envelopes for the gmail account failed because 'after' is not a valid argument for the 'envelope list' subcommand. The command exited with code 2 after 706ms, indicating an argument parsing error rather than a runtime failure.

## Facts
- Command: himalaya envelope list --account gmail --page-size 20 after 2026-12-18
- Error message: error: unexpected argument 'after' found
- Exit code: 2
- Duration: 706ms
- Task ID: cron:a9b330e497a5:bbae22f4e2a140f19def2ee6d09a9e67
- Tool call ID: call_1faed6bf1ca7475e8a8f8e4676375716

## Concepts
- CLI argument parsing error
- himalaya email client
- cron task

_Importance: 4 · Confidence: 1_
