---
type: CommandRun
title: Remote SSH query of Time Machine destination on pro.local
description: post_tool_call hook output for terminal command
resource: agentmemory://observation/obs_mxg4wppo_c9d5dbb5e65a
tags: ["Time Machine", "plist", "defaults", "SSH", "remote Mac administration", "backup destination UUID", "commandrun"]
timestamp: 2026-12-09T12:58:50.796741+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

A remote SSH command attempted to enumerate Time Machine backup destinations on pro.local. Direct plist access via sqlite3 was denied and plutil yielded no destination keys, but defaults read successfully revealed the LastDestinationID UUID, identifying the configured backup target.

## Facts
- SSH command ran on pro.local with BatchMode=yes and ConnectTimeout=15
- Targeted /Library/Preferences/com.apple.TimeMachine.plist via sqlite3, plutil, and defaults
- sqlite3 failed: "authorization denied" attempting to open the plist as a database
- plutil grep for LastDestinationID, Destinations, DestinationID, URL returned no results
- defaults read /Library/Preferences/com.apple.TimeMachine LastDestinationID returned: FAECB0D4-63FF-4006-A098-111EF90A069E
- Command duration 45305ms, exit_code 0, no error

## Concepts
- Time Machine
- plist
- defaults
- SSH
- remote Mac administration
- backup destination UUID

## Files
- `/Library/Preferences/com.apple.TimeMachine.plist`

_Importance: 5 · Confidence: 1_
