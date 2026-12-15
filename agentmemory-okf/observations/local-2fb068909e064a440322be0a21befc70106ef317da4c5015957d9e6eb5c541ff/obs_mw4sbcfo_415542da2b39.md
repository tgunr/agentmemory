---
type: CommandRun
title: Simulate Safari window resizing and popup behavior
description: Testing window bounds manipulation and resize scripts via AppleScript
resource: agentmemory://observation/obs_mw4sbcfo_415542da2b39
tags: ["AppleScript", "window bounds manipulation", "Safari automation", "macOS automation", "commandrun"]
timestamp: 2026-11-06T09:41:08.142705+00:00
source: agentmemory
session_id: local-2fb068909e064a440322be0a21befc70106ef317da4c5015957d9e6eb5c541ff
importance: 4
confidence: 1
---
# Summary

The user executed a series of AppleScript commands to manipulate Safari window dimensions. This was done to test the effects of a custom resize script and simulate popup behavior within the browser environment.

## Facts
- Initial Safari window bounds were 1570, 31, 3551, 1308
- A new Safari document was created and resized to {2384, 681, 2735, 791}
- The script /Users/davec/bin/safari-popup-resize.sh triggered a resize of a 351x110 window to 900x700
- Final window bounds returned as 2110, 319, 3010, 1019 and 1570, 31, 3551, 1308

## Concepts
- AppleScript
- window bounds manipulation
- Safari automation
- macOS automation

## Files
- `/Users/davec/bin/safari-popup-resize.sh`

_Importance: 4 · Confidence: 1_
