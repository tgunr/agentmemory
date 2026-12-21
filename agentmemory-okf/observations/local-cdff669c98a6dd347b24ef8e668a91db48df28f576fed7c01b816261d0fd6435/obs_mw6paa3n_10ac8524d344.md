---
type: CommandRun
title: Finder AppleScript automation failed to target Desktop window
description: Terminal command attempted Finder window targeting and DXF file selection on macOS
resource: agentmemory://observation/obs_mw6paa3n_10ac8524d344
tags: ["AppleScript", "Finder automation", "macOS", "killall", "DXFPreview", "commandrun"]
timestamp: 2026-11-07T17:51:51.966980+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to automate Finder on macOS to open/select a DXF file and inspect DXFPreview logs. The AppleScript failed because no Finder window named "Desktop" existed, throwing error -1728, so the file selection and log inspection steps did not complete as intended.

## Facts
- Command killed DXFPreview via killall -9, then ran AppleScript to activate Finder, target a Desktop window, and select /Users/davec/Desktop/1.dxf
- AppleScript error: "Can't get window 1 whose name = \"Desktop\". (-1728)" — no Finder window named "Desktop" was open
- Command sequence included re-targeting to /Users/davec/Desktop and an 8-second delay before querying DXFPreview logs
- log show predicate for process == "DXFPreview" returned no matching assert/exception/QLPreview/reply lines in output
- Exit code 0; command was flagged for force-killing processes and auto-approved by smart approval

## Concepts
- AppleScript
- Finder automation
- macOS
- killall
- DXFPreview

## Files
- `/Users/davec/Desktop/1.dxf`
- `/private/tmp`

_Importance: 4 · Confidence: 1_
