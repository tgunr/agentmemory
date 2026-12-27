---
type: file_edit
title: Patched finder-automation.md with Swift SFSpeechRecognizer subprocess pattern
description: Skill macos-integrations added Swift code using Process/osascript to avoid Automation TCC
resource: agentmemory://observation/obs_mwzffb5i_6f0dc3bb2bc1
tags: ["macOS Automation TCC bypass", "Swift Process osascript subprocess", "SFSpeechRecognizer dynamic voice commands", "Finder automation via AppleScript", "file_edit"]
timestamp: 2026-11-27T20:21:09.558834+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

A patch was applied to references/finder-automation.md under the macos-integrations skill, expanding a brief mention of dynamic voice commands into a complete Swift implementation. The new code uses Swift Process to invoke /usr/bin/osascript for both Finder selection retrieval and notification display, intentionally avoiding the need for Automation TCC permissions on the containing .app bundle. This matters because it provides a TCC-free pattern for macOS voice-command integrations using SFSpeechRecognizer.

## Facts
- File edited: references/finder-automation.md
- Skill name: macos-integrations; action: patch; 1 operation applied successfully
- Replaced a single-line note about dynamic voice commands with a full "Swift SFSpeechRecognizer: subprocess pattern for Finder + notifications" section
- Added getFinderSelection() function that runs osascript via Swift Process to read Finder selection without Automation TCC for the app itself
- Added notify(_:title:) function that displays macOS notifications via osascript subprocess, bypassing Automation TCC
- Tool call succeeded in 263ms; task_id: 94b0e787-d10f-494e-a639-5dd8f4ce2d59

## Concepts
- macOS Automation TCC bypass
- Swift Process osascript subprocess
- SFSpeechRecognizer dynamic voice commands
- Finder automation via AppleScript

## Files
- `references/finder-automation.md`

_Importance: 5 · Confidence: 1_
