---
type: CommandRun
title: Attempted AppleScript calendar event retrieval
description: Running osascript to fetch calendar events
resource: agentmemory://observation/obs_mudgir1m_5d4ea76db724
tags: ["AppleScript", "macOS Calendar automation", "osascript syntax error", "commandrun"]
timestamp: 2026-09-23T02:01:29.190406+00:00
source: agentmemory
session_id: cron_579965e2d62f_20260922_210059
importance: 2
confidence: 1
---
# Summary

An attempt was made to query the macOS Calendar app for events occurring between 1 and 2 days from the current date. The AppleScript syntax was invalid, preventing the retrieval of schedule information.

## Facts
- The command attempted to use AppleScript via osascript to fetch events from the Calendar app.
- The command failed with a syntax error: "A '+' can't go after this ')'".
- The error code returned was -2740.

## Concepts
- AppleScript
- macOS Calendar automation
- osascript syntax error

_Importance: 2 · Confidence: 1_
