---
type: Error
title: AppleScript syntax error retrieving smart playlist info from Music app
description: osascript command targeting "Download Matches" playlist failed
resource: agentmemory://observation/obs_my42mjdv_ebdfd905a0ea
tags: ["AppleScript", "Music.app automation", "smart playlist", "error"]
timestamp: 2026-12-26T07:01:25.027517+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

An AppleScript invoked via osascript tried to inspect the "Download Matches" smart playlist in the Music app, reading both its `smart` boolean and a non-existent `smart playlist info` property. The script failed at compile time with a syntax error because `smart playlist info` is not a recognized class/property in Music.app's AppleScript dictionary. Only the `smart` boolean property is valid; smart playlist criteria are not exposed via AppleScript.

## Facts
- Command: osascript AppleScript targeting Music app playlist "Download Matches"
- Attempted to read `smart` property and `smart playlist info` of the playlist
- Error: "129:137: syntax error: Expected end of line, etc. but found class name. (-2741)"
- Exit code 1, duration 312ms
- Root cause: `smart playlist info` is not a valid AppleScript term in Music app's dictionary

## Concepts
- AppleScript
- Music.app automation
- smart playlist

_Importance: 4 · Confidence: 1_
