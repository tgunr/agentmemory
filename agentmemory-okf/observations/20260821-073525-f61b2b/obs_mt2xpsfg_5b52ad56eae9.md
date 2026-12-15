---
type: FileRead
title: Inspect keep-imcp-alive.sh script
description: Reviewing the shell script used to maintain iMCP process persistence
resource: agentmemory://observation/obs_mt2xpsfg_5b52ad56eae9
tags: ["process monitoring", "bash scripting", "macOS LaunchAgent", "keep-alive loop", "fileread"]
timestamp: 2026-08-21T12:37:40.778085+00:00
source: agentmemory
session_id: 20260821_073525_f61b2b
importance: 4
confidence: 1
---
# Summary

The user inspected the shell script responsible for keeping the iMCP menu-bar MCP bridge running. The script implements a polling mechanism to relaunch the application if it exits, avoiding launchd thrashing by using a sleep interval.

## Facts
- The script /Users/davec/.local/bin/keep-imcp-alive.sh manages the lifecycle of the iMCP GUI application.
- It uses a while loop with a 10-second interval to check if iMCP is running via `pgrep -x iMCP`.
- If the process is not found, it relaunchs the app using `/usr/bin/open -a \"/Applications/iMCP.app\"`.
- The script is intended to be managed by a LaunchAgent to ensure the wrapper itself stays alive.

## Concepts
- process monitoring
- bash scripting
- macOS LaunchAgent
- keep-alive loop

## Files
- `/Users/davec/.local/bin/keep-imcp-alive.sh`

_Importance: 4 · Confidence: 1_
