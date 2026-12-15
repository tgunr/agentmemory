---
type: CommandRun
title: Start Hermes TUI in background
description: Running hermes --tui with output redirection
resource: agentmemory://observation/obs_mvwjomgh_80f1159cc985
tags: ["TUI (Terminal User Interface)", "background process", "hermes", "commandrun"]
timestamp: 2026-10-31T15:17:21.710677+00:00
source: agentmemory
session_id: local-f2e524bd5d3cfd4334c418b91ffebb661855b4cf3e42d35c11951a4633bce792
importance: 3
confidence: 1
---
# Summary

The hermes TUI was launched in the background to facilitate reproduction or monitoring. The output is redirected to a temporary log file for later inspection.

## Facts
- Command: cd /Users/davec && TERM=xterm-256color hermes --tui 2>&1 | tee /tmp/tui-repro.log
- Process PID: 32404
- Output is being logged to /tmp/tui-repro.log
- Process is running in the background without completion notification

## Concepts
- TUI (Terminal User Interface)
- background process
- hermes

## Files
- `/tmp/tui-repro.log`

_Importance: 3 · Confidence: 1_
