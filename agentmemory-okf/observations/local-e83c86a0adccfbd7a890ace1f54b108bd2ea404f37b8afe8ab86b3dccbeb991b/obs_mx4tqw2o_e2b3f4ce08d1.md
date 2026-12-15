---
type: Error
title: Terminal command timed out
description: Attempted to fetch Calendar events via osascript
resource: agentmemory://observation/obs_mx4tqw2o_e2b3f4ce08d1
tags: ["AppleScript", "osascript", "macOS Calendar automation", "command timeout", "error"]
timestamp: 2026-12-01T15:00:55.392262+00:00
source: agentmemory
session_id: local-e83c86a0adccfbd7a890ace1f54b108bd2ea404f37b8afe8ab86b3dccbeb991b
importance: 3
confidence: 1
---
# Summary

The agent attempted to query macOS Calendar events using AppleScript via the terminal. The operation exceeded the 15-second timeout limit, resulting in an exit code 124.

## Facts
- Command: osascript -e 'set d to (current date)' -e 'set time of d to 0' -e 'set e to d + 1 * days' -e 'tell application "Calendar" to get {summary, start date} of (every event of every calendar whose start date >= d and start date < e)'
- Exit code: 124 (timeout)
- Timeout threshold: 15 seconds

## Concepts
- AppleScript
- osascript
- macOS Calendar automation
- command timeout

_Importance: 3 · Confidence: 1_
