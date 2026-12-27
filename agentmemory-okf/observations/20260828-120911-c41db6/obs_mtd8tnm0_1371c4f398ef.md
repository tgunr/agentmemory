---
type: CommandRun
title: Launched Hermes desktop app with remote debugging
description: Started Hermes.app in background on macOS arm64 with CDP port 9333
resource: agentmemory://observation/obs_mtd8tnm0_1371c4f398ef
tags: ["Chrome DevTools Protocol", "remote debugging", "background process", "commandrun"]
timestamp: 2026-08-28T17:46:18.693607+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

Launched the built Hermes desktop application in the background with Chrome DevTools Protocol debugging enabled on port 9333. Logs are redirected to /tmp/hb-cdp.log. This is a long-lived process (desktop app) that will not exit on its own.

## Facts
- Launched /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes
- Remote debugging port set to 9333
- Background process session_id: proc_68c3a6347446, pid: 72025
- Stdout/stderr redirected to /tmp/hb-cdp.log
- Process runs silently (no notify_on_complete)

## Concepts
- Chrome DevTools Protocol
- remote debugging
- background process

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes`

_Importance: 4 · Confidence: 1_
