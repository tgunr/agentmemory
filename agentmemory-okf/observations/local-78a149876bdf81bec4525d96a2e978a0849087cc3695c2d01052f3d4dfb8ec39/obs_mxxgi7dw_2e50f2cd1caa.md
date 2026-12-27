---
type: Search
title: Search for speak/readback patterns in Freefall sources
description: Searched /Users/davec/Work/freefall/app/Sources for readback|readBack|speak|Speak
resource: agentmemory://observation/obs_mxxgi7dw_2e50f2cd1caa
tags: ["speech synthesis / TTS", "speakLive flag", "AVSpeechSynthesizer", "Swift", "comando CLI --speak", "search"]
timestamp: 2026-12-21T15:55:34.244860+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

A file search located 44 matches for speech-related terms across the Freefall codebase. The results reveal a TTS/speech feature gated by a --speak CLI flag and a speakLive boolean, with implementations in Speech.swift (AVSpeechSynthesizer + OpenAI variant), ClientSession.swift (speaker property, stopSpeaking), and UI in SettingsView.swift and OnboardingVoiceStep.swift. This surfaces the core architecture of the "speak replies" functionality.

## Facts
- Tool: search_files, pattern: readback|readBack|speak|Speak, limit: 50
- Total matches: 44 across multiple Swift files
- main.swift line 10: CLI flag "--speak"; line 28: "speak" in flagNames set
- Connect.swift line 40: cfg.speakLive = args.flags.contains("speak")
- Speech.swift defines public func speak(_ text: String) using AVSpeechSynthesizer; OpenAISpeech variant exists
- ClientSession.swift has speakLive Bool property, speaker: SpeechEngine?, stopSpeaking()
- SettingsView.swift line 396: "Speak replies" UI; OnboardingVoiceStep.swift line 31: "Also speak replies" toggle
- EventType.liveStart sends speak: speakLive at line 640 of ClientSession.swift

## Concepts
- speech synthesis / TTS
- speakLive flag
- AVSpeechSynthesizer
- Swift
- comando CLI --speak

## Files
- `/Users/davec/Work/freefall/app/Sources/freefall-client/main.swift`
- `/Users/davec/Work/freefall/app/Sources/freefall-client/Connect.swift`
- `/Users/davec/Work/freefall/app/Sources/FreefallClient/Speech.swift`
- `/Users/davec/Work/freefall/app/Sources/FreefallClient/ClientSession.swift`
- `/Users/davec/Work/freefall/app/Sources/FreefallClient/Audio.swift`
- `/Users/davec/Work/freefall/app/Sources/FreefallClient/Capture.swift`
- `/Users/davec/Work/freefall/app/Sources/FreefallApp/SettingsView.swift`
- `/Users/davec/Work/freefall/app/Sources/FreefallApp/OnboardingVoiceStep.swift`

_Importance: 5 · Confidence: 1_
