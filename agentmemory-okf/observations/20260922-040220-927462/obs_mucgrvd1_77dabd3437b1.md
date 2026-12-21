---
type: Error
title: Terminal command rejected: background wrapper not allowed
description: post_tool_call hook, terminal tool, workdir /Users/davec/Work/openwarp
resource: agentmemory://observation/obs_mucgrvd1_77dabd3437b1
tags: ["background process management", "terminal command execution", "nohup", "Hermes process tracking", "error"]
timestamp: 2026-09-22T09:20:48.513640+00:00
source: agentmemory
session_id: 20260922_040220_927462
importance: 4
confidence: 1
---
# Summary

The agent attempted to launch ./script/run in the background using nohup and shell redirection within a foreground terminal command. The system rejected this because background wrappers like nohup, disown, and setsid are not allowed; the command must be sent without the wrapper using the background=true parameter so Hermes can track the process, with readiness checks and tests in separate commands.

## Facts
- Command attempted: nohup bash -lc ./script/run > /tmp/openwarp-launch.log 2>&1 & echo $!
- Working directory: /Users/davec/Work/openwarp
- Error: shell-level background wrappers (nohup/disown/setsid) are not permitted in foreground terminal commands
- Required fix: run without nohup wrapper using terminal(background=true, notify_on_complete=true)
- Log target path: /tmp/openwarp-launch.log
- Exit code: -1

## Concepts
- background process management
- terminal command execution
- nohup
- Hermes process tracking

## Files
- `/Users/davec/Work/openwarp/script/run`
- `/tmp/openwarp-launch.log`

_Importance: 4 · Confidence: 1_
