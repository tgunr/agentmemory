---
type: CommandRun
title: Checked macOS on-device speech recognition model availability
description: Investigating why SFSpeechRecognizer callback never fires
resource: agentmemory://observation/obs_mwzfoml4_09edeb1b1b8a
tags: ["SFSpeechRecognizer", "on-device speech recognition", "macOS speech models", "commandrun"]
timestamp: 2026-11-27T20:28:24.280183+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

A diagnostic command checked whether macOS on-device speech recognition models are downloaded and available. All three probes returned empty, indicating the speech recognizer models may not be installed or reside in non-standard locations. This is relevant to debugging why SFSpeechRecognizer's recognitionTask callback never fires.

## Facts
- ls /System/Library/Speech/Recognizers/ returned no results
- find /Library/Speech -name "*.bundle" returned no results
- defaults read com.apple.speech.recognition.AppleSpeechRecognition.prefs grep for enhance/ondevice/download/model returned no results
- All three checks produced empty output, suggesting on-device speech models may not be installed or use different paths

## Concepts
- SFSpeechRecognizer
- on-device speech recognition
- macOS speech models

_Importance: 5 · Confidence: 1_
