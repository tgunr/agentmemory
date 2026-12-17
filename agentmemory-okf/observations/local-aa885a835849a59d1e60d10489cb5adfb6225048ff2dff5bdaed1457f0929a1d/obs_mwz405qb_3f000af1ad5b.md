---
type: Error
title: Terminal command timed out
description: osascript calendar event retrieval failed
resource: agentmemory://observation/obs_mwz405qb_3f000af1ad5b
tags: ["AppleScript", "osascript", "command timeout", "macOS Calendar automation", "error"]
timestamp: 2026-11-27T15:01:26.915161+00:00
source: agentmemory
session_id: local-aa885a835849a59d1e60d10489cb5adfb6225048ff2dff5bdaed1457f0929a1d
importance: 3
confidence: 1
---
# Summary

An attempt to retrieve calendar events using osascript timed out after 25 seconds. The script was iterating through all calendars and events, likely causing high latency due to the data volume or AppleScript execution speed.

## Facts
- Command: osascript to fetch calendar events via AppleScript
- Exit code: 124 (Timeout)
- Timeout limit reached: 25s

## Concepts
- AppleScript
- osascript
- command timeout
- macOS Calendar automation

_Importance: 3 · Confidence: 1_
