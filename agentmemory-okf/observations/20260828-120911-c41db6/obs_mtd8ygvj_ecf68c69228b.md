---
type: CommandRun
title: Started Hermes desktop app with remote debugging on port 9333
description: Background process launched from desktop app directory
resource: agentmemory://observation/obs_mtd8ygvj_ecf68c69228b
tags: ["remote debugging", "background process", "Hermes desktop app", "CDP port 9333", "commandrun"]
timestamp: 2026-08-28T17:50:03.245205+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

A background terminal command launched the Hermes desktop application binary with Chrome DevTools Protocol remote debugging enabled on port 9333, allowing origins from anywhere. Output is logged to /tmp/hb-cdp4.log. The process is running silently since notify_on_complete was not set, so its lifecycle must be tracked manually via process polling or waiting.

## Facts
- Command ran Hermes mac-arm64 binary with --remote-debugging-port=9333 --remote-allow-origins=*
- Process started as background task with PID 38149 and exit_code 0
- Stdout/stderr redirected to /tmp/hb-cdp4.log
- Working directory: /Users/davec/.hermes/hermes-agent/apps/desktop
- Session ID: proc_04063a2f083c
- Hint warns background=true without notify_on_complete means silent exit; process may be long-lived server

## Concepts
- remote debugging
- background process
- Hermes desktop app
- CDP port 9333

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes`
- `/tmp/hb-cdp4.log`

_Importance: 5 · Confidence: 1_
