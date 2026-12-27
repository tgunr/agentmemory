---
type: CommandRun
title: Inspected macOS speech recognition custom commands and SQLite stores
description: Terminal check of AppleSpeechRecognition CustomCommands.plist and Voice Control sqlite files
resource: agentmemory://observation/obs_mwzet5hy_7f0e5aee26ae
tags: ["macOS speech recognition custom commands", "Voice Control sqlite database", "plist preference inspection", "commandrun"]
timestamp: 2026-11-27T20:03:55.798733+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to investigate whether user-defined custom commands exist in macOS speech recognition preferences. The CustomCommands.plist has 48 entries but no obvious custom/user command matches, while several VoiceInk and Apple accessibility/voicebanking SQLite databases were discovered under the user's Library.

## Facts
- Command queried ~/Library/Preferences/com.apple.speech.recognition.AppleSpeechRecognition.CustomCommands.plist for custom/user entries and counted key-value pairs
- plist contains 48 entries (grep -c "=>" returned 48)
- No direct custom/user command matches surfaced from the plist grep patterns
- Found SQLite stores: AlexSideBar VoiceInk, VoiceInk HTTP storage, TTSVoiceBanking (local and regular), and Accessibility voicedb.sqlite
- User home directory is /Users/davec; command completed in 4794ms with exit code 0 and no error

## Concepts
- macOS speech recognition custom commands
- Voice Control sqlite database
- plist preference inspection

## Files
- `~/Library/Preferences/com.apple.speech.recognition.AppleSpeechRecognition.CustomCommands.plist`
- `/Users/davec/Library/Accessibility/voicedb.sqlite`

_Importance: 5 · Confidence: 1_
