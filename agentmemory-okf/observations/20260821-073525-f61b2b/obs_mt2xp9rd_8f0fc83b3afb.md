---
type: Search
title: Search for iMCP LaunchAgents
description: Searching for plist files containing 'iMCP' pattern
resource: agentmemory://observation/obs_mt2xp9rd_8f0fc83b3afb
tags: ["macOS LaunchAgents", "plist", "keepalive script", "iMCP", "search"]
timestamp: 2026-08-21T12:37:16.582727+00:00
source: agentmemory
session_id: 20260821_073525_f61b2b
importance: 5
confidence: 1
---
# Summary

The search identified a LaunchAgent responsible for keeping a process named 'iMCP' alive. This agent executes a local shell script and redirects its output to temporary files.

## Facts
- Found 1 matching plist: /Users/davec/Library/LaunchAgents/co.dododo.iMCP.keepalive.plist
- LaunchAgent executes script: /Users/davec/.local/bin/keep-imcp-alive.sh
- Logs are directed to /tmp/keep-imcp-alive.out and /tmp/keep-imcp-alive.err
- Label is co.dododo.iMCP.keepalive

## Concepts
- macOS LaunchAgents
- plist
- keepalive script
- iMCP

## Files
- `/Users/davec/Library/LaunchAgents/co.dododo.iMCP.keepalive.plist`
- `/Users/davec/.local/bin/keep-imcp-alive.sh`

_Importance: 5 · Confidence: 1_
