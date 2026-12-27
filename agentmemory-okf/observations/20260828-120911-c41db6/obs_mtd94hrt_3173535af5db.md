---
type: CommandRun
title: Verified debug strings stripped from Hermes ASAR and app running
description: Post-build check in /Users/davec/.hermes/hermes-agent/apps/desktop
resource: agentmemory://observation/obs_mtd94hrt_3173535af5db
tags: ["ASAR packaging", "debug string stripping", "Hermes desktop app", "remote debugging port", "macOS arm64", "commandrun"]
timestamp: 2026-08-28T17:54:44.340667+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

Ran post-build verification confirming debug placeholder strings are absent from the final ASAR assets and that the Hermes desktop app is running on macOS arm64 with remote debugging enabled on port 9333. This validates that debug instrumentation was stripped before packaging and the app launched successfully.

## Facts
- No debug strings (GW-MOUNT-HERE, TEST-SWITCHER-BUTTON, GW-DIAG, NESTED-PLACEHOLDER) found in /tmp/asarfinal/dist/assets/
- Hermes app binary at /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes
- Hermes process PID 72281 running with --remote-debugging-port=9333
- CDP log at /tmp/hb-cdp.log, background process PID file at /tmp/hermes_bg_proc_68c3a6347446.pid
- SSH tunnel process PID 70108 to davec@192.168.88.7 active
- Command exit code 0

## Concepts
- ASAR packaging
- debug string stripping
- Hermes desktop app
- remote debugging port
- macOS arm64

## Files
- `/tmp/asarfinal/dist/assets/`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes`
- `/tmp/hb-cdp.log`
- `/tmp/hermes_bg_proc_68c3a6347446.pid`

_Importance: 5 · Confidence: 1_
