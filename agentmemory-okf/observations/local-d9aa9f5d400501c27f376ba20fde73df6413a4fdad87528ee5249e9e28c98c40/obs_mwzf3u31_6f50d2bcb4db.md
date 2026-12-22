---
type: Error
title: Memory batch operation failed: capacity exceeded
description: Attempted to add two macOS automation notes but exceeded 4,096 char memory limit
resource: agentmemory://observation/obs_mwzf3u31_6f50d2bcb4db
tags: ["memory compression", "macOS TCC permissions", "Automator Quick Actions", "AppleScript osascript", "error"]
timestamp: 2026-11-27T20:12:14.221717+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

A memory write batch containing two macOS automation notes (TCC permissions for CLI binaries from BetterTouchTool shell actions, and Automator Quick Actions troubleshooting) was rejected because the combined content would exceed the 4,096 character limit. Since the batch is all-or-nothing, neither entry was saved. At least 611 characters must be removed or shortened from existing entries before retrying.

## Facts
- Tool: memory, target: memory, task_id: ca0885e8-d76c-4a00-9562-7c013453ffac, hook: post_tool_call
- Error: Applying all 2 operations would put memory at 4,707/4,096 chars; must free at least 611 chars more
- Current usage: 4,030/4,096 chars; batch is all-or-nothing, no operations were applied
- Operation 1: macOS TCC permissions; bare CLI binaries from BTT shell actions don't get TCC prompts; wrap in .app bundle with Info.plist containing NSMicrophoneUsageDescription/NSSpeechRecognitionUsageDescription; LSUIElement=true keeps out of Dock
- Operation 2: Automator Quick Actions (.workflow in ~/Library/Services/); inline AppleScript silently fails; shell script actions calling osascript work; workflowMetaData needs inputTypeIdentifier, serviceInputTypeIdentifier, serviceApplicationPath for Finder input; use pbs -update + killall pbs to refresh

## Concepts
- memory compression
- macOS TCC permissions
- Automator Quick Actions
- AppleScript osascript

## Files
- `memory`

_Importance: 5 · Confidence: 1_
