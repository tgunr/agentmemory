---
type: CommandRun
title: Opened macOS Accessibility settings via terminal
description: post_tool_call hook output
resource: agentmemory://observation/obs_mxxrszid_022421a22a49
tags: ["macOS System Settings", "x-apple.systempreferences URL scheme", "AppleScript automation", "macOS accessibility permissions", "システム環境設定 アクセシビリティ", "commandrun"]
timestamp: 2026-12-21T21:11:53.029847+00:00
source: agentmemory
session_id: local-bf35ba2057fb3b688515c5222eff2989cc2efae4bdcd7dcb3401fec94ab9394f
importance: 3
confidence: 1
---
# Summary

A terminal command navigated macOS System Settings to the Accessibility privacy pane, then used AppleScript to confirm the active window title. The operation succeeded, returning "Device Control and Data Access", indicating successful programmatic access to the system preference pane for accessibility permissions.

## Facts
- Command opened x-apple.systempreferences:com.apple.preference.security?Privacy_Accessibility
- osascript queried System Settings window names after a 3-second sleep
- Returned output: "Device Control and Data Access"
- Exit code 0, no error, duration 7369ms
- Task ID: local-bf35ba2057fb3b688515c5222eff2989cc2efae4bdcd7dcb3401fec94ab9394f

## Concepts
- macOS System Settings
- x-apple.systempreferences URL scheme
- AppleScript automation
- macOS accessibility permissions
- システム環境設定 アクセシビリティ

_Importance: 3 · Confidence: 1_
