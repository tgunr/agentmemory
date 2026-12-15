---
type: Error
title: Apple Reminders Tool Timeout
description: Failed to list reminders via osascript
resource: agentmemory://observation/obs_mtcyskmw_63300f59c46d
tags: ["AppleScript timeout", "osascript", "AppleEvents", "macOS automation", "error"]
timestamp: 2026-08-28T13:05:32.022422+00:00
source: agentmemory
session_id: cron_a9b330e497a5_20260828_080010
importance: 3
confidence: 1
---
# Summary

Attempting to list the 15 most recent reminders via the Apple Reminders MCP tool failed. The AppleScript execution timed out, suggesting the system process or the AppleEvents interface is unresponsive.

## Facts
- Operation: list reminders
- Limit: 15
- Execution error: AppleEvent timed out (-1712)
- Underlying command: /usr/bin/osascript -l JavaScript

## Concepts
- AppleScript timeout
- osascript
- AppleEvents
- macOS automation

_Importance: 3 · Confidence: 1_
