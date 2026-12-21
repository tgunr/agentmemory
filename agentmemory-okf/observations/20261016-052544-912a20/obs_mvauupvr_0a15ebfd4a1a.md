---
type: CommandRun
title: Terminal command failed due to background & operator
description: Attempted to launch Kilo app with silly logging in background via terminal
resource: agentmemory://observation/obs_mvauupvr_0a15ebfd4a1a
tags: ["terminal background execution", "Kilo application logging", "commandrun"]
timestamp: 2026-10-16T10:59:05.986509+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to restart the Kilo application with silly log level, but it failed because the shell backgrounding operator (&) is not allowed in foreground terminal calls. The correct approach is to use the terminal tool's background=true parameter instead of &, then run follow-up health checks.

## Facts
- Command attempted to quit Kilo app, sleep 3 seconds, count lines in ~/Library/Logs/Kilo/main.log, then launch /Applications/Kilo.app/Contents/MacOS/Kilo with KILO_LOG_LEVEL=silly in background
- Exit code: -1
- Status: error
- Error message: "Foreground command uses '&' backgrounding. Re-send WITHOUT the '&' as terminal(command="<cmd>", background=true) — add notify_on_complete=true for bounded jobs — then run health checks and tests in follow-up terminal calls."
- Launch script path: /tmp/kilox/launch_silly.sh
- Output log path: /tmp/kilox/silly.out

## Concepts
- terminal background execution
- Kilo application logging

## Files
- `~/Library/Logs/Kilo/main.log`
- `/tmp/kilox/launch_silly.sh`
- `/tmp/kilox/silly.out`

_Importance: 4 · Confidence: 1_
