---
type: CommandRun
title: Hermes app launched with remote debugging on port 9333
description: Background terminal process started on macOS
resource: agentmemory://observation/obs_mtd8uwta_d76430f68d16
tags: ["Electron app", "remote debugging", "background process", "macOS", "Hermes desktop app", "commandrun"]
timestamp: 2026-08-28T17:47:17.275690+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

Started the Hermes Electron desktop app from its app directory with remote debugging enabled on port 9333. The process runs in the background (PID 2137) with output logged to /tmp/hb-cdp2.log. A system hint warns that background processes without notify_on_complete=true will not ping on exit, so the outcome must be polled manually if needed.

## Facts
- Launched Hermes desktop app binary at /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/../../MacOS/Hermes
- Started in background with PID 2137, session ID proc_3f2e87477a93, exit code 0
- Flags: --remote-debugging-port=9333 --remote-allow-origins=*
- Stdout/stderr redirected to /tmp/hb-cdp2.log
- Working directory: /Users/davec/.hermes/hermes-agent/apps/desktop
- Hint: background=true without notify_on_complete=true means the process runs silently with no exit notification

## Concepts
- Electron app
- remote debugging
- background process
- macOS
- Hermes desktop app

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/../../MacOS/Hermes`
- `/tmp/hb-cdp2.log`

_Importance: 4 · Confidence: 1_
