---
type: CommandRun
title: Launched Hermes desktop app with remote debugging
description: Background process started on port 9333 with PID 23857
resource: agentmemory://observation/obs_mtd8x34m_96864e8bed98
tags: ["remote debugging", "Chrome DevTools Protocol (CDP)", "background process", "macOS application bundle", "commandrun"]
timestamp: 2026-08-28T17:48:58.771280+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

Started the Hermes desktop application in background mode with Chrome DevTools Protocol remote debugging enabled on port 9333. Output is captured to /tmp/hb-cdp3.log and the process runs silently because notify_on_complete was not set.

## Facts
- Executed Hermes binary at /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes
- Flags: --remote-debugging-port=9333 --remote-allow-origins=http://127.0.0.1:9333
- Stdout/stderr redirected to /tmp/hb-cdp3.log
- Background process started, PID 23857, session_id proc_8e5293c6ff6b, exit_code 0
- Hint: background=true without notify_on_complete=true runs silently; completion will not be reported automatically

## Concepts
- remote debugging
- Chrome DevTools Protocol (CDP)
- background process
- macOS application bundle

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes`
- `/tmp/hb-cdp3.log`

_Importance: 5 · Confidence: 1_
