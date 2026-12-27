---
type: CommandRun
title: osascript AppleScript execution failed with exit code 255
description: Attempted to run /tmp/get-cf-notes.applescript to retrieve notes
resource: agentmemory://observation/obs_muf7wcsj_6be0331bb7b1
tags: ["osascript", "AppleScript", "shell command execution", "commandrun"]
timestamp: 2026-09-24T07:35:39.713986+00:00
source: agentmemory
session_id: 20260924_022823_c4c4f5
importance: 3
confidence: 1
---
# Summary

An AppleScript file located at /tmp/get-cf-notes.applescript was executed via osascript to retrieve notes, but the script failed with exit code 255 and produced no output. The failure indicates an AppleScript runtime error, potentially caused by missing accessibility permissions, script syntax problems, or the script file being unavailable.

## Facts
- Command executed: osascript /tmp/get-cf-notes.applescript 2>&1 | head -40
- Exit code: 255
- Standard output: empty string
- Error field: null

## Concepts
- osascript
- AppleScript
- shell command execution

## Files
- `/tmp/get-cf-notes.applescript`

_Importance: 3 · Confidence: 1_
