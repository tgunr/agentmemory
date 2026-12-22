---
type: CommandRun
title: Hermes desktop app launched in background
description: macOS ARM64 app started with remote debugging on port 9333
resource: agentmemory://observation/obs_mtd8k8p6_f2327d25a2ca
tags: ["background process", "remote debugging", "macOS desktop app", "commandrun"]
timestamp: 2026-08-28T17:38:59.462233+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

The Hermes desktop application was started as a background process on macOS ARM64 with remote debugging enabled on port 9333. Stdout/stderr were redirected to /tmp/hb-debug.log. The process is running silently and will not report completion unless explicitly polled.

## Facts
- PID 44269, session_id proc_904282a29d82, exit_code 0
- Command launched Hermes.app/Contents/MacOS/Hermes from /Users/davec/.hermes/hermes-agent/apps/desktop
- REMOTE_DEBUGGING_PORT set to 9333, output redirected to /tmp/hb-debug.log
- Background process runs silently; no completion notification unless polled or notify_on_complete=true

## Concepts
- background process
- remote debugging
- macOS desktop app

## Files
- `/tmp/hb-debug.log`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes`

_Importance: 5 · Confidence: 1_
