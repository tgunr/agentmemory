---
type: file_edit
title: Remove forced on-device speech recognition and disable punctuation
description: CategorizePanel.swift speech recognition request setup
resource: agentmemory://observation/obs_mwzfk4id_eaf735142f42
tags: ["SFSpeechAudioBufferRecognitionRequest", "Speech framework", "on-device recognition", "punctuation", "file_edit"]
timestamp: 2026-11-27T20:24:54.229176+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

Updated the SFSpeechAudioBufferRecognitionRequest configuration so recognition no longer forces on-device processing, allowing the system to choose the recognition path. Punctuation addition was also disabled while partial results remain enabled.

## Facts
- File: /tmp/categorize-panel/CategorizePanel.swift
- Removed: request?.requiresOnDeviceRecognition = true
- Added: request?.addsPunctuation = false
- Added comment: Don't force on-device - let system choose
- Partial results remain enabled via request?.shouldReportPartialResults = true

## Concepts
- SFSpeechAudioBufferRecognitionRequest
- Speech framework
- on-device recognition
- punctuation

## Files
- `/tmp/categorize-panel/CategorizePanel.swift`

_Importance: 5 · Confidence: 1_
