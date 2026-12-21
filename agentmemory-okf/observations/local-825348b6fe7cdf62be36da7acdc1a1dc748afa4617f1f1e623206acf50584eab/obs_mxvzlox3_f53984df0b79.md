---
type: CommandRun
title: Terminal command rejected for using shell background wrapper
description: Hermes terminal tool error for Freefall build attempt
resource: agentmemory://observation/obs_mxvzlox3_f53984df0b79
tags: ["terminal background execution", "Hermes process tracking", "nohup/disown/setsid restriction", "commandrun"]
timestamp: 2026-12-20T15:14:37.287011+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

A terminal command to build the Freefall app using `nohup` and shell backgrounding was rejected by the Hermes terminal tool. The tool requires background processes to be launched via its `background=true` and `notify_on_complete=true` parameters instead of shell-level wrappers like `nohup`, `disown`, or `setsid`. Readiness checks and tests must be run in separate commands after the process starts.

## Facts
- Tool: terminal; command attempted: cd /Users/davec/Work/freefall && nohup make app > /tmp/freefall-build.log 2>&1 &\necho "started pid $!"; sleep 20; tail -20 /tmp/freefall-build.log
- Error: Foreground command uses shell-level background wrappers (nohup/disown/setsid)
- Required fix: Re-send WITHOUT wrapper as terminal(command="<cmd>", background=true, notify_on_complete=true)
- Follow-up: Run readiness checks and tests in separate commands after background process starts
- Task ID: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
- Log target: /tmp/freefall-build.log

## Concepts
- terminal background execution
- Hermes process tracking
- nohup/disown/setsid restriction

## Files
- `/tmp/freefall-build.log`
- `/Users/davec/Work/freefall`

_Importance: 4 · Confidence: 1_
