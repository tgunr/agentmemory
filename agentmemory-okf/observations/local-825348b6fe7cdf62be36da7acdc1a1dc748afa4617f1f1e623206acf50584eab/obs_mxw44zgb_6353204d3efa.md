---
type: CommandRun
title: Inspect LLM providers and voice-local settings in Freefall
description: sed lines 40-60 of BrainLaunch.swift plus grep voice* keys in AppState.swift
resource: agentmemory://observation/obs_mxw44zgb_6353204d3efa
tags: ["LLM provider configuration", "voice local processing", "Swift @Published UserDefaults", "Freefall", "commandrun"]
timestamp: 2026-12-20T17:21:35.867957+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

The agent inspected the LLM provider list in BrainLaunch.swift and searched AppState.swift for voice locality keys. This reveals how the app routes models (including local Ollama) and how voice processing stays local based on voiceLocal, speechModel, and brain-reported voice locality.

## Facts
- Command ran in /Users/davec/Work/freefall with exit code 0, duration 117 ms
- BrainLaunch.swift providers include OpenRouter, OpenAI, Anthropic, Gemini, DeepSeek, Kilo, Local (ollama, qwen3-vl:4b-instruct), ChatGPT (Codex CLI), and Demo (fake)
- AppState.swift defines @Published var voiceLocal persisted to UserDefaults key "voiceLocal"
- voiceKeptLocal = voiceLocal || !speechModel.isEmpty; voiceStaysLocal = BrainLaunch.Voice.staysLocal(brainReportsVoiceLocal:)
- brainArguments builds BrainLaunch.Voice(local:language:model:).serveArguments

## Concepts
- LLM provider configuration
- voice local processing
- Swift @Published UserDefaults
- Freefall

## Files
- `app/Sources/FreefallCore/BrainLaunch.swift`
- `app/Sources/FreefallApp/AppState.swift`

_Importance: 5 · Confidence: 1_
