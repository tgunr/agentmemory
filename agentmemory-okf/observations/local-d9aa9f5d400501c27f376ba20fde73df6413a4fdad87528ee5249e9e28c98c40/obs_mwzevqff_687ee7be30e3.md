---
type: CommandRun
title: Examined Apple Speech Recognition custom commands plist
description: Inspected top-level keys of macOS speech recognition preference file
resource: agentmemory://observation/obs_mwzevqff_687ee7be30e3
tags: ["macOS plist", "Apple Speech Recognition", "custom commands", "NashvilleOnlyDisable", "commandrun"]
timestamp: 2026-11-27T20:05:56.235919+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to inspect the structure of the Voice Control custom commands plist on macOS. The Python script loaded the plist and printed its top-level keys, revealing that nearly all system speech recognition commands are disabled via the NashvilleOnlyDisable flag. This matters for understanding which accessibility/speech commands are active or suppressed on the system.

## Facts
- Ran python3 script using plistlib to read /Users/davec/Library/Preferences/com.apple.speech.recognition.AppleSpeechRecognition.CustomCommands.plist
- Printed all top-level keys; short dicts shown inline, longer ones shown by type only
- All listed system commands have NashvilleOnlyDisable set to '1', except Accessibility.DisableCommandAndControl and System.Find and System.PressItemWithoutPrefix which have Enabled: '0', and System.PressKeyWithOptionalModifierAndCount which has Enabled: True
- Command exited with code 0, no error; flagged for heredoc script execution but auto-approved by saved 'always' approval

## Concepts
- macOS plist
- Apple Speech Recognition
- custom commands
- NashvilleOnlyDisable

## Files
- `/Users/davec/Library/Preferences/com.apple.speech.recognition.AppleSpeechRecognition.CustomCommands.plist`

_Importance: 4 · Confidence: 1_
