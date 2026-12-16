---
type: CommandRun
title: Check macOS Dictation and Speech Recognition Status
description: Inspecting macOS defaults and running processes for speech services
resource: agentmemory://observation/obs_mxorqabq_3f7056131341
tags: ["macOS defaults", "speech recognition", "dictation settings", "speechrecognitiond", "commandrun"]
timestamp: 2026-12-15T13:59:51.494850+00:00
source: agentmemory
session_id: local-4e85a0d0deb86d7724a34da89e732f7c5783e046ac8926954e9c12cad4c90076
importance: 3
confidence: 1
---
# Summary

The command was executed to diagnose the state of macOS speech recognition and dictation settings. It verified that the speech recognition daemon is active and identified the current input device as a USB camera microphone.

## Facts
- Dictation auto-enable status (AppleDictationAutoEnable) is 1.
- Dictation enabled status in assistant support is 0.
- The process 'speechrecognitiond' is running with PID 2289.
- Active microphone is identified as 'USB Camera Audio' (AppleUSBAudioEngine).
- Dictation IM command counts show recent activity including 'Dictation.Streaming'.

## Concepts
- macOS defaults
- speech recognition
- dictation settings
- speechrecognitiond

## Files
- `/System/Library/PrivateFrameworks/SpeechRecognitionCore.framework/Versions/A/XPCServices/com.apple.SpeechRecognitionCore.brokerd.xpc/Contents/XPCServices/com.apple.SpeechRecognitionCore.speechrecognitiond.xpc/Contents/MacOS/com.apple.SpeechRecognitionCore.speechrecognitiond`

_Importance: 3 · Confidence: 1_
