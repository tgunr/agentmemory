---
type: file_write
title: Finder Automation documentation written
description: Post-tool-call output showing markdown content about macOS file automation
resource: agentmemory://observation/obs_mwzf0czx_90ee04d86bce
tags: ["AppleScript", "BetterTouchTool", "macOS automation", "SFSpeechRecognizer", "Automator workflow", "macOS 自动化", "file_write"]
timestamp: 2026-11-27T20:09:32.109970+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

Documentation was written describing a reliable Finder automation architecture using standalone AppleScript, BetterTouchTool hotkeys, and optional Swift speech recognition. The content explains why Automator workflows are unreliable, documents BTT trigger pitfalls, and provides patterns for voice-activated file actions.

## Facts
- Recommended stack: standalone AppleScript (.scpt) + BetterTouchTool hotkey + optional Swift SFSpeechRecognizer
- Hand-built Automator Quick Action XML workflows fail silently; AppleScript actions never execute even with correct metadata
- Workaround: invoke standalone .scpt via osascript and bind hotkey via BetterTouchTool
- BTT btt://add_new_trigger URL scheme silently fails on duplicate keys; update_trigger does not propagate to child actions
- F1-F19 key codes require Fn modifier flag 8388608 in BTTShortcutModifierKeys; F1 key code is 122
- Swift voice tool uses SFSpeechRecognizer with requiresOnDeviceRecognition = true and NSAppleScript bridge for Finder selection
- macOS 27 deprecates installTap(onBus:bufferSize:format:block:)

## Concepts
- AppleScript
- BetterTouchTool
- macOS automation
- SFSpeechRecognizer
- Automator workflow
- macOS 自动化

## Files
- `~/Applications/my-tool.scpt`
- `~/Library/Services/*.workflow/Contents/document.wflow`

_Importance: 5 · Confidence: 1_
