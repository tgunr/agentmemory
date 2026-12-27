---
type: Error
title: AppleScript Notes query fails with type conversion error
description: osascript /tmp/search_notes.applescript executed
resource: agentmemory://observation/obs_mtkaqm6m_0f0e32786d83
tags: ["AppleScript", "macOS Notes automation", "type conversion error", "error"]
timestamp: 2026-09-02T16:14:19.337971+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 3
confidence: 1
---
# Summary

An AppleScript designed to search Notes failed with error -1700 while attempting to convert the name of a content class element into Unicode text. The shell command itself exited 0, but the AppleScript execution error prevented successful interaction with the Notes application.

## Facts
- Command: osascript /tmp/search_notes.applescript 2>&1
- AppleScript error at lines 575-579: Can't make name of «class cntr» of item 1 of every «class note» of «class dfac» of application "Notes" into type Unicode text
- AppleScript error code: -1700
- Exit code: 0 (shell exit, AppleScript internal error)
- Script targets macOS Notes application, accessing note content/class cntr

## Concepts
- AppleScript
- macOS Notes automation
- type conversion error

## Files
- `/tmp/search_notes.applescript`

_Importance: 3 · Confidence: 1_
