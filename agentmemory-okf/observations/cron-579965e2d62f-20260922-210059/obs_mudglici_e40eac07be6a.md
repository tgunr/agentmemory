---
type: CommandRun
title: Attempt to access Calendar events via AppleScript
description: Executing osascript to retrieve upcoming calendar events
resource: agentmemory://observation/obs_mudglici_e40eac07be6a
tags: ["AppleScript", "macOS automation", "AppleEvent timeout", "osascript", "commandrun"]
timestamp: 2026-09-23T02:03:37.885389+00:00
source: agentmemory
session_id: cron_579965e2d62f_20260922_210059
importance: 2
confidence: 1
---
# Summary

The agent attempted to query the macOS Calendar application for events over the next two days using AppleScript. The execution failed due to an AppleEvent timeout, suggesting the application is unresponsive or permissions are restricted.

## Facts
- Command: osascript -e 'tell application \"Calendar\" to get events from (current date) to (current date) + 2 * days'
- Error: AppleEvent timed out. (-1712)
- Fallback message 'Calendar app not accessible' was triggered due to command failure

## Concepts
- AppleScript
- macOS automation
- AppleEvent timeout
- osascript

_Importance: 2 · Confidence: 1_
