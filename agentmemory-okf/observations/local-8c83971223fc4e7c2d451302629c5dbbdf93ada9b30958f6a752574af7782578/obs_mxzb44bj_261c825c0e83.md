---
type: CommandRun
title: himalaya envelope list failed with invalid date argument
description: CLI email listing rejected positional date argument for default and gmail accounts
resource: agentmemory://observation/obs_mxzb44bj_261c825c0e83
tags: ["himalaya CLI", "email envelope list", "command-line argument validation", "commandrun"]
timestamp: 2026-12-22T23:00:11.359496+00:00
source: agentmemory
session_id: local-8c83971223fc4e7c2d451302629c5dbbdf93ada9b30958f6a752574af7782578
importance: 3
confidence: 1
---
# Summary

The agent attempted to list email envelopes for two accounts (default and gmail) on date 2026-12-22 using the himalaya CLI, but the `date` argument is not accepted as a positional argument by `himalaya envelope list`. Both invocations failed identically, indicating the command syntax must be revised to use supported options instead of positional arguments.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account default date 2026-12-22
- Command executed: /opt/homebrew/bin/himalaya envelope list --account gmail date 2026-12-22
- Both commands returned error: unexpected argument 'date' found
- Usage shown: himalaya envelope list [OPTIONS], suggestion to try --help
- Task ID: cron:4146a8cc1cca:ec49f56f761c4144bc36cbec6f75f0d0

## Concepts
- himalaya CLI
- email envelope list
- command-line argument validation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
