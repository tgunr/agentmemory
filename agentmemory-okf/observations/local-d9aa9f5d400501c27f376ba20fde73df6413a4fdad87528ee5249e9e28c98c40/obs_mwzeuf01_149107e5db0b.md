---
type: CommandRun
title: Checked macOS Voice Control custom commands via defaults
description: Investigating user-created Voice Control commands on macOS 27 Tahoe
resource: agentmemory://observation/obs_mwzeuf01_149107e5db0b
tags: ["macOS Voice Control", "defaults command", "AppleSpeechRecognition.CustomCommands plist", "コマンド制御", "commandrun"]
timestamp: 2026-11-27T20:04:54.769148+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 3
confidence: 1
---
# Summary

A terminal command was executed on macOS 27 (Tahoe) to investigate whether any user-created Voice Control commands exist in the system's speech recognition plist. The search for User. prefixed commands returned empty, indicating no custom Voice Control commands are currently stored. Several voice-related system domains were enumerated as part of checking for newer storage mechanisms.

## Facts
- Ran defaults read on com.apple.speech.recognition.AppleSpeechRecognition.CustomCommands to find User. commands
- No user-created Voice Control commands were found; grep returned empty results
- Voice-related defaults domains found: com.apple.VoiceMemos, com.apple.VoiceOverTraining, com.apple.siri.VoiceShortcuts, com.apple.voicebankingd, com.apple.voicememod, com.apple.voiceservices, com.apple.voicetrigger, com.apple.voicetrigger.notbackedup, com.prakashjoshipax.VoiceInk
- Command exit code was 0 with no errors

## Concepts
- macOS Voice Control
- defaults command
- AppleSpeechRecognition.CustomCommands plist
- コマンド制御

## Files
- `com.apple.speech.recognition.AppleSpeechRecognition.CustomCommands`

_Importance: 3 · Confidence: 1_
