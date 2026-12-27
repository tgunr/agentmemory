---
type: CommandRun
title: Inspected macOS speech recognition custom commands plist
description: Ran plutil to view AppleSpeechRecognition.CustomCommands.plist preferences
resource: agentmemory://observation/obs_mwzeswr0_76f4e7c83d37
tags: ["macOS speech recognition plist", "plutil preferences inspection", "com.apple.speech.recognition.AppleSpeechRecognition.CustomCommands.plist", "commandrun"]
timestamp: 2026-11-27T20:03:44.460770+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 3
confidence: 1
---
# Summary

A terminal command inspected the macOS speech recognition custom commands plist to verify its contents. The output showed several system commands disabled via NashvilleOnlyDisable and command-and-control accessibility turned off, confirming the plist configuration state without errors.

## Facts
- Command: plutil -p ~/Library/Preferences/com.apple.speech.recognition.AppleSpeechRecognition.CustomCommands.plist 2>/dev/null | head -30
- Exit code: 0, no error, status ok, duration 1060 ms
- Accessibility.DisableCommandAndControl has Enabled set to "0"
- Multiple System.* cursor and drag commands have NashvilleOnlyDisable set to "1"

## Concepts
- macOS speech recognition plist
- plutil preferences inspection
- com.apple.speech.recognition.AppleSpeechRecognition.CustomCommands.plist

## Files
- `~/Library/Preferences/com.apple.speech.recognition.AppleSpeechRecognition.CustomCommands.plist`

_Importance: 3 · Confidence: 1_
