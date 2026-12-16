---
type: CommandRun
title: Inspect macOS Speech Recognition Configuration
description: Investigating speech recognition preferences and asset locations
resource: agentmemory://observation/obs_mxorpwwu_b18ec39f6a26
tags: ["macOS speech recognition", "plist configuration", "TCC permissions", "on-device speech assets", "speech recognition configuration", "commandrun"]
timestamp: 2026-12-15T13:59:34.110509+00:00
source: agentmemory
session_id: local-4e85a0d0deb86d7724a34da89e732f7c5783e046ac8926954e9c12cad4c90076
importance: 3
confidence: 1
---
# Summary

The command was executed to map out the system's speech recognition configuration, including preference plists, asset directories, and TCC permissions. This helps determine how speech recognition is configured and what assets are available on the system.

## Facts
- Identified multiple speech-related preference files in ~/Library/Preferences
- Detected com.apple.speech.recognition.AppleSpeechRecognition.prefs.plist
- Detected com.apple.speech.localspeechrecognition.plist
- On-device asset directory check returned no immediate files via head
- TCC database query for Speech services was initiated

## Concepts
- macOS speech recognition
- plist configuration
- TCC permissions
- on-device speech assets
- speech recognition configuration

## Files
- `~/Library/Preferences/com.apple.speech.recognition.AppleSpeechRecognition.prefs.plist`
- `~/Library/Preferences/com.apple.speech.localspeechrecognition.plist`
- `/Library/Application Support/com.apple.TCC/TCC.db`

_Importance: 3 · Confidence: 1_
