---
type: conversation
title: Speech readback cut off: app-side stopSpeak or audio-unit churn suspected
description: Headless reproduction of Freefall speech pipeline against live Kilo model
resource: agentmemory://observation/obs_mxxheddk_a7ca1ffadbfe
tags: ["AVSpeechSynthesizer", "speech synthesis truncation debugging", "stopSpeak call sites", "AudioQueue underflow", "audio unit extension churn", "Gemini Live prepaid credits depleted", "push-to-talk voice", "conversation"]
timestamp: 2026-12-21T16:20:35Z
source: agentmemory
session_id: hermes-45e51d7be067d169b5683df8f3500d19a6f260e837febdcc2807c4f2ff72c5f9
importance: 6
confidence: 1
---
# Summary

Investigation of readback truncation showed the brain and on-device voice were not truncating text, pointing to an app-side stopSpeak call or system audio-unit session churn as the real cause. Gemini Live is unavailable due to depleted prepaid credits, so the Live half of the issue likely shares the same push-to-talk voice path. The assistant made uncommitted working-tree changes but stopped before finishing due to budget limits.

## Facts
- Brain reply reproduced headlessly against live Kilo model: 282 chars, three sentences, intact through the wire
- App's SystemSpeech (AVSpeechSynthesizer, Samantha, rate 0.55) completed all 282 chars in ~18 s with no cancel
- Standalone same synthesizer spoke a 2,441-char line in 173 s and reached 100% of the text, so long utterances are not inherently cut by AVSpeechSynthesizer
- Unified log showed com.apple.speech.MacinTalkFramework.MacinTalkAUSP audio-unit extension torn down and re-requested every few seconds, with AudioQueue underflow #1: injecting silence each time, indicating per-utterance AU session churn
- App-side stopSpeak call sites identified: talk shortcut (⌃Space, deliberately silences Freefall), Esc, and Settings voice change where setSpeech always stops the current speaker and is wired to the didSet of voiceOn / voiceEngine / voiceName / voiceRate
- ~/Library/Logs/Freefall/brain.log shows Gemini Live is dead on this machine: prepaid credits depleted message on both gemini-live-1 and gemini-4-live
- Working tree has uncommitted edits under app/Sources/FreefallClient/Speech (path truncated in source observation); investigation budget ran out before completion

## Concepts
- AVSpeechSynthesizer
- speech synthesis truncation debugging
- stopSpeak call sites
- AudioQueue underflow
- audio unit extension churn
- Gemini Live prepaid credits depleted
- push-to-talk voice

## Files
- `~/Library/Logs/Freefall/brain.log`

_Importance: 6 · Confidence: 1_
