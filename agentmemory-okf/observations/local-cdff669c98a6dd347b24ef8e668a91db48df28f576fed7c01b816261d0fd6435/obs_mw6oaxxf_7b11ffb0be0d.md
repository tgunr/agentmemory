---
type: CommandRun
title: Switched DXF Quick Look extension and captured screenshot
description: macOS pluginkit, Finder AppleScript, and screencapture test for DXF preview
resource: agentmemory://observation/obs_mw6oaxxf_7b11ffb0be0d
tags: ["macOS Quick Look extension switching", "pluginkit", "Finder AppleScript selection", "screencapture", "DXF preview", "commandrun"]
timestamp: 2026-11-07T17:24:23.231682+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

A terminal command switched the DXF Quick Look preview extension to com.atomicgeese.makerlook.Preview, killed the DXFPreview process, and tried to select files in Finder before capturing the screen. The Finder selection failed on /private/tmp/t.json with error -10006, but the shell continued and generated /tmp/ql_shot2.png. The command exited successfully, though the intended selection/capture setup may not have completed as planned.

## Facts
- Ran pluginkit -e ignore -i com.davec.DXFQuickLook2.Preview and pluginkit -e use -i com.atomicgeese.makerlook.Preview to switch the active DXF Quick Look preview extension.
- Killed DXFPreview with killall -9 DXFPreview, slept 1 second, and attempted a Finder selection script.
- The AppleScript failed when setting the Finder selection to file "t.json" of folder "/private/tmp" with error: Can’t set folder "/private/tmp" to {file "t.json" of folder "/private/tmp"}. (-10006).
- Despite the AppleScript error, the command ran screencapture -x /tmp/ql_shot2.png and produced a 3,327,789-byte PNG; exit code was 0.
- The command was auto-approved by smart approval because it included a force kill (killall -KILL).

## Concepts
- macOS Quick Look extension switching
- pluginkit
- Finder AppleScript selection
- screencapture
- DXF preview

## Files
- `/tmp/ql_shot2.png`

_Importance: 5 · Confidence: 1_
