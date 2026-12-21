---
type: Error
title: AppleScript Notes deletion failed: can't get item 1 of every note (-1728)
description: Running /tmp/delete_hf.applescript errored while enumerating Apple Notes notes
resource: agentmemory://observation/obs_mt2y1k46_a66925a68afa
tags: ["AppleScript", "osascript", "Apple Notes automation", "error -1728 errAENoSuchObject", "object specifier failure", "macOS Automation permissions", "error"]
timestamp: 2026-08-21T12:46:49.876567+00:00
source: agentmemory
session_id: 20260813_060234_69d0f6
importance: 4
confidence: 1
---
# Summary

The AppleScript intended to delete notes in Apple Notes but failed at character offset 364–372 when indexing "item 1 of every note", producing AppleScript error -1728 (no such object). This typically means the target container/folder reference is empty or unresolvable, or the app lacks Automation permission for Notes, so any indexing into the note collection returns nothing. The deletion did not proceed and the script needs a guard checking for an empty list or a fix to the container specifier before retrying.

## Facts
- Command executed: osascript /tmp/delete_hf.applescript 2>&1; echo "EXIT=$?"
- Error at script character range 364:372: "Notes got an error: Can’t get item 1 of every note. (-1728)"
- Wrapper echoed EXIT=1, though the tool's reported exit_code was 0; error field was null
- Timeout was 60 seconds
- Error code -1728 is AppleScript's errAENoSuchObject, indicating an invalid/unsatisfied object specifier

## Concepts
- AppleScript
- osascript
- Apple Notes automation
- error -1728 errAENoSuchObject
- object specifier failure
- macOS Automation permissions

## Files
- `/tmp/delete_hf.applescript`

_Importance: 4 · Confidence: 1_
