---
type: CommandRun
title: himalaya envelope list fails with unexpected argument date
description: Terminal command returned usage error for invalid positional argument
resource: agentmemory://observation/obs_mxwf5x1k_779cc9f33b16
tags: ["himalaya", "email CLI", "command-line argument validation", "shell pipeline", "commandrun"]
timestamp: 2026-12-20T22:30:15.176096+00:00
source: agentmemory
session_id: local-f92e48b592dac3eaa02379ec969d357e641f770e19293a5a1a4c3117c7f88d56
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes using himalaya with a positional date argument, but himalaya's envelope list subcommand does not accept date as an argument, producing a usage error. The shell pipeline still exited 0 because tail succeeded, so the failure was only visible in stdout/stderr.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 100 date 2026-12-20 2>&1 | tail -60
- Error output: error: unexpected argument 'date' found
- Exit code: 0 (pipeline via tail succeeded)
- is_error: false, error_message: null
- task_id: cron:4146a8cc1cca:056e297f4f5e4fa9b0778be83eb7f889
- turn_id: local-f92e48b592dac3eaa02379ec969d357e641f770e19293a5a1a4c3117c7f88d56:cron:4146a8cc1cca:056e297f4f5e4fa9b0778be83eb7f889:8596694a

## Concepts
- himalaya
- email CLI
- command-line argument validation
- shell pipeline

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
