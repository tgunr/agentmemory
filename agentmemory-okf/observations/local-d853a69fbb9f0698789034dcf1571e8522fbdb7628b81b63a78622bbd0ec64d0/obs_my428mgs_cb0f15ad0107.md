---
type: CommandRun
title: osascript Music library query fails with error -1728
description: Terminal command targeting macOS Music app via AppleScript
resource: agentmemory://observation/obs_my428mgs_cb0f15ad0107
tags: ["osascript AppleScript", "Music.app library automation", "Apple event error -1728", "macOS terminal command", "commandrun"]
timestamp: 2026-12-26T06:50:35.836899+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

A post_tool_call observation records a failed terminal command that used osascript to query the macOS Music app library. The AppleScript could not retrieve tracks from library playlist 1, returning Apple event error -1728, which typically indicates an invalid reference or application scripting failure. No tracks were output; the task ended in error.

## Facts
- Tool: terminal, command ran in /tmp/hermes-music with 300s timeout
- AppleScript attempted to enumerate tracks with location in Music library playlist 1
- Error: execution error: Music got an error: Can't get every track of library playlist id 62 of source id 61 whose location ≠ missing value. (-1728)
- Exit code 1, duration 465ms, status error, is_error true
- Tool call ID: call_296adf068d10d50b8c675f69
- Task ID: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0

## Concepts
- osascript AppleScript
- Music.app library automation
- Apple event error -1728
- macOS terminal command

## Files
- `/tmp/hermes-music`

_Importance: 4 · Confidence: 1_
