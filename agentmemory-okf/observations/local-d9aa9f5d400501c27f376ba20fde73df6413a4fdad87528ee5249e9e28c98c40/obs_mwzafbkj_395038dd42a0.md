---
type: CommandRun
title: Refresh macOS services cache and inspect Voice Control state
description: Diagnosed Voice Control customization availability and dictation preferences on macOS
resource: agentmemory://observation/obs_mwzafbkj_395038dd42a0
tags: ["macOS services cache refresh", "pbs -update", "Voice Control custom commands", "dictation preferences", "defaults read", "commandrun"]
timestamp: 2026-11-27T18:01:12.019464+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 2
confidence: 1
---
# Summary

A terminal command refreshed the macOS services menu cache and checked whether Voice Control custom commands could be configured. The services cache update succeeded, the custom Voice Control commands directory was absent, and Voice Control/dictation preferences were readable but only partially shown.

## Facts
- Ran /System/Library/CoreServices/pbs -update to refresh the macOS services menu cache; command reported "Services cache refreshed" and exited 0.
- Checked ~/Library/Speech/CustomCommands/ and found no custom Voice Control commands directory yet.
- Read com.apple.speech.recognition.AppleSpeechRecognition.prefs via defaults; output included CACPersistentSleepState = 1 and DictationIMCommandCounts with Dictation.Streaming = 34, truncated by head -5.

## Concepts
- macOS services cache refresh
- pbs -update
- Voice Control custom commands
- dictation preferences
- defaults read

## Files
- `/System/Library/CoreServices/pbs`
- `~/Library/Speech/CustomCommands/`

_Importance: 2 · Confidence: 1_
