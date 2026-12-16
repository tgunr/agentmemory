---
type: CommandRun
title: Locate BetterTouchTool installation
description: Searching for BTT bundle identifier and running processes
resource: agentmemory://observation/obs_mwzawhkh_d7a3460daa36
tags: ["macOS bundle identifier", "Setapp", "process management", "commandrun"]
timestamp: 2026-11-27T18:14:32.945542+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 3
confidence: 1
---
# Summary

The agent used mdfind to locate the BetterTouchTool bundle identifier and pgrep to check its running status. This confirms the application is installed via Setapp and identifies its file system path.

## Facts
- BetterTouchTool is installed via Setapp at /Applications/Setapp/BetterTouchTool.app
- The main executable is located at /Applications/Setapp/BetterTouchTool.app/Contents/MacOS/BetterTouchTool
- BTT processes are currently running, including the main app and an AppleScript runner

## Concepts
- macOS bundle identifier
- Setapp
- process management

## Files
- `/Applications/Setapp/BetterTouchTool.app`

_Importance: 3 · Confidence: 1_
