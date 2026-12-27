---
type: FileRead
title: Loaded macOS Finder automation reference
description: skill_view returned references/finder-automation.md for the macos-integrations skill
resource: agentmemory://observation/obs_mwzfel87_803fd125f6ad
tags: ["AppleScript Finder automation", "BetterTouchTool hotkey bindings", "Automator Quick Action reliability", "SFSpeechRecognizer on-device recognition", "Swift CLI voice commands", "NSAppleScript bridge", "fileread"]
timestamp: 2026-11-27T20:20:35.959339+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 7
confidence: 1
---
# Summary

The reference defines a robust Finder automation approach that avoids fragile Automator Quick Actions by using standalone AppleScript files invoked with osascript and bound to BetterTouchTool hotkeys. It also documents common silent failures with Automator, BTT URL-scheme imports, and trigger updates, plus a path toward voice-triggered file actions using Swift speech recognition.

## Facts
- Recommended reliable stack for moving and categorizing Finder files: standalone AppleScript .scpt plus a BetterTouchTool hotkey, with optional Swift speech recognition for voice commands.
- Hand-built Automator Quick Action XML under ~/Library/Services is unreliable: it can register and appear in Finder Services via pbs -dump_pboard but the AppleScript action silently never executes, even with correct workflowMetaData keys and tell me/activate before dialogs; a Run Shell Script action calling osascript also fails silently.
- Workaround: skip Automator and invoke a standalone .scpt with osascript ~/Applications/my-script.scpt, then bind it to a hotkey in BetterTouchTool.
- Standalone AppleScript pattern reads Finder selection with tell application to Finder set selectedFiles to selection; activate Finder before choose from list or display dialog so dialogs appear in front.
- Save scripts as ~/Applications/my-tool.scpt and test with osascript ~/Applications/my-tool.scpt; AppleScript choose from list and display dialog support macOS dictation, including fn fn, in text fields.
- BetterTouchTool triggers should be created with add_new_trigger via AppleScript rather than the btt:// URL scheme.
- BTT pitfalls: btt://add_new_trigger silently fails if a trigger with the same key exists; update_trigger does not propagate changes into child actions BTTActionsToExecute so delete and recreate the trigger; an existing trigger on the same key code blocks import, so query get_triggers first and delete conflicts.
- F1-F19 key codes require the Fn modifier flag 8388608 in BTTShortcutModifierKeys; F1 is key code 122.
- Example BTT keyboard shortcut shell action JSON includes BTTTriggerType 0, BTTTriggerClass BTTTriggerTypeKeyboardShortcut, BTTTriggerOnDown 1, BTTShortcutKeyCode 122, BTTShortcutModifierKeys 8388608, BTTPredefinedActionType 206, BTTShellTaskActionScript $HOME/Applications/my-tool, and BTTShellTaskActionConfig /bin/bash:::-c:::-:::.
- Voice-activated file actions can use a Swift CLI built with swiftc -o ~/Applications/my-voice-tool -framework Speech -framework AppKit -framework AVFoundation MyTool.swift, using SFSpeechRecognizer with requiresOnDeviceRecognition true and NSAppleScript to get Finder selection; the reference was truncated while describing fuzzy matching.

## Concepts
- AppleScript Finder automation
- BetterTouchTool hotkey bindings
- Automator Quick Action reliability
- SFSpeechRecognizer on-device recognition
- Swift CLI voice commands
- NSAppleScript bridge

## Files
- `references/finder-automation.md`

_Importance: 7 · Confidence: 1_
