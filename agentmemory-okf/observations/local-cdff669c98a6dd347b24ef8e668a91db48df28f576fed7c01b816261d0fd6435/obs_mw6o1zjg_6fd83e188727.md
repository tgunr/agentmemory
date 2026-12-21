---
type: CommandRun
title: Opened Finder Desktop and captured Quick Look screenshot
description: macOS AppleScript selected /Users/davec/Desktop/1.dxf, sent space key, and saved /tmp/ql_shot.png
resource: agentmemory://observation/obs_mw6o1zjg_6fd83e188727
tags: ["macOS Finder automation", "AppleScript osascript", "Quick Look", "screencapture", "commandrun"]
timestamp: 2026-11-07T17:17:25.417492+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 3
confidence: 1
---
# Summary

The command used macOS automation to open the Desktop in Finder, select a DXF file, and invoke Quick Look with the space key, then captured the screen. The successful screenshot generation suggests the automation completed, but the observation only confirms the image file and exit status.

## Facts
- Ran an osascript AppleScript that activated Finder, created a window targeting /Users/davec/Desktop, hid the toolbar, set window bounds to {100, 100, 1000, 700}, and selected file 1.dxf on the Desktop.
- After a 1-second delay, sent key code 49 (space) to System Events, waited 6 seconds, then ran screencapture -x /tmp/ql_shot.png.
- Command exited with code 0 and /tmp/ql_shot.png exists at 4,320,563 bytes (about 4.1 MiB).

## Concepts
- macOS Finder automation
- AppleScript osascript
- Quick Look
- screencapture

## Files
- `/tmp/ql_shot.png`
- `/Users/davec/Desktop/1.dxf`

_Importance: 3 · Confidence: 1_
