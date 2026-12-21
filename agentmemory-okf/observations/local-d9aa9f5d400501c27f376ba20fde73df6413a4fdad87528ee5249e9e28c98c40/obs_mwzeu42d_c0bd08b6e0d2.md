---
type: CommandRun
title: Check macOS Voice Control settings via defaults
description: CommandAndControlEnabled=1, AdaptiveVoiceShortcuts=0
resource: agentmemory://observation/obs_mwzeu42d_c0bd08b6e0d2
tags: ["macOS defaults", "Voice Control", "Accessibility preferences", "Comando por voz", "commandrun"]
timestamp: 2026-11-27T20:04:40.597074+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 3
confidence: 1
---
# Summary

A terminal command was run to inspect macOS Voice Control settings through the defaults system. It confirmed Command and Control is enabled while Adaptive Voice Shortcuts and VoiceOver Touch are disabled, and attempted to locate the VoiceInk application. This matters for understanding voice command configuration on the machine.

## Facts
- CommandAndControlEnabled = 1 in com.apple.speech.recognition.AppleSpeechRecognition domain
- AdaptiveVoiceShortcuts = 0 and VoiceOverTouchEnabled = 0
- Checked com.apple.Accessibility domain for voice/command keys
- Searched for VoiceInk app at /Applications/VoiceInk.app via ls and mdfind
- Command exited with code 0, no error

## Concepts
- macOS defaults
- Voice Control
- Accessibility preferences
- Comando por voz

## Files
- `/Applications/VoiceInk.app`

_Importance: 3 · Confidence: 1_
