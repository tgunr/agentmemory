---
type: CommandRun
title: Checked TCC ScreenCapture rows and cua-driver daemon flags
description: post_tool_call hook via mcp__desktop_commander__start_process
resource: agentmemory://observation/obs_mt7hhlcu_1d90ac07333b
tags: ["macOS TCC (Transparency, Consent, Control)", "ScreenCapture permission", "TCC.db access restriction", "cua-internal-gate flags", "com.trycua.driver", "commandrun"]
timestamp: 2026-08-24T17:02:15.388432+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 5
confidence: 1
---
# Summary

Ran a shell command to inspect TCC ScreenCapture permissions for com.trycua.driver and detect active cua-driver daemon gate flags. The TCC database query failed due to file access restrictions, but the process inspection revealed that cua-internal-gate-engaged is active alongside cua-internal-gate-missing-screen-recording, indicating the driver is running but lacks screen recording authorization.

## Facts
- Command attempted to query TCC.db at /Users/davec/Library/Application Support/com.apple.TCC/TCC.db for ScreenCapture rows matching trycua or CuaDriver
- TCC.db could not be opened: "unable to open database file" (likely macOS SIP/TCC permissions restriction)
- ps aux | grep 'cua-driver serve' found two unique internal gate flags: cua-internal-gate-engaged and cua-internal-gate-missing-screen-recording
- Process started with PID 98236 under /bin/zsh, 30000ms timeout

## Concepts
- macOS TCC (Transparency, Consent, Control)
- ScreenCapture permission
- TCC.db access restriction
- cua-internal-gate flags
- com.trycua.driver

## Files
- `/Users/davec/Library/Application Support/com.apple.TCC/TCC.db`

_Importance: 5 · Confidence: 1_
