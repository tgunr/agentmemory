---
type: file_edit
title: Confirmed BTT shell-script menu bar unreliability; Swift NSStatusItem alternative documented
description: skill_manage patch on bettertouchtool skill replacing unverified BTTScriptType guess
resource: agentmemory://observation/obs_mtn0bkkv_06ab2a56a6f5
tags: ["BetterTouchTool", "BTT trigger 681 shell script menu bar", "Swift NSStatusItem Cocoa status bar app", "LaunchAgent plist auto-start", "skill patch", "file_edit"]
timestamp: 2026-09-04T13:45:59.788076+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

The bettertouchtool skill was patched via skill_manage to replace an unverified guess about BTTScriptType with confirmed findings that BTT trigger type 681's shell-script output path is unreliable for live-updating menu bar text on some builds, and to document a reliable alternative using a Swift Cocoa NSStatusItem app that re-reads a status file written by cron or launchd.

## Facts
- BTT 681 shell-script menu bar items confirmed unreliable for dynamic output on some installs (Setapp install tested exhaustively)
- BTTScriptType tried as 0, 1, and 2; static BTTTouchBarButtonName rendered correctly (screenshot+OCR verified), but echo via BTTTouchBarShellScriptString never appeared across fresh trigger UUID and multiple restarts
- Recommended alternative: standalone Swift NSStatusItem app polling a status file via Timer, with cron/launchd writing the file; compile with swiftc main.swift -o AppName and optional LaunchAgent plist for login auto-start
- Old text suggesting BTTScriptType enum verification against docs.folivora.ai was replaced with confirmed conclusion

## Concepts
- BetterTouchTool
- BTT trigger 681 shell script menu bar
- Swift NSStatusItem Cocoa status bar app
- LaunchAgent plist auto-start
- skill patch

_Importance: 5 · Confidence: 1_
