---
type: CommandRun
title: AppleScript JavaScript execution blocked in Google Chrome
description: Terminal command failed while reading active Chrome tab URL and title via osascript
resource: agentmemory://observation/obs_mxuwwzbx_45eb2b2d840c
tags: ["AppleScript", "Google Chrome automation", "JavaScript from Apple Events", "osascript", "commandrun"]
timestamp: 2026-12-19T21:11:38.973748+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 5
confidence: 1
---
# Summary

A terminal command attempted to retrieve the active Chrome tab URL and title using AppleScript via osascript. The URL portion succeeded, but executing JavaScript through Apple Events was blocked by Chrome's security settings, causing the command to fail with exit code 1. The operation required explicit user approval because AppleScript can perform potentially destructive system actions.

## Facts
- Command: osascript -e 'tell application "Google Chrome" to get URL of active tab of front window' and execute JavaScript "document.title"
- Exit code: 1, duration: 10581 ms, status: error
- Error: Executing JavaScript through AppleScript is turned off (error code 12)
- User approval required and granted due to AppleScript permissions to close apps, delete files, send keystrokes, or run shell commands
- Resolution: Enable via Chrome menu bar View > Developer > Allow JavaScript from Apple Events

## Concepts
- AppleScript
- Google Chrome automation
- JavaScript from Apple Events
- osascript

_Importance: 5 · Confidence: 1_
