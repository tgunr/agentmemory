---
type: CommandRun
title: Finder AppleScript selection failed but screenshots captured
description: Terminal command automating Finder and screencapture on macOS
resource: agentmemory://observation/obs_mw6okg7a_26fdf1e2c840
tags: ["AppleScript", "Finder automation", "osascript", "screencapture", "commandrun"]
timestamp: 2026-11-07T17:31:46.819584+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

A terminal command attempted to automate macOS Finder via osascript to select specific files (Black.png and t.txt) and capture screenshots with screencapture. The AppleScript selection commands failed with error -10006, but both screenshot files were successfully created in /tmp and the overall command exited with code 0.

## Facts
- osascript told Finder to activate Desktop window, target /private/tmp/qt, and select Black.png
- Second osascript told Finder window "qt" to select t.txt
- Both AppleScript calls failed with error -10006: Can't set file to {file ...}
- screencapture -x created /tmp/shot_png.png (3,372,296 bytes) and /tmp/shot_txt.png (3,180,976 bytes)
- Command exit code was 0 despite AppleScript errors

## Concepts
- AppleScript
- Finder automation
- osascript
- screencapture

## Files
- `/tmp/shot_png.png`
- `/tmp/shot_txt.png`

_Importance: 5 · Confidence: 1_
