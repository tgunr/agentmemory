---
type: CommandRun
title: Attempted to list Calendar summaries via osascript
description: AppleScript execution on system Calendar
resource: agentmemory://observation/obs_mw5tg8yz_2da44499f437
tags: ["AppleScript", "osascript", "macOS Calendar automation", "commandrun"]
timestamp: 2026-11-07T03:00:42.728240+00:00
source: agentmemory
session_id: local-60ceedbd36fa2998e7dc024b8f63bcb01197b3273ce326b21fe8b34e98b62160
importance: 2
confidence: 1
---
# Summary

The user attempted to retrieve a summary of all calendars using AppleScript via the terminal. The command failed with a standard AppleScript error (-1728), indicating the requested property or object structure is invalid for the Calendar application.

## Facts
- Command: osascript -e 'tell application \"Calendar\" to get summary of every calendar'
- Error: execution error: Calendar got an error: Can’t get summary of every calendar. (-1728)
- Exit code: 0 (though the script failed internally)

## Concepts
- AppleScript
- osascript
- macOS Calendar automation

_Importance: 2 · Confidence: 1_
