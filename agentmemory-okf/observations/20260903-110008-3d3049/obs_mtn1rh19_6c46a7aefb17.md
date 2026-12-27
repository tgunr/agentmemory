---
type: file_edit
title: Patch bettertouchtool skill: replace squareLength with variableLength
description: skill_manage post_tool_call hook
resource: agentmemory://observation/obs_mtn1rh19_6c46a7aefb17
tags: ["Cocoa NSStatusBar status item", "Swift macOS menu bar app", "launchd LaunchAgent autostart", "skill patch management", "file_edit"]
timestamp: 2026-09-04T14:26:21.306417+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

The bettertouchtool skill was patched to fix a compile error where NSStatusBar.squareLength does not exist in recent SDKs, replacing it with NSStatusItem.variableLength. The patch expanded instructions for verifying status bar rendering via screenshot/vision analysis, setting up LaunchAgent autostart, and disabling the old BTT trigger. No file path was involved (file_path: null), indicating the skill content itself was modified rather than a filesystem file.

## Facts
- Action: patch on skill "bettertouchtool"
- Replaced NSStatusBar.squareLength with NSStatusItem.variableLength in Swift Cocoa status bar code
- NSStatusBar.squareLength is a compile error under recent SDKs; NSStatusItem.variableLength is the working alternative
- Added verification guidance using screenshot crop + vision_analyze to confirm menu bar text rendering
- Added LaunchAgent autostart guidance with RunAtLoad and KeepAlive
- Added guidance to retire old BTT trigger via BTTEnabled2:0
- Operation succeeded: 1 operation applied

## Concepts
- Cocoa NSStatusBar status item
- Swift macOS menu bar app
- launchd LaunchAgent autostart
- skill patch management

## Files
- `bettertouchtool`

_Importance: 5 · Confidence: 1_
