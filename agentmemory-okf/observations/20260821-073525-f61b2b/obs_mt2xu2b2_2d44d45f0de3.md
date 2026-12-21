---
type: CommandRun
title: iMCP launch chain health check — all three layers healthy
description: launchctl/ps verification of LaunchAgent, keep-alive wrapper, and iMCP app
resource: agentmemory://observation/obs_mt2xu2b2_2d44d45f0de3
tags: ["launchd LaunchAgent", "keep-alive wrapper script", "process supervision", "macOS menu bar app", "iMCP", "health check", "commandrun"]
timestamp: 2026-08-21T12:41:00.202266+00:00
source: agentmemory
session_id: 20260821_073525_f61b2b
importance: 4
confidence: 1
---
# Summary

The agent ran a comprehensive health check of the iMCP supervision chain: the launchd LaunchAgent co.dododo.iMCP.keepalive, the bash keep-alive wrapper at ~/.local/bin/keep-imcp-alive.sh, and the iMCP.app GUI/menu-bar process. All three layers were confirmed running with the wrapper and app reparented to PID 1, indicating they are launchd-managed daemons. This validates the end-to-end auto-restart setup works as intended.

## Facts
- LaunchAgent loaded: co.dododo.iMCP.keepalive (launchctl list shows PID 48747, last status -15)
- Keep-alive wrapper running: PID 48747, PPID 1, /bin/bash /Users/davec/.local/bin/keep-imcp-alive.sh
- iMCP GUI app running: PID 48750, PPID 1, /Applications/iMCP.app/Contents/MacOS/iMCP
- Menu-bar bundle process is the same PID 48750 (matches anchored pgrep "/Applications/iMCP.app/Contents/MacOS/iMCP$")
- Summary output: LaunchAgent loaded ✓, Keep-alive script running ✓, iMCP app running ✓
- Command exit code 0

## Concepts
- launchd LaunchAgent
- keep-alive wrapper script
- process supervision
- macOS menu bar app
- iMCP
- health check

## Files
- `/Users/davec/.local/bin/keep-imcp-alive.sh`
- `/Applications/iMCP.app/Contents/MacOS/iMCP`

_Importance: 4 · Confidence: 1_
