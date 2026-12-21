---
type: CommandRun
title: Inspected VoiceInk macOS app defaults for keyboard shortcuts
description: Searched ~/Library databases and read com.prakashjoshipax.VoiceInk defaults
resource: agentmemory://observation/obs_mwzeweqb_6ff3be015272
tags: ["macOS defaults", "VoiceInk keyboard shortcuts", "SwiftUI view hierarchy", "commandrun"]
timestamp: 2026-11-27T20:06:27.731499+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 4
confidence: 1
---
# Summary

Investigated the VoiceInk macOS application by searching for local accessibility/voice control databases and reading its user defaults. The database search returned no matches, but defaults inspection revealed two configured keyboard shortcuts for pasteLastTranscription and toggleMiniRecorder along with extensive SwiftUI view hierarchy data. This matters for understanding how VoiceInk maps hotkeys to transcription actions.

## Facts
- Command searched ~/Library (maxdepth 6) for .db/.sqlite files matching custom command or voice control command patterns
- Ran defaults read com.prakashjoshipax.VoiceInk filtered for action/trigger/command/shortcut
- Found KeyboardShortcuts_pasteLastTranscription = carbonKeyCode 9, carbonModifiers 6144
- Found KeyboardShortcuts_toggleMiniRecorder = carbonModifiers 0, carbonKeyCode 80
- Output included truncated SwiftUI view hierarchy frames for VoiceInk ContentView and OnboardingView
- Command completed successfully with status ok and duration 24436 ms
- task_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40

## Concepts
- macOS defaults
- VoiceInk keyboard shortcuts
- SwiftUI view hierarchy

## Files
- `~/Library`

_Importance: 4 · Confidence: 1_
