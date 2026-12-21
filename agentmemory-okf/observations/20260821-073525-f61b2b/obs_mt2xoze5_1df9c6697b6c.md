---
type: Observation
title: keep-imcp-alive.sh watchdog script for iMCP app
description: Bash script polling every 10s to relaunch iMCP via open -a
resource: agentmemory://observation/obs_mt2xoze5_1df9c6697b6c
tags: ["bash watchdog loop", "pgrep process check", "launchd KeepAlive vs polling", "open -a app launch", "MCP bridge / GUI app autostart", "observation"]
timestamp: 2026-08-21T12:37:03.146287+00:00
source: agentmemory
session_id: 20260821_073525_f61b2b
importance: 5
confidence: 1
---
# Summary

The agent read a bash watchdog script that keeps the iMCP menu-bar MCP bridge running by checking for the process every 10 seconds and reopening the app if it is gone. This matters because iMCP is a single-instance GUI app and the design deliberately avoids launchd KeepAlive respawn loops.

## Facts
- Script path: /Users/davec/.local/bin/keep-imcp-alive.sh, bash shebang, executable helper invoked from a LaunchAgent.
- Targets app at /Applications/iMCP.app and defines APP="/Applications/iMCP.app", INTERVAL=10.
- Loop: if ! pgrep -x iMCP; then /usr/bin/open -a "$APP"; fi; sleep "$INTERVAL".
- Rationale in comments: iMCP is a single-instance GUI app, so relaunching via `open -a` and polling avoids launchd KeepAlive thrashing a short-lived `open` process; the LaunchAgent keeps the wrapper alive and the wrapper keeps the app alive.

## Concepts
- bash watchdog loop
- pgrep process check
- launchd KeepAlive vs polling
- open -a app launch
- MCP bridge / GUI app autostart

## Files
- `/Users/davec/.local/bin/keep-imcp-alive.sh`
- `/Applications/iMCP.app`

_Importance: 5 · Confidence: 1_
