---
type: FileRead
title: Read macOS LaunchAgent plist
description: Examining co.dododo.iMCP.keepalive.plist configuration
resource: agentmemory://observation/obs_mt2xprcu_7ac4c6d4be7e
tags: ["macOS LaunchAgent", "plist configuration", "KeepAlive", "Launchd", "fileread"]
timestamp: 2026-08-21T12:37:39.387031+00:00
source: agentmemory
session_id: 20260821_073525_f61b2b
importance: 3
confidence: 1
---
# Summary

The agent was read to understand how the iMCP keepalive mechanism is triggered and managed on the system. It uses a bash script located in the user's local bin directory and is set to remain active during the Aqua session.

## Facts
- Label: co.dododo.iMCP.keepalive
- Executes /Users/davec/.local/bin/keep-imcp-alive.sh via /bin/bash
- Configured to RunAtLoad and KeepAlive
- Limited to Aqua session type and Interactive process type
- Logs stdout/stderr to /tmp/keep-imcp-alive.out and /tmp/keep-imcp-alive.err

## Concepts
- macOS LaunchAgent
- plist configuration
- KeepAlive
- Launchd

## Files
- `/Users/davec/Library/LaunchAgents/co.dododo.iMCP.keepalive.plist`

_Importance: 3 · Confidence: 1_
