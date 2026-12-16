---
type: CommandRun
title: Stop Selenium Server process
description: Attempting to unload launchd service and kill specific PID
resource: agentmemory://observation/obs_mu6upxr7_e732c0d1f90e
tags: ["macOS launchd", "selenium server", "process management", "homebrew services", "commandrun"]
timestamp: 2026-09-18T11:04:35.871799+00:00
source: agentmemory
session_id: 20260918_054124_4fae35
importance: 5
confidence: 1
---
# Summary

The user attempted to stop the Selenium server by unloading its macOS launch agent and forcefully killing process 37380. The command output shows the configuration of the existing plist before attempting the shutdown sequence.

## Facts
- Selenium plist located at ~/Library/LaunchAgents/homebrew.mxcl.selenium-server.plist
- Selenium server runs in standalone mode on port 4444
- Attempted to kill PID 37380
- launchctl bootout command was issued for homebrew.mxcl.selenium-server

## Concepts
- macOS launchd
- selenium server
- process management
- homebrew services

## Files
- `~/Library/LaunchAgents/homebrew.mxcl.selenium-server.plist`
- `/opt/homebrew/opt/selenium-server/bin/selenium-server`

_Importance: 5 · Confidence: 1_
